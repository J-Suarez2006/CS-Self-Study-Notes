### Chapter 1: Introduction
#### The Foundation
Memory Model defines:
- Atomic operations
- Partial ordering of operations
- Visible effects of operations

C++ memory model lets us break sequential consistency (instructions are executed in source code order & there is a global order for all operations on all threads)

Locks:
- std::lock_guard/std::scoped lock for simple cases
- std::unique_lock/std::shared_lock for explicit locking of a mutex

Thread-safe initialization
- constexpr
- static variables with block scope
- std::call_once with std::once_flag

Cooperative interruption
- way to safely cancel a thread without a memory leak
- std::stop_source, std::stop_token, std::stop_callback

Latches and Barriers
- blocks a thread until a counter goes to zero
- std::latch, std::barrier
- thread safe - invoking std::latch/std::barrier member functions dont cause a data race

Synchronized Outputstreams
- std::basic_syncbuf is a wrapper for std::basic streambuf
- way to write to std::cout without interleaving of characters
#### Parallel Algorithms of the Standard Template Library

Execution Policies for STL Algorithms:
- std::execution::seq - sequential, default
- std::execution::par - parallel
- std::execution::par_unseq - parallel with vectorization
- use like this: std::sort(std::execution::par, vec.begin(), vec.end);

Coroutines - functions that can be suspended and resume while maintaining state
### Chapter 2: Memory Model
#### Atomics

By default, the flag std::memory_order_seq_cst is applied
- x.store(1); res = x.load(); is equivlalent to
- x.store(1, std::memory_order_seq_cst); res = x.load(std::memory_order_seq_cst);

std::atomic_flag
- guaranteed to be lock-free 
- atomicFlag.clear() - sets flag to false
- atomicFlag.test_and_set() - sets atomic flag and returns old value
- atomicFlag.test() - returns value of flag
- atomicFlag.notify_one() notifies a thread waiting on the flag
- atomicFlag.notify_all() notifies all threads waiting on the flag
- atomicFlag.wait(bool b) - blocks thread until notified, and wakes up if the flag is equal to b

spinlocks
- don't use them on single processor systems
- can spin by doing while(flag.test_and_set());

std::atomic::wait(val)
- atomicVal.wait(val) blocks the thread until a notification if atomicVal == val

std::atomic::compare_exchange_strong & std::atomic::compare_exchange_weak
- bool compare_exchange_strong(T& expected, T& desired);
	- atomicVal.compare_exchange_strong(expected, desired) will check if atomicVal == expected, and then set atomicVal to desired if the comparison is true. Otherwise, expected = atomicVal.
	- compare_exchange_weak is the same, but it can fail because some processors dont have an atomiic compare-exchange instruction, so you have to do while(!atomicValue.compare_exchange_weak(expected, desired))
	- prefer the weak form when called in a loop.

User defined atomics:
- restrictions:
	- cannot define the copy assignment operator, 
	- cannot have virtual member functions or virtual base classes
	- must be bitwise comparable so that memcpy and memcmp can be applied

Atomic smart pointers
- for std::shared_ptr - the control block is thread safe but the resource is not.
- Reasons for atomic smart pointers
	1. consistency 
	2. correctness - so that you dont accidentally do ptr = otherptr instead of std::atomic_store(&ptr, otherptr)
	3. performance - atomic smart pointers internally have std::atomic_flag as a cheap spinlock

other std::atomic features:
- fetch_add and fetch_sub for floating point types. (returns old value)
- increment and decrement for raw pointers
- fetch_or, fetch_and, fetch_xor for integral types (returns old value)
- std::atomic functions allow for extra memory ordering args
	- default is std::memory_order_seq_cst. also has std::memory_order_relaxed, std::memory_order_consume, std::memory_order_acquire, std::memory_order_release, std::memory_order_acq_rel
- std::atomic_ref - applies atomic operations to referenced object - lifetime of object must outlast the reference
#### Synchronization and Ordering Constraints

classifying the six memory orderings:
- which kind of atomic operations should use which memory model
- which synchronization and ordering constraints are defined by the six variants

three kinds of atomic operations: read, write, read-modify-write

#### Memory Order Semantics

std:::memory_order_acquire and std::memory_order_release
- acquire - for write/store operations - prevents prior writes/reads from being reordered after
- release - for read/load operations - prevents writes/reads from being reordered before
- used to prevent bad reorderings

std::memory_order_relaxed - no reorder rules

#### Fences

std::atomic_thread_fence and std::atomic_signal_fence
- used to prevent read/write 

three types of fences:
- full fence (std::atomic_thread_fence()) prevents reorder operations except for storeload
- acquire fence (std::atomic_thread_fence(std::memory_order_acquire)) prevents read operation before the fence from being ordered after a read/write after the fence
- release fence (std::atomic_thread_fence(std::memory_order_release)) prevents write operation before fence from being reordered with a read/write before a release
### Chapter 3: Multithreading

Mutexes: mutex, recursive_mutex, timed_mutex, recursive_timed_mutex
- recursive_mutex can be locked many times. it stayes locked until its unlocked as many times at it was locked. max number of locks is unspecified. throws std::system_error when it reaches the max
- try_lock_for and try_lock_until tries to lock until the time out or the lock is acquired

locks
- never call unknown functions while holding a lock. avoid calling functions altogether
- std::scoped_lock can lock many mutexes atomically
	- dont try to call a mutex already owned by another thread
	- you can take ownership of a mutex without locking - you need to use the std::adopt_lock_t flag
- std::unique_lock - stronger but more expensive than std::lock_guard
	- can be created without a mutex, without locking the mutex
	- can explicitly set/release the lock
	- recursively lock it
	- move the mutex
	- try to lock the mutex
	- delay the lock - std::defer_lock
	- std::unique_lock::swap - swaps locks
	- std::unique_lock::release - releases ownership of a mutex - lets you hand it to another mutex - but it stays locked
- std::shared_lock
	- for read/write locks - you want to have multiple threads reading data at the same time, but only one can write

std::lock
- locks many lockables in an atomic step
- lockable - data type that has functions lock, unlock, and try_lock
- can uset use std::scoped_lock instead to lock multiple locks
#### Thread-safe Initialization

3 ways:
1. constant expressions
2. std::call_once w/ std::once_flag
3. static variable with block scope

Easiest way - initialize in main thread before creating child threads

constexpr rules:
- cannot have virtual member functions or a virtual base class
- constructor must be constexpr
- every base class and nonstatic member must be initialized
- member functions must be constexpr

std::call_once w/ std::once_flag
- you can register a callable with a once_flag - ensures only one of the functions is performed.
- no invocation returns before execution is completed
- propagates exception to the caller
- useful for singletons 
	- static std::once flag - then use it for the initialization function

static variables with block scope
- created exactly once and lazily
#### Thread-Local Data

thread_local keyword
- gives each thread a copy of the variable
- similar to static, but local to a thread
- useful for porting single threaded to multithreaded programs - guarantees each thread gets a copy of the data, preventing shared mutable state

#### Condition Variables

member functions:
- notify_one() - notifies a waiting thread
- notify_all() - notifies all waiting threads
- wait(lock, ...) - waits for the notification
- wait_for(lock, relTime, ...) waits for a time duration for the notification
- wait_until(lock, absTime, ...) waits until a time point for the notification
- native_handle() returns native handle of condition variable

std::condition_variable_any - allows for user defined lock types
 
Lost Wakeup - when the sender sends a notification before the reciever gets to wait. notification gets lost and the reciever sleeps forever

Spurious wakeup - reciever wakes up, but no notification happens. pthreads and windows api can cause this. 
- stolen wakeup - before awoken thread can run, another thread kicks in

predicate - checked before wakeup or sleep

#### Cooperative Interruption

Killing a thread is a bad idea
- might not be done with its job
- might be in a critical section and locked a mutex, possibly causing a deadlock

can use std::stop_source, std::stop_token, std::stop_callback

2 ways to construct std::stop_source
- std::stop_source(); - constructs a stop_source with a new stop state
- explicit std::stop_source(std::nostopstate_t) noexcept; - constructs empty stop_source w/o a stop_state

std::stop_token
- thread safe view of the stop state - can be grabbed from a jthread or a stop_source via std::stop_source::get_token()
- stoken.stop_possible() returns true if the token has a stop state
- stoken.stop_requested()

std::stop_callback
- registers a callable for a stop token. calls the callable when the stop is requested, and destructor unregisters it
- you can register multiple callbacks for the same token - results in undefined behavior - c++ standard doesnt say which order they should be executed in

std::jthread functionality
- get_stop_source
- get_stop_token
- request_stop

std::condition_variable_any functionality
- overloads for wait/wait_for/wait_until - wakes up the thread on the condition variable
- must take a predicate

#### Semaphores

sender/reciever
- initialize the semaphore with 0 - the reciever acquire call gets blocked until the sender calls release

#### Latches and Barriers

differences?
- std::latch can be used only once, std::barrier can be used multiple times
- latch helps manage one task by multiple threads, barrier manages repeated tasks by multiple threads
- barrier lets you execute a function in the "completion step"

std::latch
- std::latch latch{x} - creates a latch with counter x
- latch.count_down(update) - atomically decrements counter by update without blocking
- latch.try_wait() - returns true if counter == 0
- latch.wait() - returns immediately if counter == 0, else it blocks
- latch.arrive_and_wait(update = 1) - counts down and then waits
- std::latch::max - returns maximum value of counter supported by implementation

std::barrier
- std::barrier can be used multiple times, and you can adjust its counter between phases
- std::barrier barrier{x} - creates a barrier with counter x
- barrier.arrive(update) - atomically decrements counter by update 
- barrier.wait() - blocks at synchronization point until completion step is done
- barrier.arrive_and_wait() - decrements count and then blocks until the next phase
- barrier.arrive_and_drop() - decrements counter for current and subsequent phase by one
- std::barrier::max - returns maximum value of counter supported by implementation

#### Tasks

Tasks
- Uses the future header
- 2 components: promise and future
	- promise executes work and puts it in a data channel
	- future picks up the result
	- promise and future can be in different thread
	- c++ runtime decides whether std::async is in a separate thread 
		- based on number of cores available, utilization of system, size of work
		- std::async automatically manages creation/lifetime
	- start policy - can specify if its in the same thread (std::launch::deferred) or another thread (std::launch::async)

std::async
- asynchronous function call
- takes a callable and its arguments, and returns a std::future

std::packaged_task - wrapper for a callable to be invoked asynchronously
- 4 steps
	1. wrap - EX: std::packaged_task<int(int, int)> sumTask([ ] (int a, int b) {return a + b;});
	2. create a future - EX: auto result = sumTask.get_future();
	3. perform calculation - EX: sumTask(2000, 11);
	4. query the result - EX: result.get();
- pack.swap(pack2) - swaps pack objects
- pack.valid() - checks if the pack has a valid function
- pack.make_ready_at_thread_exit(ex) - executes the function, available if the current thread exits
- pack.reset() - resets state of the task

std::promise
- puts a value, exception, or a notification into a shared data channel
- can serve multiple std::shared_future futures
- set_value and set_exception
- set_value_at_thread_exit(val)
- set_exception_at_thread_exit(ex)

std::future
- can ask if a promise if the value is available, grab the value, wait for the notification, create a shared future
- fut.share - returns a shared_future
- fut.get - returns result
- fut.valid - checks if shared state is available
- fut.wait - waits for result
- fut.wait_for(time) - waits for result but not longer than time - returns std::future_status
- fut.wait_until(absTime) - waits for the result until absTime - returns std::future_status
- std::future_status - ready, timeout, or deferred
	- deferred - function not started
	- ready - result ready
	- timeout - timout expired
- std::future_error thrown if you ask for the result more than once.

std::shared_future
- either use .get_future on a promise or use .share on a future
- same interface as std;:future
- lets you query promise independent of other futures
- can be copied, while std::future can only be moved

exceptions
- the callable used by std::async or std::packaged_task throws an error its stored in the shared state - you have to put the try block around future.get();

promises and futures can be used instead of condition variables
- condition variables - use if you have to synchronize repeatedly
- promise - only once - prefer if only once
- promise/future doestn need locks, doesnt need a shared variable, and doesnt cause lost/spurious wakeups
#### Synchronized Outputstreams

std::basic_syncbuf 
- wrapper around std::basic_streambuf - accumulates output in buffer. wrapper sets content to wrapped buffer when destructed
- 2 types of std::basic_osyncstream
	- std::osyncstream - std::basic_osyncstream for chars
	- std::wosyncstream - std::basic_osyncstream for wchar_t
- so if you do std::osyncstream stream(std::cout)
	- do stream << "something"; it gets flushed into std::cout once stream gets destructed
- stream.emit() emits all buffered output and executes pending flushes
- steram.get_wrapped() returns pointer to wrapped buffer

### Chapter 4: Parallel Algorithms of the STL

execution policies:
- std::execution::seq - sequential
- std::execution::par - parallel on multiple threads
- std::execution::par_unseq - parallel on multiple threads with SIMD, allows individual loop interleaving
- std::execution::unseq - parallel on multipel threads with SIMD

algorithms with execution policies do not throw exceptions, and instead just call std::terminate. 

may still cause deadlock - parallel execution policy can be executed in parallel on the same thread

new algorithms
- std::for_each
- std::for_each_n
- std::exclusive_scan - applies from left a binary callable up to the ith element (exclusive) of the range and writes result to output range. left arg is previous result
- std::inclusive_scan - same as std::exclusive_scan but includes the ith element
- std::transform_exclusive_scan - applies unary callable then applies exclusive_scan
- std::transform_inclusive_scan 
- std::reduce - applies from left a binary callable to the range nondeterministically
- std::transform_reduce -  transforms elements with unary callable then reduces

### Chapter 5: Coroutines

Coroutine - a function that can suspend and resume execution while keeping state

2 new keywords - co_await and co_yield
- co_await - suspend and resume function of an expression
- co_yield - allows for a function to return a new value on each call

Use cases:
- event-driven applications" simulations, games, servers, user interfaces
- cooperative multitasking - each task takes as much time as it needs, but avoids sleeping and waiting, letting another task run

3 types: asymmetric, first-class, stackless
- asymmetrick - goes back to the caller
- first-class - can be used as first-class functions, passed as arguments or be returned from a function
- stackless - can suspend and resume top level routine

a function is a coroutines if it uses:
- co_return
- co_await
- co_yield,
- co_await expression in a range-based for loop
- cannot have return statements or placeholder return types. they cannot have varaidic args, constexpr/consteval functions, constructors/destructors

3 parts of a coroutine
- promise
- coroutine handle
- coroutine frame

promise object
- manipulated from inside coroutine - delivers result/exception via promise
- must support this interface
	- default constructor
	- initial_suspend()
	- final_suspend noexcept()
	- unhandled_exception()
	- get_return_object()
	- return_value(val)
	- return_void()
	- yield_value(val)

coroutine handle
- non-owning handle to resume or destroy coroutine frame from outside

coroutine frame
- internal heap allocated space - has the promise object, parameters, suspension points, local variables
- lifetime of coroutine must be nested in caller lifetime
- caller of coroutine needs to know the size of the coroutine frame

awaitables 
- something you can await on
- compiler generated calls
	- start coroutine execution - co_await prom.initial_suspend()
	- co_yield value - co_await prom.yield_value(value)
	- co_return value - co_await prom.return_value(value)
	- end coroutine execution - co_await prom.final_suspend()

awaiters
- requires 3 functions
	- await_ready
	- await_suspend
	- await_resume

stopped at page 263/283

### Chapter 8: Patterns and Best Practices

"Each pattern is a three-part rule, which expresses a relation between a certain context, a problem, and a solution" - Christopher Alexander

Pattern - well-established and documented solution to a design challenge in a specific domain

Anti-pattern describes "Those that describe a bad solution to a problem which resulted in a bad situation" - Andrew Koenig
### Chapter 9: Synchronization Patterns

data races are caused by shared, mutable state

Dealing with Sharing
- 

#### Dealing with Mutating

Thread safe interface - public functions use a lock, private/protected does not
### Chapter 10: Concurrent Architecture

#### Active Object
Separates invocation from execution - client thread invokes methods, and executions are done on the active object's own thread. 

solves the following challenges
- thread invoking a cpu intensive function should not block other threads using the same object
- should be easy to synchronize access to a shared object
- requests should be adaptable to software

6 components
- proxy - interface for member functions on object
- method request class - interface for method executing on an active object - have guard methods indicating if a job is ready
- activation list - list of pending request
- scheduler - decides which request to do next
- servant - implements active object and runs in active object thread
- future - created by proxy (only needed if the request returns a result)


### Chapter 11: Best Practices