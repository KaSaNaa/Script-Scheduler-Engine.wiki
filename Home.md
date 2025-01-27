# Welcome to the Script Scheduler Engine wiki

This project is designed to schedule and execute scripts at specified times. It supports various script types and provides a robust scheduling mechanism.

## Table of Contents

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Functions and Methods](Functions-and-Methods)
- [Examples](Examples)

## Prerequisites

- CMake
- GCC (Preferred) or any other C-Compiler
- json-c library

## Installation

1. Clone the repository:

   ```sh
   git clone https://github.com/KaSaNaa/Script-Scheduler-Engine.git
   cd Script-Scheduler-Engine

2. Build the project

   ```sh
   mkdir build
   cd build
   cmake ..
   make
   ```

3. Run the scheduler

   ```sh
   ./ScriptScheduler
   ```

## Configuration

### Adding a New Script

1. Edit the `config.json` file to add your script:

   ```json
   {
     "tasks": [
       {
         "script": "scripts/test1.py",
         "priority": 1
       },
       {
         "script": "scripts/test2.sh",
         "priority": 2
       }
     ]
   }

## Architecture

The project consists of the following main components:

- **Scheduler**: Manages the task queue and executes tasks at specified times.
- **Watchdog**: Monitors the scheduler and restarts it if it crashes.
- **Signal Handlers**: Handles system signals for graceful shutdown.

## File Structure

- `src/main.c`: Entry point of the application.
- `src/scheduler.c`: Contains the scheduler logic.
- `src/func.c`: Utility functions for executing scripts and handling signals.
- `include/scheduler.h`: Header file for the scheduler.
- `include/func.h`: Header file for utility functions.

## Functions and Methods

You can access a detailed guide on how these methods work to perform the required actions by clicking on them.

### main.c

#### [`main()`](Documentation/#)

The entry point of the application. It initializes the scheduler, starts the scheduler thread, loads tasks from the JSON configuration file, sets up signal handlers, and starts the watchdog.

#### [`load_tasks_from_json(const char *filename)`](Documentation/#load_tasks_from_jsonconst-char-filename)

Loads tasks from the specified JSON file and adds them to the scheduler.

### scheduler.c

#### [`initialize_scheduler()`](Documentation/#)

Initializes the scheduler by setting up necessary data structures.

#### [`start_scheduler_thread()`](Documentation/#start_scheduler_threadvoid)

Starts the scheduler in a separate thread.

#### [`add_task(Task task)`](Documentation/#add_tasktask-task)

Adds a task to the scheduler's task queue.

### func.c

#### [`execute_script(const char *script)`](Documentation/#execute_scriptconst-char-script)

Executes the specified script. Supports various script types such as Python and Bash.

#### [`handle_shutdown(int signum)`](Documentation/#handle_shutdownint-signum)

Handles system signals for graceful shutdown.

#### [`setup_signal_handlers()`](Documentation/#setup_signal_handlers)

Sets up signal handlers for SIGINT and SIGTERM.

#### [`start_watchdog()`](Documentation/#start_watchdog)

Starts the watchdog process that monitors the scheduler and restarts it if it crashes.
