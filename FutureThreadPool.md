# Class FutureThreadPool

A GDScript Thread Pool with Futures.

## Signals

- `signal task_completed(task)`

    When a Future completes its task, and the result can be consulted.

    Argument `task` is the Future and can be casted to class [`FutureThreadPool.Future`](FutureThreadPool.Future.md).

## Properties

- `var use_signals: bool`

    This property controls whether the thread pool should emit signals.

## Functions

- `func submit_task(instance: Object, method: String, parameter, task_tag = null) -> Future`

    This function submits a task for execution.
    Parameter `instance` is the object where task will execute, `method` is the function to call on the task, `parameter` is the argument passed to the function being called, and `task_tag` can be used to help identify this task later.
  
    This is equivalent to calling `instance.call(method, parameter)`.

- `func submit_task_unparameterized(instance: Object, method: String, task_tag = null) -> Future`
  
    This function also submits a task for execution, useful for tasks without parameters.

    This is equivalent to calling `instance.call(method)`.

- `func submit_task_array_parameterized(instance: Object, method: String, parameter: Array, task_tag = null) -> Future`

    Yet another function to submit a task for execution, useful for tasks with many parameters.

    This is equivalent to calling `instance.callv(method, parameter)`.

- `func shutdown()`

    Cancels the execution of pending tasks.

    After calling `shutdown()`, the thread pool will:
     - continue the tasks that were already running 
     - cancel pending tasks
     - ignore new tasks submission

    ### Notes
    When the player asks to leave the game, this function is called automatically.
