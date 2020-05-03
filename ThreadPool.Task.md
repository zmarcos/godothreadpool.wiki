# ThreadPool.Task

Provides information for the task that was performed.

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
