# Documentation

## `scheduler.c`

### `start_scheduler_thread(void)`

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

### `add_task(Task task)`

```c
bool add_task(Task task) {
    pthread_mutex_lock(&queue_mutex);
    if (task_count >= MAX_TASKS) {
        pthread_mutex_unlock(&queue_mutex);
        return false;
    }
    task_queue[task_count++] = task;
    pthread_cond_signal(&queue_cond);
    pthread_mutex_unlock(&queue_mutex);
    return true;
}

```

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

```c
void execute_script(const char *script) {
    char cwd[256];
    if (getcwd(cwd, sizeof(cwd)) != NULL) {
        printf("Current working dir: %s\n", cwd);
    } else {
        perror("getcwd() error");
    }
    if (access(script, F_OK) != -1) {
        printf("Script file exists: %s\n", script);
    } else {
        printf("Script file does not exist: %s\n", script);
        return;
    }
    if (access(script, X_OK) != 0) {
        printf("Script file is not executable: %s\n", script);
        return;
    }
    char command[256];
    const char *ext = strrchr(script, '.');
    if (ext != NULL) {
        if (strcmp(ext, ".sh") == 0) {
            snprintf(command, sizeof(command), "bash %s", script);
        } else if (strcmp(ext, ".py") == 0) {
            snprintf(command, sizeof(command), "python3 %s", script);
        } else {
            printf("Unsupported script type: %s\n", ext);
            return;
        }
    } else {
        printf("No file extension found in script: %s\n", script);
        return;
    }
    printf("Executing command: %s\n", command);
    int result = system(command);
    if (result != 0) {
        printf("Command execution failed with code: %d\n", result);
    }
}
```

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

   ```c
   if (access(script, F_OK) != -1) {
       printf("Script file exists: %s\n", script);
   } else {
       printf("Script file does not exist: %s\n", script);
       return;
   }
   ```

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

   ```c
   char command[256];
   const char *ext = strrchr(script, '.');
   if (ext != NULL) {
       if (strcmp(ext, ".sh") == 0) {
           snprintf(command, sizeof(command), "bash %s", script);
       } else if (strcmp(ext, ".py") == 0) {
           snprintf(command, sizeof(command), "python3 %s", script);
       } else {
           printf("Unsupported script type: %s\n", ext);
           return;
       }
   } else {
       printf("No file extension found in script: %s\n", script);
       return;
   }
   ```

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
