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