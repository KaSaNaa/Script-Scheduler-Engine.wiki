# Documentation of Methods and Their Flow of Process

## `start_scheduler_thread(void)`

```c
void start_scheduler_thread(void) {
pthread_t scheduler_thread;
pthread_create(&scheduler_thread, NULL, scheduler_thread_func, NULL);
pthread_detach(scheduler_thread);
}
```

The `start_scheduler_thread` function is responsible for creating and starting a new thread that will run the scheduler. This function uses the POSIX thread (pthread) library to manage threading in a C program. Let's break down the function step by step:

1. **Thread Declaration**:

   ```c
   pthread_t scheduler_thread;
   ```

   This line declares a variable of type `pthread_t` named `scheduler_thread`. This variable will hold the identifier for the new thread that will be created.

2. **Creating the Thread**:

   ```c
   pthread_create(&scheduler_thread, NULL, scheduler_thread_func, NULL);
   ```

   The `pthread_create` function is called to create a new thread. It takes four arguments:
   - A pointer to the `pthread_t` variable that will hold the thread identifier.
   - An optional `pthread_attr_t` attribute object (set to `NULL` here, meaning default attributes are used).
   - A pointer to the function that the new thread will execute (`scheduler_thread_func` in this case).
   - An optional argument to pass to the thread function (set to `NULL` here).

   The `pthread_create` function starts the new thread, which begins executing the `scheduler_thread_func` function.

3. **Detaching the Thread**:

    ```c
    pthread_detach(scheduler_thread);
   ```

   The `pthread_detach` function is called to detach the newly created thread. Detaching a thread means that its resources will be automatically released back to the system when the thread terminates, without the need for another thread to join with it using `pthread_join`. This is useful for threads that run independently and do not need to return a result to the creating thread.

By calling `pthread_create` and `pthread_detach`, the `start_scheduler_thread` function ensures that the scheduler runs in a separate thread, allowing the main program to continue executing concurrently. This is essential for a scheduling system, as it allows tasks to be managed and executed in the background without blocking the main program's execution.
