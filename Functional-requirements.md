## Mandatory requirements
### System requirements
* web application

### Business requirements
* authentification and autorization
* administrator and user roles

### User requirements
* ability to create/read/update/delete tasks
* task must have description and planned start/end timestamps
* if the completion timestamp is less, than the current time, user must recieve the notice 
* task can have multiple internal subtasks and multiple external tasks
* task can have multiple parent tasks and multiple children tasks
* task can have five main completion states
  * disabled (always unique draft tasks with progress equals to zero)
  * enabled (any used task with progress equals to zero)
  * active (any used task with progress from zero till the 99,(9) percent)
  * freezed (any used task with progress from zero till the 99,(9) percent, that is blocked by user)
  * completed (any used task with progress 100 %)
* task must have one and only main completion state at any moment moment
* task can have special state freezedBy
* task can have eight main internal execution states
  * serial
  * serial strict
  * concurrent
  * concurrent strict
  * parallel
  * parallel strict
  * mono
  * mono strict
* task must have one and only main internal execution state at any moment
* task can have eight nine external execution states
  * serial
  * serial strict
  * concurrent
  * concurrent strict
  * parallel
  * parallel strict
  * mono
  * mono strict
  * any
* task must have one and only main external execution state at any moment
* task can have three main metrics
  * importance
  * urgency
  * stability
* task can have special custom metrics
* task can have multiple contexts
* context can have multiple internal contexts and multiple external contexts
* user can use quick search service to find the tasks, sorted by start timestamp, whith lifetimes that belong to the time periods
  * yesterday's tasks
  * today's tasks
  * tomorrow's tasks
  * last week's tasks
  * current week's tasks
  * next week's tasks
  * last month's tasks
  * current month's tasks
  * next month's tasks
  * last quarter's tasks
  * current quarter's tasks
  * next quarter's tasks
  * last year's tasks
  * current year's tasks
  * next year's tasks
  * last five-year's tasks
  * current five-year's tasks
  * next five-year's tasks
  * tasks for all the time
  * tasks for the period, previous a given period
  * tasks for a given period
  * tasks for the period, next to a given period
* user can use extended search servise that must have several filter options, that can be used together in one search
  * search by one or several main or special completion states
  * search by one or several main or special external execution states
  * search by one or several main internal execution states
  * search by one time range
  * search by one ore several contexts
  * search by one or several main or/and special metrics
  

