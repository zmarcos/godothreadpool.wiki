# Class FutureThreadPool.Future

An object that acts as a proxy for a result that is initially unknown, but will be known in the future.

## Properties

WARNING: All properties listed here should be considered read-only.

- `var target_instance: Object`

    As defined in parameter `instance` when function `submit_task` or `submit_task_unparameterized` or `submit_task_array_parameterized` was called.

- `var target_method: String`

    As defined in parameter `method` when function `submit_task` or `submit_task_unparameterized` or `submit_task_array_parameterized` was called.

- `var target_argument`

    As defined in parameter `parameter` when function `submit_task` or `submit_task_array_parameterized` was called.

- `var result`

    Result from the execution of this task.

- `var tag`

    As defined in parameter `task_tag` when function `submit_task` or `submit_task_unparameterized` or `submit_task_array_parameterized` was called.

- `var cancelled: bool` 

    Property will be `true` if this future received a request to cancel execution.

- `var completed: bool` 

    Property will be `true` if this future executed completely.

- `var finished: bool`

    Property will be `true` if this future is considered finished and no further processing will take place.

## Functions

- `func cancel() -> void`

    This function will request the task cancellation.
    If the task is already running in another thread, cancellation will not occur.

- `func wait_for_result() -> void`

    Waits for the execution or cancellation of the task.

- `func get_result()`

    Waits for the execution or cancellation of the task, and returns the property `result`.
