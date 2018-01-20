## Main completion states description
* main states are
  * disabled
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be equal to zero
  * enabled
    * any task, prepared for task
    * progress must be equal to zero
  * active (any used task with progress from zero till the 99,(9) percent)
    * any started task, active in the current moment
    * progress must be from zero till the 99,(9) percent
  * freezed (any used task with progress from zero till the 99,(9) percent, that is blocked by user)
    * any started task, blocked in the current moment by user
    * progress must be from zero till the 99,(9) percent
  * completed (any used task with progress 100 %)
    * any successfully completed task
    * progress must be equal to 100 percent

## Switching between the main task's states basic rules
* to disabled state from any other
  * checking that fields set is unique
  * when user creating draft task the progress is automatically setting to zero
  * when user creating the draft from existing task, the clone of the existing task is creating and the clone's progress is automatically setting to zero



## 