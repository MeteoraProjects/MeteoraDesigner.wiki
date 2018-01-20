## Mandatory requirements
* web application
* authentification and autorization
* ability to create/read/update/delete tasks
* task must have description and planned start/end timestamps
* task can have multiple internal subtasks and multiple external tasks
* task can have multiple parent tasks and multiple children tasks
* task can have five main completion states (disabled, enabled, active, freezed, completed)
* task can have special state freezedBy
* task must have one and only main completion state at any moment moment
* task can have eight main internal execution states (serial, serial strict, concurrent, concurrent strict, parallel, parallel strict, mono, mono strict)
* task must have one and only main internal execution state at any moment
* task can have eight nine external execution states (serial, serial strict, concurrent, concurrent strict, parallel, parallel strict, mono, mono strict, any)
* task must have one and only main external execution state at any moment
* task can have main metrics (importance, urgency and stability)
* task can have special custom metrics
* task can have multiple contexts
* context can have multiple internal contexts and multiple external contexts
