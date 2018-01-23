# Internal execution states
## Internal execution states description
* internal execution states core semantic
  * internal execution states describes types of execution of any considered task in the context of order of execution of the task's internal subtasks (only adjacent internal relatives) and the way how the internal subtask's completion states can influence all other tasks (that have any relations with the considered task)
  * any task must have only one internal execution state at any moment
* internal execution states are
  * serial
    * serial is state for task's that internal tasks must execute only in sequence, one task is permitted to execution in the context of the given task at any moment (but can be the cases, when simultaniously several the subtasks of the considered tasks is executing in the contexts of other external tasks, that is owners of that subtasks, and in the context of the considered task) 
  * serial strict
  * concurrent
  * concurrent strict
  * parallel
  * parallel strict
  * mono
  * mono strict

## Internal execution states transitions

# External execution states
## External execution states description
## External execution states transitions