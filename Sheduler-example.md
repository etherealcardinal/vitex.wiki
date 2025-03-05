# Sheduler example
WARNING: this example is CPU intensive. The following program performs as many tasks as possible and prints how many of them were executed:

```cpp
#include <vitex/vitex.h>

using namespace vitex::core;

void print_sheduler_internals(console* debug, schedule* queue);
void execute_dummy_task(uint64_t* iterations)
{
    // increase the counter and retry
    ++(*iterations);
    schedule::get()->set_task(std::bind(&execute_dummy_task, iterations));
}

int main()
{
    vitex::runtime scope;
    // show the console
    console* debug = console::get();
    debug->show();

    // multithreaded scheduling setup
    schedule::desc policy;
    // if this value is non zero then scheduler
    // will enqueue incoming tasks in thread local
    // queue which applies over a 10x performance boost on
    // throughput, however this may present some
    // latencies if not used carefully: if task
    // could block the thread for extended time
    // period while enqueuing new tasks then
    // newly enqueued task could be executed with
    // a significant delay applied by parent task,
    // to resolve this issue use set_thread_recycling
    // method to disable thread local queue while
    // executing long running tasks, codefer and
    // cotask are doing this exact thing to avoid
    // latency on long running tasks, this value
    // represents the size of thread local queue
    policy.max_recycles = 64;

    // start scheduling tasks
    schedule* queue = schedule::get();
    queue->start(policy);

    // create array of numbers and start a task
    // for each one of them
    vector<uint64_t> tasks;
    tasks.resize(queue->get_threads(difficulty::sync));

    auto time = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
    for (auto& iterations : tasks)
        queue->set_task(std::bind(&execute_dummy_task, &iterations));

#if !defined(NDEBUG) && 0
    // while we are in debug mode it could be
    // useful to print internal state of scheduler
    // which if used carefully might get a hint
    // at a problem with execution latencies,
    // available only in debug mode
    std::thread debugger(std::bind(&print_sheduler_internals, debug, queue));
#endif

    // sleep for 10 seconds and then stop scheduling
    // tasks, this will deny any incoming tasks and
    // gracefully finish already enqueued tasks
    std::this_thread::sleep_for(std::chrono::seconds(10));
    queue->stop();

    // calculate final executions count
    uint64_t iterations = 0;
    for (auto& value : tasks)
        iterations += value;

    // print the results
    auto diff = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch()) - time;
    debug->fWriteLine("task executions: %" PRIu64, iterations);
    debug->fWriteLine("kernel throughput: %.2f tps", 1000.0 * (double)iterations / (double)diff.count());
    debug->fWriteLine("thread throughput: %.2f tptps", (1000.0 * (double)iterations / (double)diff.count()) / (double)tasks.size());
    debug->fWriteLine("test time: %" PRIu64 " ms", diff.count());
    debug->read_char();

#if !defined(NDEBUG) && 0
    // join the debugging thread if possible
    if (debugger.joinable())
        debugger.join();
#endif

    return 0;
}

void print_sheduler_internals(console* debug, schedule* queue)
{
    // a simple thread update message + state
    struct threading_message
    {
        std::thread::id id = std::thread::id();
        const char* type = "UNKNOWN";
        const char* state = "UNKNOWN";
        uint64_t element = 0;
        size_t new_tasks = 0;
        size_t total_tasks = 0;
        size_t updates = 0;
        bool busy = false;
    };

    // current state
    std::map<std::thread::id, threading_message> threads;
    // pending updates to current state
    std::queue<threading_message> incoming;
    // applicable updates to current state
    std::queue<threading_message> outgoing;
    // synchronization
    std::mutex mutex;

    queue->set_debug_callback([queue, &incoming, &mutex](const schedule::thread_message& data)
    {
        // ignore destroyed threads
        if (!queue->is_active())
            return;

        // build the message
        threading_message message;
        message.id = data.thread->id;
        message.new_tasks = data.tasks;

        // get thread name from type
        switch (data.thread->type)
        {
            case difficulty::async:
                message.type = "async";
                break;
            case difficulty::sync:
                message.type = "sync";
                break;
            case difficulty::timeout:
                message.type = "timeout";
                break;
            default:
                break;
        }

        // get thread status and paint text with color dependant on the state
        switch (data.state)
        {
            case schedule::thread_task::spawn:
                message.state = "spawn";
                break;
            case schedule::thread_task::enqueue_timer:
            case schedule::thread_task::enqueue_coroutine:
            case schedule::thread_task::consume_coroutine:
            case schedule::thread_task::enqueue_task:
                message.state = "enqueue";
                break;
            case schedule::thread_task::process_timer:
            case schedule::thread_task::process_coroutine:
            case schedule::thread_task::process_task:
                message.state = "dispatch";
                message.busy = true;
                break;
            case schedule::thread_task::awake:
                message.state = "wakeup";
                break;
            case schedule::thread_task::sleep:
                message.state = "sleep";
                break;
            case schedule::thread_task::despawn:
                message.state = "despawn";
                break;
            default:
                break;
        }

        // add update to queue (thread-safe)
        std::unique_lock<std::mutex> unique(mutex);
        incoming.push(std::move(message));
    });

    // will be active until we suspend the scheduler
    while (queue->is_active() || !incoming.empty() || !outgoing.empty())
    {
        {
            // swap the queues to get out of lock as fast as possible
            std::unique_lock<std::mutex> unique(mutex);
            outgoing.swap(incoming);
        }

        while (!outgoing.empty())
        {
            // apply all updates to current state
            auto& data = outgoing.front();
            auto& thread = threads[data.id];
            thread.state = queue->is_active() ? data.state : "despawn";
            thread.busy = queue->is_active() && data.busy;
            thread.new_tasks = data.new_tasks;
            thread.total_tasks += thread.new_tasks;
            ++thread.updates;
            if (!thread.element)
            {
                thread.element = debug->capture_element();
                thread.id = data.id;
                thread.type = data.type;
            }
            outgoing.pop();
        }

        for (auto& thread : threads)
        {
            if (!thread.second.updates)
                continue;

            // show thread latest updated state
            string id = OS::process::get_thread_id(thread.second.id);
            string state = stringify::text("%s %s %s in %" PRIu64 " steps --- %" PRIu64 " dispatches, %" PRIu64 " executions",
                thread.second.type,
                id.c_str(),
                thread.second.state,
                (uint64_t)thread.second.updates,
                (uint64_t)thread.second.new_tasks,
                (uint64_t)thread.second.total_tasks);
            if (thread.second.busy)
                debug->spinning_element(thread.second.element, state);
            else
                debug->replace_element(thread.second.element, state);
            thread.second.updates = 0;
        }

        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    // disable debug callback
    queue->set_debug_callback(nullptr);
}
```