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
  * freezedWithForciblyUnlockedRelatives
    * this state is for blocked tasks, describes that none of the relatives of the freezedWithForciblyUnlockedRelatives task gets freezedBy self completion state (but this statement doesn't affect the common internal execution states rules)
    * internal tasks can have any states and progresses
    * progress can by from zero to 99,(9)%
    * progress changing is blocked
  * freezedWithForciblyUnlockedRelativesBy
    * this state is for blocked tasks, describes that none of the relatives of the freezedWithForciblyUnlockedRelatives task gets freezedBy self completion state (but this statement doesn't affect the common internal execution states rules)
    * only those unlocking task/tasks can change the state and progress of the freezedBy task who is/are the unlocking task/tasks that registered as unlocker/unlockers for every freezedWithForciblyUnlockedBy's task, constituents the target freezedBy task
    * internal tasks can have any states and progresses
    * progress can by from zero to 99,(9)%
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
    * when user creating the draft from existing task or from draft
      * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
      * user have the option to save the existing/draft internal subtasks (and recursievly subtask's internal relatives) or the clones
      * user have the option to forsibly switch the existing/draft task's internal subtask's (and recursievly subtask's internal relatives) states to disabled
  * (preCondition2.1()) M - check that all fields set is unique
  * (preCondition2.2()) M  - in case of the choozen option, verify task's with internal relatives and recursievly subtask's internal relatives) safe completion state is disabled
  * (preCondition2.3()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.4()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.5()) M - logging the changing state
* to enabled state is possible from any other state
  * (trigger_setSelfComplitionStateEnabled)
    * when user creating new task from existing task or from draft
      * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
      * user have the option to save the existing/draft internal subtasks (and recursievly subtask's internal relatives) or the clones
      * user have the option to forsibly switch the existing/draft task's internal subtask's  (and recursievly subtask's internal relatives) states to enabled
  * (preCondition2.1()) M - in case of the choozen option (previouse sentence), verify task's with internal relatives and recursievly subtask's internal relatives self completion state is enabled 
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to active state is possible from enabled, freezed, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (preCondition2.1()) M - verify, that the task's state is one of the list - enabled, freezed, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (trigger_setSelfComplitionStateActive)
    * user have the option to forsibly switch task's internal subtask's (and recursievly subtask's internal relatives) states to active
  * (preCondition2.1()) M - verify task's internal relatives and recursievly subtask's internal relatives self completion state is active 
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to freezed state is possible from enabled, active, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (preCondition2.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (trigger_setSelfComplitionStateFreezed)
    * user have the option to forsibly switch task's internal subtask's (and recursievly subtask's internal relatives) states to freezed
  * (preCondition2.1()) M - verify task's internal relatives and recursievly subtask's internal relatives self completion state is freezed
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to freezedWithForciblyUnlockedBy is possible from enabled, active, FreezedWithForciblyUnlocked, freezed, completed
  * (preCondition2.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlocked, freezed, completed
  * (trigger_setSelfComplitionStateFreezedWithForciblyUnlockedBy)
    * adding information about the unlocker to the freezedWithForciblyUnlockedBy's task, so during attemp to change state/any freezedBy condition the application authentificates the caller task and autorize it (give the right to change the freezedBy task or prohibiting the changing ig id of the caller is not the same, as the unlocker's id)
    * user have the option to forsibly switch task's internal subtask's (and recursievly subtask's internal relatives) states to StateFreezedWithForciblyUnlockedBy
  * (preCondition2.1()) M - verify task's internal relatives and recursievly subtask's internal relatives self completion state is FreezedWithForciblyUnlockedBy
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to freezedWithforciblyUnlocked state is possible from enabled, active, FreezedWithForciblyUnlockedBy, freezed, completed
  * (preCondition2.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlockedBy, freezed, completed
  * (trigger_setSelfComplitionStateFreezedWithForciblyUnlocked)
    * deleting information, if exists, about the existing freezedBy task, caused by the freezed task, so the freezing of the task doesn't affect all the relative tasks
    * user have the option to forsibly switch task's internal subtask's (and recursievly subtask's internal relatives) states to StateFreezedWithForciblyUnlocked
  * (preCondition2.1()) M - verify task's internal relatives and recursievly subtask's internal relatives self completion state is FreezedWithForciblyUnlocked
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to completed state is possible from enabled, active, freezed, FreezedWithForciblyUnlocked, FreezedWithForciblyUnlockedBy states
  * (preCondition2.1()) M - verify, that the task's state is one of the list - enabled, active, freezed, FreezedWithForciblyUnlocked, FreezedWithForciblyUnlockedBy
  * (trigger_setSelfComplitionStateComplited)
    * user have the option to forsibly switch task's internal subtask's (and recursievly subtask's internal relatives) states to completed
  * (preCondition2.1()) M - verify task's internal relatives and recursievly subtask's internal relatives self completion state is completed
  * (preCondition2.2()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.3()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.4()) M - logging the changing state
* to tentative state is possible from completed state
  * (preCondition2.1()) M - verify, that the task's state is completed
  * (trigger_setSelfComplitionStateTentative)
    * automatically changing the state of the internal task, that belongs to apreviously compteled task (for example, in the case of using one of non-strict internal execution states)
  * (preCondition2.1()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (preCondition2.2()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (preCondition2.3()) M - logging the changing state

## <a name="pointedCompletionStates">Pointed completion states description</a>
* pointed completion core semantics 
    * describing the pointed conditions in the context of the completion
    * (optional) a task can have multiple pointed completion states at any moment
    * pointed completion states priority
      * pointed completion states have higher priority, than self completion states
      * pointed completion states priority in the descending order (right now only one exists)
         * freezedBy
* pointed completion states are
  * freezedBy
    * the freezedBy state can be applied for not finished
      * internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
      * external relatives for freezedBy task (with strict internal execution state) and their (external relatives) external, parent, children tasks and recursievly for all their relatives with srtict internal execution state
    * progress can by from zero to 99,(9)%
    * changing the state or progress changing is impossible (except the case if freezedWithForciblyUnlockedBy's state of the blocked task)

## Switching between the pointed task's states (basic rules)
* to freezedBy state can be added to any task
  * the freezedBy state can be applied for not finished
    * internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
    * external relatives for freezedBy task (strict internal execution state, all external, parent, children tasks and recursievly all their relatives with srtict internal execution state)
  * when task is freezedBy the progress is blocked
  * optional - logging the changing state
 