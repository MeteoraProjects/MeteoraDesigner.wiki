# Self completion states
## Self completion states description
* completion states core semantic
   * describing a task's self conditions in the context of the completion stage
   * a task must have one and only self completion state at any moment
* self completion states are
  * disabled
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be equal to zero
  * enabled
    * initial state for all new tasks
    * any task, prepared for execution
    * relatives can have any completion/execution states and progresses
    * progress must be equal to zero
  * active
    * any started task, active in the current moment
    * relatives can have any completion/execution states and progresses
    * progress must be from zero till the 99,(9) percent
  * freezed
    * any task, blocked in the current moment by user
    * internal tasks can have any self completion/executionstates but must have pointed freezedBy status
    * external, parent and children tasks that are strict can have any self completion/execution states but must have pointed freezedBy status
    * progress must be from zero till the 99,(9) percent
    * progress changing is blocked
  * freezedWithForciblyUnlockedRelatives
    * this state is for blocked tasks, describes that none of the relatives of the freezedWithForciblyUnlockedRelatives task gets freezedBy self completion state so restrictions for the non-strict internal execution modes doesn't apply
    * relatives can have any completion/execution states and progresses
    * progress can by from zero to 99,(9)%
    * progress changing is blocked
  * freezedWithForciblyUnlockedRelativesBy
    * state for any task, blocked in the current moment by user but with option for the task's unlockers to use the relatives of the considered task, and restrictions for the non-strict internal execution modes doesn't apply for the unlockers
    * only registered as unlocker/unlockers can change the state and progress of the freezedBy tasks
    * internal tasks can have any self completion/execution states but must have pointed freezedBy status
    * external, parent and children tasks that are strict can have any self completion/execution states but must have pointed freezedBy status
    * progress can by from zero to 99,(9)%
    * progress changing is blocked
  * completed
    * any successfully completed task
    * internal tasks must be completed (except the cases, when the task has non-strict internal execution state, then completed and freezed states are permitted)
    * progress must be equal to 100 percent
  * tentative
    * any task that is completed with non-strict internal execution state, but the internal subtask (after the completion of the master task) is switched to active or enabled self completion state 
    * progress can be any percent

## <a name="transitionsSelfCompletionStates">Transitions of self completion states</a>
* to disabled state is possible from any other state
  * (trigger_setSelfComplitionStateDisabled)
    * triggering
      * when user creating the draft from existing task or from draft
        * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
        * user have the option to save the existing/draft internal subtasks (and recursively subtask's internal relatives) or the clones
      * when a user use the option to forcibly switch the existing/draft task's internal subtask's (and recursively subtask's internal relatives) states to disabled
  * (postCondition1.1()) M - check that all fields set is unique
  * (postCondition1.2()) M - verify task's with internal relatives, in case of the choozen option "disable all internal tasks" recursively subtask's internal relatives) safe completion will be disabled
  * (postCondition1.3()) M - verify that the user's tasks will have no cycles (//TODO more effective) 
  * (postCondition1.4()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition1.5()) M - logging the changing state
* to enabled state is possible from any other state
  * (trigger_setSelfComplitionStateEnabled)
    * triggering
      * when user switch task to enabled in the handmode
      * when user creating new task from existing task or from draft
        * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
        * user have the option to save the existing/draft internal subtasks (and recursively subtask's internal relatives) or the clones
      * when a user use the the option to forcibly switch the existing/draft task's internal subtask's  (and recursively subtask's internal relatives) states to enabled
  * (postCondition2.1()) M - verify task's with internal relatives, in case of the choozen option "enable all internal tasks" recursively subtask's internal relatives) safe completion state will be enabled
  * (postCondition2.2()) M - verify that the user's tasks will have no cycles (//TODO more effective) 
  * (postCondition2.3()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition2.4()) M - logging the changing state
* to active state is possible from enabled, freezed, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (preCondition3.1()) M - verify, that the task's state is one of the list - enabled, freezed, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed, tentative
  * (trigger_setSelfComplitionStateActive)
    * triggering
      * when user switch task to active in the handmode
      * when user will have the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to active
  * (postCondition3.1()) M - verify task's with internal relatives, in case of the choozen option "activate all internal tasks" recursively subtask's internal relatives) self completion state will be active
  * (postCondition3.2()) M - verify that the user's tasks have will no cycles (//TODO more effective) 
  * (postCondition3.3()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition3.4()) M - logging the changing state
* to freezed state is possible from enabled, active, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed
  * (preCondition4.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlockedBy, FreezedWithForciblyUnlocked, completed, tentative
  * (trigger_setSelfComplitionStateFreezed)
    * triggering
      * when user switch task to freezed in the handmode
      * user have the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to freezed
  * (postCondition4.1()) M - verify task's relatives will get freezedBy status
  * (postCondition4.2()) M - verify task's with internal relatives, in case of the choozen option "freeze all internal tasks" recursively subtask's internal relatives) safe completion state will be freezed
  * (postCondition4.3()) M - verify that the user's tasks will have no cycles (//TODO more effective) 
  * (postCondition4.4()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition4.5()) M - logging the changing state
* to freezedWithForciblyUnlockedBy is possible from enabled, active, FreezedWithForciblyUnlocked, freezed, completed
  * (preCondition5.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlocked, freezed, completed, tentative
  * (trigger_setSelfComplitionStateFreezedWithForciblyUnlockedBy)
    * triggering
      * when user switch task to FreezedWithForciblyUnlockedBy in the handmode
      * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to StateFreezedWithForciblyUnlockedBy
  * (postCondition5.1()) M - verify task's relatives will get freezedBy status
  * (postCondition5.2()) validate the future adding information about the unlocker to the freezedWithForciblyUnlockedBy's task, so during attempt to change state/any freezedBy condition the application authentificates the caller task and authorize it (give the right to change the freezedBy task or prohibiting the changing ig id of the caller is not the same, as the unlocker's id)
  * (postCondition5.3()) M - verify task's with internal relatives, in case of the choozen option "set FreezeWithForciblyUnlockedBy state for all internal tasks" recursively subtask's internal relatives) safe completion state will be FreezedWithForciblyUnlockedBy
  * (postCondition5.4()) M - verify that the user's tasks have will no cycles (//TODO more effective) 
  * (postCondition5.5()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition5.6()) M - logging the changing state
* to freezedWithforciblyUnlocked state is possible from enabled, active, FreezedWithForciblyUnlockedBy, freezed, completed
  * (preCondition6.1()) M - verify, that the task's state is one of the list - enabled, active, FreezedWithForciblyUnlockedBy, freezed, completed, tentative
  * (trigger_setSelfComplitionStateFreezedWithForciblyUnlocked)
    * triggering
      * when user switch task to FreezedWithForciblyUnlocked in the handmode
      * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to StateFreezedWithForciblyUnlocked
      * deleting information, if exists, about the existing freezedBy task, caused by the freezed task, so the freezing of the task doesn't affect all the relative tasks
  * (postCondition6.1()) M - verify task's relatives will get freezedBy status
  * (postCondition6.2()) M - verify task's with internal relatives, in case of the choozen option "set FreezeWithForciblyUnlocked state for all internal tasks" recursively subtask's internal relatives) safe completion state will be FreezedWithForciblyUnlocked
  * (postCondition6.3()) M - verify that the user's tasks will have no cycles (//TODO more effective) 
  * (postCondition6.4()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition6.5()) M - logging the changing state
* to completed state is possible from enabled, active, freezed, FreezedWithForciblyUnlocked, FreezedWithForciblyUnlockedBy states
  * (preCondition7.1()) M - verify, that the task's state is one of the list - enabled, active, freezed, FreezedWithForciblyUnlocked, FreezedWithForciblyUnlockedBy, tentative
  * (trigger_setSelfComplitionStateComplited)
    * triggering
      * when user switch task to completed in the handmode
      * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to completed
  * (postCondition7.1()) M - verify task's with internal relatives, in case of the choozen option "complete all internal tasks" recursively subtask's internal relatives) safe completion state will be completed
  * (postCondition7.2()) M - verify that the user's tasks will have no cycles (//TODO more effective) 
  * (postCondition7.3()) M - verify the future renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition7.4()) M - logging the changing state
* to tentative state is possible from completed state
  * (preCondition8.1()) M - verify, that the task's state is completed
  * (trigger_setSelfComplitionStateTentative)
    * triggering
      * when automatically changing the state of the internal task, that belongs to a previously completed task (for example, in the case of using one of non-strict internal execution states)
  * (postCondition8.1()) M - verify that the user's tasks have no cycles (//TODO more effective) 
  * (postCondition8.2()) M - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition8.3()) M - logging the changing state

# Pointed completion states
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
      * external relatives for freezedBy task (with strict internal execution state) and their (external relatives) external, parent, children tasks and recursively for all their relatives with strict internal execution state
    * blocked progress can by from zero to 99,(9)%
    * any changing for the considered task is impossible (except the cases when the self completion state of the blocked task is freezedWithUnlocked or freezedWithUnclockedBy)

## Transitions of the pointed completion states
  * (trigger_setPointedComplitionStateFreezedBy)
    * check than task is not finished
    * check that freezed by will be internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
    * check that freezed by will be external relatives for freezedBy task (strict internal execution state, all external, parent, children tasks and recursively all their relatives with strict internal execution state)
    * automatically changing the state of the relative tasks if one of the tasks is in "freezed" state
  * (postCondition9.1()) M check than task is not finished
  * (postCondition9.2()) check that freezed by will be internal relatives of freezed task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
  * (postCondition9.3()) check that freezed by will be external relatives for freezedBy task (strict internal execution state, all external, parent, children tasks and recursively all their relatives with strict internal execution state)
  * (postCondition9.4()) O? - verify that the user's tasks have no cycles (//TODO more effective) 
  * (postCondition9.5()) O? - verify the renewal pointed completion states for the user's tasks (//TODO more effective)
  * (postCondition9.6()) M - logging the changing state

 