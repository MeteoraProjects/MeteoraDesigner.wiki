# Internal execution states
## Internal execution states description
* internal execution states core semantic
  * internal execution states describes types of execution of any considered task in the context of order of execution of the task's internal subtasks (only adjacent internal relatives) and the way how the internal subtask's completion states can influence all other tasks (that have any relations with the considered task)
  * any task must have only one internal execution state at any moment
  * considered task with any of the internal execution states doesn't have to be unique
  * any execution state can be used simultaneously with any completion state
  * any internal task of the considered task must have one of the corresponding external tasks
* internal execution states are
  * serial
    * serial is state for task's that internal tasks must execute only in sequence and one and only task is permitted to execution in the context of the given task at any moment (but can be the cases, when simultaneously several the subtasks of the considered tasks is executing in the contexts of other external tasks, that is owners of that subtasks, and in the context of the considered task)
    * in case if the current tasks are done and the next task of the sequence to do is freezed, the application shift's the permitted task's position to the next enabled or active
  * serial strict
    * serial strict is state for task's that internal tasks must execute only in sequence and one and only task is permitted to execution in the context of the given task at any moment (but can be the cases, when simultaneously several the subtasks of the considered tasks is executing in the contexts of other external tasks, that is owners of that subtasks, and in the context of the considered task)
    * in case if any relative of considered is freezed, the application automatically setting to the current task freezedBy pointed completion state
  * concurrent
  * concurrent strict

    * in case if any relative of considered is freezed, the application automatically setting to the current task freezedBy pointed completion state
  * parallel
  * parallel strict

    * in case if any relative of considered is freezed, the application automatically setting to the current task freezedBy pointed completion state
  * mono
  * mono strict

    * in case if any relative of considered is freezed, the application automatically setting to the current task freezedBy pointed completion state

## Internal execution states transitions

# External execution states
## External execution states description
## External execution states transitions