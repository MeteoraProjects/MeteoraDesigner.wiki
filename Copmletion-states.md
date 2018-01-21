## Self completion states description
* completion states core semantic
   * describing a task's self conditions in the context of the completeon stage
   * a task must have one and only self completion state at any moment
* self completeon states are
  * disabled
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be equal to zero
  * enabled
    * initial state for all new tasks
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
    * progress changing is blocked
  * completed
    * any successfully completed task
    * internal tasks must be completed (except the cases, when the task has non-strict internal execution state, then completed and freezed states are permitted)
    * progress must be equal to 100 percent
  * tentative
    * any task that is completed with non-strict internal execution state, but the internal subtask (after the completion of the master task) is switched to active or enabled self completion state 
    * progress can be any percent

## Switching between the self task's states (basic rules)
* to disabled state is possible from any other state
  * (trigger_setSelfComplitionStateDisabled)
    * when user creating draft task the progress of the task is automatically setting to zero
    * when user creating the draft from existing task or from draft
      * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
      * user have the option to save the existing/draft internal subtasks (and recursievly subtask's internal relatives) or the clones
      * user have the option to forsibly switch the existing/draft task's internal subtask's (and recursievly subtask's internal relatives) states to disabled
  * (preCondition2.1()) must check that all fields set is unique
  * (preCondition2.2()) must verify task's (or task's with internal relatives and recursievly subtask's internal relatives) safe completion state is disabled
  * (preCondition2.3()) must verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.4()) and renew all pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.5()) optional - logging the changing state
* to enabled state is possible from any other state
  * (trigger_setSelfComplitionStateEnabled)
    * the progress of the task is automatically setting to zero
    * when user creating new task from existing task or from draft
      * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
      * user have the option to save the existing/draft internal subtasks (and recursievly subtask's internal relatives) or the clones
      * user have the option to forsibly switch the existing/draft task's internal subtask's  (and recursievly subtask's internal relatives) states to enabled
  * (preCondition2.1()) must verify task's (or task's with internal relatives and recursievly subtask's internal relatives) self completion state is enabled 
  * (preCondition2.2()) must verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) and renew all pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) optional - logging the changing state
* to active state is possible from enabled, freezed and completed states
  * the progress of the task must be less than 100%
  * optional - logging the changing state
* to freezed state is possible from enabled, active and completed states
  * the progress of the task must be less than 100%
  * optional - logging the changing state
* to completed state is possible from enabled, active and freezed states
  * the progress of the task and all internal tasks must be equal to 100, automatical check (except the cases for non-strict execution state owners, when even after completions status internal tasks can be still freezed and have progress lesser than 100%)
  * optional - logging the changing state
* to tentative state is possible from completed state
  * progress of the task and it's internal tasks can be any value
  * optional - logging the changing state

## <a name="pointedCompletionStates">Pointed completion states description</a>
* pointed completion core semantics 
    * describing the pointed conditions in the context of the completion
    * a task can have none, one or two pointed completion states at any moment
    * pointed completion states priority
      * pointed completion states have higher priority, than self completion states
      * pointed completion states priority in the descending order
         * forciblyUnlockedBy and forciblyUnlocked
         * freezedBy
* pointed completion states are
  * freezedBy
    * the freezedBy state can be applied for not finished
      * internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
      * external relatives for freezedBy task (strict internal execution state, all external, parent, children tasks and recursievly all their relatives with srtict internal execution state)
    * progress can by from zero to 99,(9)%
    * progress changing is blocked (except the case if state forciblyUnlockedBy or forciblyUnlocked is exist)
 * forciblyUnlockedBy and forciblyUnlocked states
   * interchangeable states, at one moment can be only one state
     * forciblyUnlockedBy
       * this state is for tasks that have freezedBy point completion status, describing that task (or multiple tasks) exist, so freezedBy task's self completion state and progress can be changed exclusively by unlockers (except the case, if the freezedBy task is freezed, then the common internal execution states rules is acting)
       * progress can by from zero to 100%
     * forciblyUnlocked
       * this state is for tasks that have freezedBy point completion status, describing any task can change self completion state and progress of the freezedBy task (except the case, if the freezedBy task is freezed, then the common internal execution states rules is acting)
       * progress can by from zero to 100%

## Switching between the pointed task's states (basic rules)
* to freezedBy state can be added to any task
  * the freezedBy state can be applied for not finished
    * internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
    * external relatives for freezedBy task (strict internal execution state, all external, parent, children tasks and recursievly all their relatives with srtict internal execution state)
  * when task is freezedBy the progress is blocked
  * optional - logging the changing state
* to forciblyUnlockedBy state can be added to any task
  * the state can be applied for internal (not finished), external (not finished), children (not finished) of the freezed task only in the case, if the task to unlock has freezedBy state
  * only the unlocking task can change the state and progress of the freezedBy tasks
  * optional - logging the changing state
* to forciblyUnlocked state can be added to any task
  * the state can be applied for internal (not finished), external (not finished), children (not finished) of the freezed task only in the case, if the task to unlock has freezedBy state
  * any task can change the state and progress of the freezedBy tasks (of course, if it doesn't break execution states policy)
  * optional - logging the changing state
 