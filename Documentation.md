# Documentation

## `scheduler.c`

### `start_scheduler_thread(void)`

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

### `add_task(Task task)`

The `add_task` function is responsible for adding a new task to the task queue in a thread-safe manner. This function uses POSIX thread (pthread) synchronization mechanisms to ensure that the task queue is accessed safely by multiple threads. Let's break down the function step by step:

1. **Locking the Mutex**:

   ```c
   pthread_mutex_lock(&queue_mutex);
   ```

   The function begins by locking the `queue_mutex` using `pthread_mutex_lock`. This ensures that only one thread can access the critical section of code that modifies the task queue at a time, preventing race conditions.

2. **Checking the Queue Capacity**:

   ```c
   if (task_count >= MAX_TASKS) {
       pthread_mutex_unlock(&queue_mutex);
       return false;
   }
   ```

   The function checks if the task queue has reached its maximum capacity (`MAX_TASKS`). If the queue is full, it unlocks the mutex using `pthread_mutex_unlock` and returns `false`, indicating that the task could not be added.

3. **Adding the Task to the Queue**:

   ```c
   task_queue[task_count++] = task;
   ```

   If there is space in the queue, the function adds the new task to the `task_queue` at the position indicated by `task_count`. It then increments `task_count` to reflect the addition of the new task.

4. **Signaling the Condition Variable**:

   ```c
   pthread_cond_signal(&queue_cond);
   ```

   After adding the task, the function signals the `queue_cond` condition variable using `pthread_cond_signal`. This wakes up any threads that are waiting for tasks to be added to the queue, allowing them to proceed with processing the new task.

5. **Unlocking the Mutex**:

   ```c
   pthread_mutex_unlock(&queue_mutex);
   ```

   The function then unlocks the `queue_mutex` using `pthread_mutex_unlock`, allowing other threads to access the task queue.

6. **Returning Success**:

   ```c
   return true;
   ```

   Finally, the function returns `true` to indicate that the task was successfully added to the queue.

In summary, the `add_task` function ensures that tasks are added to the task queue in a thread-safe manner by using a mutex to protect the critical section and a condition variable to signal waiting threads. This allows multiple threads to safely add and process tasks concurrently.

## `func.c`

### `execute_script(const char *script)`

The `execute_script` function is designed to execute a script file specified by the `script` parameter. It performs several checks and preparations before actually running the script. Let's break down the function step by step:

1. **Get Current Working Directory**:

   ```c
   char cwd[256];
   if (getcwd(cwd, sizeof(cwd)) != NULL) {
       printf("Current working dir: %s\n", cwd);
   } else {
       perror("getcwd() error");
   }
   ```

   The function first attempts to retrieve the current working directory using the `getcwd` function. If successful, it prints the current directory. If it fails, it prints an error message using `perror`.

2. **Check if Script File Exists**:

   The function then checks if the script file exists using the `access` function with the `F_OK` flag. If the file exists, it prints a confirmation message. If the file does not exist, it prints an error message and returns early.

3. **Check if Script File is Executable**:

   ```c
   if (access(script, X_OK) != 0) {
       printf("Script file is not executable: %s\n", script);
       return;
   }
   ```

   Next, the function checks if the script file is executable using the `access` function with the `X_OK` flag. If the file is not executable, it prints an error message and returns early.

4. **Determine Script Type and Prepare Command**:

   The function then determines the type of the script based on its file extension. It uses the `strrchr` function to find the last occurrence of a dot (`.`) in the script file name. If an extension is found, it checks if the extension is `.sh` (for shell scripts) or `.py` (for Python scripts) and prepares the appropriate command using `snprintf`. If the extension is unsupported or not found, it prints an error message and returns early.

5. **Execute the Command**:

   ```c
   printf("Executing command: %s\n", command);
   int result = system(command);
   if (result != 0) {
       printf("Command execution failed with code: %d\n", result);
   }
   ```

   Finally, the function prints the command to be executed and uses the `system` function to run it. If the command execution fails (i.e., the return code is not zero), it prints an error message with the failure code.

In summary, the `execute_script` function performs several checks to ensure the script file exists and is executable, determines the appropriate command to run based on the script's file extension, and then executes the command. It provides detailed logging at each step to help diagnose any issues that may arise.

### `log_error(const char *message)`

The `log_error` function is designed to log error messages to a file. It takes a single parameter, `message`, which is a string containing the error message to be logged. Let's break down the function step by step:

1. **Opening the Log File**:

   ```c
   FILE *log_file = fopen("logs/scheduler.log", "a");
   ```

   The function attempts to open the log file `scheduler.log` in append mode (`"a"`). This means that new log entries will be added to the end of the file without overwriting existing content. If the file does not exist, it will be created.

2. **Checking if the File Opened Successfully**:

   ```c
   if (log_file) {
   ```

   The function checks if the file was successfully opened. If `log_file` is not `NULL`, the file was opened successfully.

3. **Getting the Current Time**:

   ```c
   time_t now = time(NULL);
   char timestamp[20];
   strftime(timestamp, sizeof(timestamp), "%Y-%m-%d %H:%M:%S", localtime(&now));
   ```

   The function retrieves the current time using the `time` function and stores it in the `now` variable. It then formats the current time as a timestamp string in the format `YYYY-MM-DD HH:MM:SS` using the `strftime` function.

4. **Writing the Log Entry**:

   ```c
   fprintf(log_file, "[%s] ERROR: %s: %s\n", timestamp, message, strerror(errno));
   ```

   The function writes the log entry to the file using `fprintf`. The log entry includes the timestamp, the error message passed to the function, and the string representation of the current value of `errno` (a global variable that stores the error code of the last system call that failed). The `strerror` function is used to convert the `errno` value to a human-readable string.

5. **Closing the Log File**:

   ```c
   fclose(log_file);
   ```

   After writing the log entry, the function closes the log file using `fclose` to ensure that all data is properly flushed to the file and resources are released.

6. **Handling File Open Failure**:

   ```c
   } else {
     perror("Failed to open log file. Create the directory /log if it does not exist.");
   }
   ```

   If the log file could not be opened, the function prints an error message to the standard error stream using `perror`. This message indicates that the log file could not be opened and suggests creating the

logs

 directory if it does not exist.

In summary, the `log_error` function provides a way to log error messages to a file with a timestamp and additional error information. It ensures that log entries are appended to the file and handles cases where the log file cannot be opened. This function is useful for debugging and monitoring the behavior of the application.

### `execute_script_with_retries(const char *script)`

The `execute_script_with_retries` function is designed to execute a script with a specified number of retries in case of failure. This function ensures that the script is given multiple attempts to run successfully before giving up. Let's break down the function step by step:

1. **Initialize Retry Counter**:

   ```c
   int retries = 0;
   ```

   The function starts by initializing a counter variable `retries` to zero. This counter will keep track of the number of attempts made to execute the script.

2. **Retry Loop**:

   ```c
   while (retries < MAX_RETRIES) {
   ```

   The function enters a `while` loop that continues as long as the number of retries is less than `MAX_RETRIES`. The `MAX_RETRIES` constant defines the maximum number of attempts allowed.

3. **Execute Script**:

   ```c
   if (system(script) == 0) {
     return;
   }
   ```

   Inside the loop, the function attempts to execute the script using the `system` function. The `system` function runs the command specified by the `script` parameter in a subshell. If the script executes successfully (i.e., the return value of `system` is `0`), the function returns immediately, indicating success.

4. **Increment Retry Counter and Log Error**:

   ```c
   retries++;
   log_error("Retrying script execution");
   ```

   If the script execution fails (i.e., the return value of `system` is not `0`), the function increments the `retries` counter and logs an error message using the `log_error` function. The error message indicates that the script execution is being retried.

5. **Max Retries Reached**:

   ```c
   log_error("Max retries reached, giving up");
   ```

   If the loop exits because the number of retries has reached `MAX_RETRIES`, the function logs an error message indicating that the maximum number of retries has been reached and the function is giving up on executing the script.

### `*execute_script_thread(void *arg)`

The `execute_script_thread` function is designed to be used as the entry point for a new thread that will execute a script. This function is intended to be run in a separate thread, allowing scripts to be executed concurrently without blocking the main program. Let's break down the function step by step:

1. **Function Signature**:

   ```c
   void *execute_script_thread(void *arg)
   ```

   The function is declared to return a `void *` and take a single `void *` argument. This signature is required for functions that are used as thread entry points with the POSIX thread (pthread) library.

2. **Casting the Argument**:

   ```c
   char *script = (char *)arg;
   ```

   The function begins by casting the `arg` parameter to a `char *`. This is because the `arg` parameter is expected to be a pointer to a string (the script file name) when the thread is created. The cast converts the generic `void *` pointer to a specific `char *` pointer.

3. **Executing the Script with Retries**:

   ```c
   execute_script_with_retries(script);
   ```

   The function then calls `execute_script_with_retries`, passing the script file name as an argument. The `execute_script_with_retries` function attempts to execute the script, retrying if it fails, up to a maximum number of retries.

4. **Returning from the Thread**:

   ```c
   return NULL;
   ```

   After the script execution completes (whether successful or after exhausting retries), the function returns `NULL`. This return value is required by the pthread library, even if it is not used by the calling code.

### `run_scheduler_concurrent(void)`

The `run_scheduler_concurrent` function is designed to run the scheduler in a concurrent manner, continuously processing tasks from a queue. This function uses POSIX threads (pthread) to manage concurrency and synchronization mechanisms to ensure thread safety. Let's break down the function step by step:

1. **Thread Declaration**:

   ```c
   pthread_t threads[MAX_TASKS];
   ```

   The function declares an array of `pthread_t` variables named `threads` with a size defined by `MAX_TASKS`. This array will hold the thread identifiers for the threads that will be created to execute tasks.

2. **Infinite Loop**:

   ```c
   while (1) {
   ```

   The function enters an infinite loop, ensuring that the scheduler continuously runs and processes tasks as they are added to the queue.

3. **Locking the Mutex**:

   ```c
   pthread_mutex_lock(&queue_mutex);
   ```

   The function locks the `queue_mutex` using `pthread_mutex_lock` to ensure exclusive access to the task queue. This prevents race conditions when accessing or modifying the queue.

4. **Waiting for Tasks**:

   ```c
   while (task_count == 0) {
       pthread_cond_wait(&queue_cond, &queue_mutex);
   }
   ```

   If the task queue is empty (`task_count == 0`), the function waits on the `queue_cond` condition variable. The `pthread_cond_wait` function releases the `queue_mutex` and puts the thread to sleep until a task is added to the queue and `pthread_cond_signal` is called. When the condition is signaled, the mutex is re-acquired, and the thread continues execution.

5. **Retrieving and Removing the Task**:

   ```c
   Task task = task_queue[0];
   for (int i = 1; i < task_count; i++) {
       task_queue[i - 1] = task_queue[i];
   }
   task_count--;
   ```

   The function retrieves the first task from the `task_queue` and shifts the remaining tasks forward to fill the gap. It then decrements `task_count` to reflect the removal of the task.

6. **Unlocking the Mutex**:

   ```c
   pthread_mutex_unlock(&queue_mutex);
   ```

   After modifying the task queue, the function unlocks the `queue_mutex` using `pthread_mutex_unlock`, allowing other threads to access the queue.

7. **Creating and Joining the Thread**:

   ```c
   pthread_create(&threads[0], NULL, execute_script_thread, (void *)task.script_name);
   pthread_join(threads[0], NULL);
   ```

   The function creates a new thread to execute the task using `pthread_create`. The new thread runs the `execute_script_thread` function, passing the script name as an argument. The function then waits for the thread to complete using `pthread_join`. This ensures that the task is fully executed before the scheduler processes the next task.

In summary, the `run_scheduler_concurrent` function continuously processes tasks from a queue in a thread-safe manner. It uses a mutex to protect the task queue, a condition variable to wait for tasks, and threads to execute tasks concurrently. This design allows the scheduler to efficiently manage and execute tasks as they are added to the queue.

### `handle_shutdown(int signum)`

The `handle_shutdown` function is designed to handle shutdown signals in a graceful manner. This function is typically used as a signal handler for signals such as `SIGINT` (interrupt signal) and `SIGTERM` (termination signal). Let's break down the function step by step:

1. **Function Signature**:

   ```c
   void handle_shutdown(int signum)
   ```

   The function is declared to return `void` and takes a single integer parameter `signum`, which represents the signal number that triggered the handler.

2. **Unused Parameter**:

   ```c
   (void)signum; // Unused parameter
   ```

   The `(void)signum` line is used to explicitly mark the `signum` parameter as unused. This is a common practice to avoid compiler warnings about unused parameters. Although the signal number is passed to the function, it is not used within the function body.

3. **Logging the Shutdown**:

   ```c
   log_error("Scheduler shutting down gracefully..");
   ```

   The function calls `log_error` to log a message indicating that the scheduler is shutting down gracefully. This log entry helps in tracking and debugging the shutdown process, providing a timestamped record of when the shutdown occurred.

4. **Exiting the Program**:

   ```c
   exit(0);
   ```

   Finally, the function calls `exit(0)` to terminate the program. The `exit` function performs a clean shutdown of the program, closing all open files and releasing resources. The argument `0` typically indicates a successful termination.

In summary, the `handle_shutdown` function is a signal handler that logs a shutdown message and terminates the program gracefully when a shutdown signal is received. It ensures that the shutdown process is recorded in the log and that the program exits cleanly, releasing all resources. This function is essential for handling unexpected interruptions and ensuring that the scheduler can shut down without leaving resources in an inconsistent state.

### `setup_signal_handlers()`

The `setup_signal_handlers` function is designed to set up signal handlers for specific signals in a C program. Signal handlers are functions that are called in response to specific signals, allowing the program to handle events such as interrupts or termination requests. Let's break down the function step by step:

1. **Function Signature**:

   ```c
   void setup_signal_handlers()
   ```

   The function is declared to return `void` and takes no parameters. It is intended to be called during the program's initialization to set up the necessary signal handlers.

2. **Setting Up the SIGINT Handler**:

   ```c
   signal(SIGINT, handle_shutdown);
   ```

   The `signal` function is called to set up a handler for the `SIGINT` signal. The `SIGINT` signal is typically sent when the user presses `Ctrl+C` in the terminal, indicating an interrupt request. The `handle_shutdown` function is specified as the handler for this signal. When the `SIGINT` signal is received, the `handle_shutdown` function will be called to handle the interrupt.

3. **Setting Up the SIGTERM Handler**:

   ```c
   signal(SIGTERM, handle_shutdown);
   ```

   Similarly, the `signal` function is called to set up a handler for the `SIGTERM` signal. The `SIGTERM` signal is a termination request sent to the program, often used to request a graceful shutdown. The `handle_shutdown` function is specified as the handler for this signal as well. When the `SIGTERM` signal is received, the `handle_shutdown` function will be called to handle the termination request.

In summary, the `setup_signal_handlers` function sets up signal handlers for the `SIGINT` and `SIGTERM` signals, both of which are common signals used to request program termination. By associating these signals with the `handle_shutdown` function, the program ensures that it can handle interrupt and termination requests gracefully, logging the shutdown and performing any necessary cleanup before exiting. This setup is crucial for maintaining the stability and reliability of the program, especially in environments where it may be subject to unexpected interruptions.

### `start_watchdog()`

The `start_watchdog` function is designed to create a watchdog process that continuously monitors and restarts the scheduler process if it crashes. This function uses the `fork` system call to create new processes and ensures that the scheduler is always running. Let's break down the function step by step:

1. **Forking the Watchdog Process**:

   ```c
   pid_t pid = fork();
   if (pid == 0) {
   ```

   The function begins by calling `fork` to create a new process. The `fork` function creates a child process that is a duplicate of the parent process. The `pid` variable will be `0` in the child process and the process ID of the child in the parent process. If `pid` is `0`, the code is executing in the child process, which will act as the watchdog.

2. **Watchdog Process Loop**:

   ```c
   while (1) {
   ```

   The child process (watchdog) enters an infinite loop, ensuring that it continuously monitors the scheduler process.

3. **Forking the Scheduler Process**:

   ```c
   int status;
   pid_t scheduler_pid = fork();
   if (scheduler_pid == 0) {
     // Child process: Scheduler
     run_scheduler_concurrent();
     exit(0);
   }
   ```

   Inside the loop, the watchdog process calls `fork` again to create another child process, which will run the scheduler. If `scheduler_pid` is `0`, the code is executing in the scheduler process. The scheduler process calls `run_scheduler_concurrent` to start the scheduler and then exits using `exit(0)`.

4. **Monitoring the Scheduler Process**:

   ```c
   waitpid(scheduler_pid, &status, 0);
   log_error("Scheduler Crashed, restarting...");
   ```

   The watchdog process waits for the scheduler process to terminate using `waitpid`. The `waitpid` function suspends execution of the calling process until the specified child process (scheduler) terminates. If the scheduler process crashes or exits, `waitpid` returns, and the watchdog logs an error message indicating that the scheduler crashed and will be restarted. The loop then repeats, forking a new scheduler process.

In summary, the `start_watchdog` function creates a watchdog process that continuously monitors the scheduler process. If the scheduler crashes, the watchdog logs an error message and restarts the scheduler. This ensures that the scheduler is always running, providing robustness and reliability to the system. The use of `fork` and `waitpid` allows the watchdog to create and monitor the scheduler process effectively.

### `load_tasks_from_json(const char *filename)`

The `load_tasks_from_json` function is designed to load tasks from a JSON configuration file and add them to the task queue. This function reads the JSON file, parses its content, and extracts task information to be added to the scheduler. Let's break down the function step by step:

1. **Opening the JSON File**:

   ```c
   FILE *file = fopen(filename, "r");
   if (!file)
   {
       perror("Failed to open config.json");
       return;
   }
   ```

   The function begins by attempting to open the JSON file specified by the `filename` parameter in read mode (`"r"`). If the file cannot be opened, it prints an error message using `perror` and returns early.

2. **Reading the File Content**:

   ```c
   fseek(file, 0, SEEK_END);
   long length = ftell(file);
   fseek(file, 0, SEEK_SET);
   char *data = malloc(length + 1);
   fread(data, 1, length, file);
   fclose(file);
   data[length] = '\0';
   ```

   The function uses `fseek` and `ftell` to determine the length of the file. It then allocates memory to hold the file content and reads the content into the allocated memory using `fread`. After reading the content, it closes the file with `fclose` and null-terminates the data string.

3. **Parsing the JSON Content**:

   ```c
   struct json_object *parsed_json;
   struct json_object *tasks;
   struct json_object *task;
   struct json_object *script;
   struct json_object *priority;
   size_t n_tasks;
   size_t i;
   parsed_json = json_tokener_parse(data);
   json_object_object_get_ex(parsed_json, "tasks", &tasks);
   n_tasks = json_object_array_length(tasks);
   ```

   The function parses the JSON content using `json_tokener_parse` and retrieves the `tasks` array from the parsed JSON object. It also initializes variables to hold individual task objects and their properties. The number of tasks in the array is determined using `json_object_array_length`.

4. **Extracting and Adding Tasks**:

   ```c
   for (i = 0; i < n_tasks; i++) {
       task = json_object_array_get_idx(tasks, i);
       json_object_object_get_ex(task, "script", &script);
       json_object_object_get_ex(task, "priority", &priority);
       Task new_task = {
           .script_name = strdup(json_object_get_string(script)),
           .priority = json_object_get_int(priority)
       };
       add_task(new_task);
   }
   ```

   The function iterates over the tasks array, extracting the `script` and `priority` properties for each task. It creates a new `Task` structure for each task, setting the `script_name` and `priority` fields. The `strdup` function is used to duplicate the script name string. Each new task is then added to the task queue using the `add_task` function.

5. **Cleaning Up**:

   ```c
   free(data);
   json_object_put(parsed_json);
   ```

   After processing all tasks, the function frees the allocated memory for the file content and releases the parsed JSON object using `json_object_put`.

In summary, the `load_tasks_from_json` function reads a JSON configuration file, parses its content to extract task information, and adds the tasks to the scheduler's task queue. It ensures that the file is read correctly, the JSON content is parsed, and the tasks are properly added to the queue, providing a way to dynamically load tasks from a configuration file.
