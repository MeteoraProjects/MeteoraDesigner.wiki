## Self completion states description
* description - describing the task's self conditions in the context of the completeon stage
* mandatory - task must have one and only self completion state at any moment
* list - self completeon states are
  * disabled
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be equal to zero
  * enabled
    * any task, prepared for execution
    * internal tasks can have any states and progresses
    * progress must be equal to zero
  * active
    * any started task, active in the current moment
    * internal tasks can have any states and progresses
    * progress must be from zero till the 99,(9) percent
  * freezed
    * any started task, blocked in the current moment by user
    * internal tasks can have any states and progresses
    * progress must be from zero till the 99,(9) percent
    * progress changing is blocked (except the case if one of force inherited states is exists)
  * completed
    * any successfully completed task
    * internal tasks must be completed (except the cases, when the task has non-strict internal execution state, then completed and freezed states are permitted)
    * progress must be equal to 100 percent
  * tentative
    * any task that is completed with non-strict internal execution state, but the internal subtask is switched to active or enabled self completion state 
    * progress can be any percent

## Switching between the self task's states basic rules
* to disabled state is possible from any other state
  * checking that fields set is unique
  * when user creating draft task the progress of the task is automatically setting to zero
  * when user creating the draft from existing task
    * the clone of the existing task is creating and the clone's progress is automatically setting to zero
  * optional - logging the changing state
* to enabled state is possible from any other state
  * the progress of the task and all internal tasks is automatically setting to zero
  * when user creating new task the state is automatically setting to enabled
  * optional - logging the changing state
* to active state is possible from enabled, freezed and completed states
  * the progress of the task must be less than 100%
  * optional - logging the changing state
* to freezed state is possible from enabled, active and completed states
  * the progress of the task must be less than 100%
  * optional - logging the changing state
* to completed state is possible from enabled, active and freezed states
  * the progress of the task and all internal tasks must be equal to 100, automatical check (except the cases for non-strict execution state owners, when even after completions status internal tasks can be still freezed and have progress lesser than 100%)
  * optional - logging the changing state

## Inherited completion states description
* description - describing the inherited conditions in the context of the completion 
* optional - task can have multiple inherited completion state at any moment
* list - inherited completeon states are
  * freezedBy
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be equal to zero
## 