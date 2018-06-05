# <a name =SelfCompletionStates> M - Self completion states</a>
## M - Self completion states description
* completion states core semantic
   * describing a task's self conditions in the context of the completion stage
   * a task must have one and only self completion state at any moment
* self completion states are
* new
    * initial state for all new tasks
    * have no id
    * all fields are zeros
  * disabled
    * state for tasks that are drafts
    * always unique (fields set is unique)
    * progress must be from zero till the 99,(9) percent
  * enabled
    * any task, prepared for execution
    * relatives can have any completion/execution states and progresses
    * progress must be from zero till the 99,(9) percent
  * active
    * any started task, active in the current moment
    * relatives can have any completion/execution states and progresses
    * progress must be from zero till the 99,(9) percent
  * frozen
    * any task, blocked in the current moment by user
    * internal tasks (except completed and disabled) can have any self completion/execution states (thus they can be as strict and non-strict) but must have pointed frozenBy status (and recursively for all their internal relatives with any internal execution state)
    * external, parent and children tasks that are strict (except completed and disabled) can have any self completion/execution states but must have pointed frozenBy status (and recursively for all their corresponding (parents for parents, children for children, external for external) relatives with strict internal execution state)
    * progress must be from zero till the 99,(9) percent
    * progress changing is blocked
  * frozenWithForciblyUnlockedRelatives
    * this state is for blocked tasks, describes that none of the relatives of the frozenWithForciblyUnlockedRelatives task gets frozenBy self completion state so restrictions for the strict internal execution modes doesn't apply
    * relatives can have any completion/execution states and progresses
    * progress can by from zero to 99,(9)%
    * progress changing is blocked
  * frozenWithForciblyUnlockedRelativesBy
    * state for any task, blocked in the current moment by user but with option for the task's unlockers to use the frozenBy relatives of the considered task, and restrictions for the strict internal execution modes doesn't apply for the unlockers
    * only non-stricts and some stricts (stricts that are registered as unlocker/unlockers) can change the state and progress of the frozenBy tasks
    * internal tasks (except completed and disabled) can have any self completion/execution states (thus they can be as strict and non-strict) but must have pointed frozenBy status (and recursively for all their internal relatives with any internal execution state)
    * external, parent and children tasks that are strict (except completed and disabled) can have any self completion/execution states but must have pointed frozenBy status (and recursively for all their corresponding (parents for parents, children for children, external for external) relatives with strict internal execution state)
    * any frozenBy task can unlock itself by registering as unlocker for blocked task
    * progress can by from zero to 99,(9)%
    * progress changing is blocked
  * completed
    * any successfully completed task
    * internal tasks must be completed (except the cases, when the task has non-strict internal execution state, then completed and frozen states are permitted)
    * progress must be equal to 100 percent
  * tentative
    * any task that is completed with non-strict internal execution state, but the internal subtask (after the completion of the master task) is switched to active or enabled self completion state from any of frozen states
    * progress can be any percent

## <a name="transitionsSelfCompletionStates"> M - Transitions of self completion states</a>
* to new state is possible from
  * this is the initial state for all tasks
    * (trigger_createNewTask)
      * triggering
        * user creates new task
    * (guard1.1.1()) check that fields are zeros
    * (action1.1.2()) logging the changing state
* to disabled state is possible from
  * disabled state
    * (trigger_updateCheckNoCycle)
      * triggering
        * user updating the changes in existing draft 
    * (guard1.1.1()) check that fields set is unique
    * (guard1.1.2()) verify task's with internal relatives, in case of the choozen option "disable all internal tasks recursively" safe completion state will be disabled (init the cloning, setting state and check)
    * (guard1.1.3()) verify task's that must be cloned by special users choice are disabled (init the cloning and check)
    * (guard1.1.4()) if moved from one of frozen states the task/or it's subtasks, refresh pointedBy state/states
    * (action1.1.5()) logging the changing state
  * any other state
    * (trigger_setSelfComplitionStateDisabled)
      * triggering
        * when user creating the draft from existing task or from draft the created new task (draft) is with disabled state
          * user can create new draft and add to subtasks already existing tasks or drafts
          * the clone of the existing/draft task is creating and the clone's progress is automatically setting to zero
          * user have the option to save the existing/draft internal subtasks (and recursively subtask's internal relatives) or the clones (disabled tasks, that are clones)
        * when a user use the option to forcibly switch the existing/draft task's internal subtask's (and recursively subtask's internal relatives) states to disabled (it means for the disabled tasks, that even after creation user can drop the links to other tasks of the user from the considered disabled task and thus make subtasks clones)
    * (guard2.2.1()) check that fields set is unique
    * (guard2.2.2()) verify task's with internal relatives, in case of the choozen option "disable all internal tasks recursively" safe completion will be disabled (init the cloning, setting state and check)
    * (guard2.2.3()) verify task's that must be cloned by users choice are disabled (init the cloning with setting state and check)
    * (guard2.2.4()) if moved from one of frozen states the task/or it's subtasks, refresh pointedBy state/states
    * (action2.2.5()) logging the changing state
* to enabled state is possible from
  * enabled state
    * (trigger_updateCheckNoCycleValidateFrozenByRenewal)
      * triggering
        * user updating the changes in existing enabled task
    * (guard3.1.1()) verify task's progress is lesser than 100%
    * (guard3.1.2()) verify task's with internal relatives, in case of the choozen option "enable all internal tasks" recursively subtask's internal relatives) safe completion state will be enabled (init the changing state and check)
    * (guard3.1.3()) if moved from one of frozen states the task/or it's subtasks, refresh pointedBy state/states
    * (action3.1.4()) logging the changing state
  * new or disabled or clone of any other
    * (trigger_setSelfComplitionStateEnabled)
      * triggering
        * when user creating new task from existing task or from draft
          * the clone of the existing/draft task is creating
          * user have the option to save the existing/draft internal subtasks (and recursively subtask's internal relatives) or the clones
        * when a user use the the option to forcibly switch the existing/draft task's internal subtask's  (and recursively subtask's internal relatives) states to enabled
    * (guard3.2.1()) verify task's progress is lesser than 100%
    * (guard3.2.2()) verify task's with internal relatives, in case of the choozen option "enable all internal tasks" recursively subtask's internal relatives) safe completion state will be enabled (init the changing state and check)
    * (guard3.2.3()) if moved from one of frozen states the task/or it's subtasks, refresh pointedBy state/states
    * (action3.2.4()) logging the changing state

//TODO update
* to active state is possible from
  * active state
    * (trigger_updateCheckNoCycleValidateFrozenByRenewal)
      * triggering
        * user updating the changes in existing active task
    * (guard4.1.1()) check that progress is lesser than 100%
    * (guard4.1.2()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks recursively" safe completion will be active (init setting the changing state and check)
    * (guard4.1.3()) if moved from one of frozen states the task/or it's subtasks, refresh pointedBy state/states
    * (action4.1.4()) logging the changing state
  * enabled, frozen, FrozenWithForciblyUnlockedRelativesBy, FrozenWithForciblyUnlockedRelatives, completed
    * (preCondition3.1.1()) verify, that the task's state is one of the list - enabled, frozen, FrozenWithForciblyUnlockedRelativesBy, FrozenWithForciblyUnlockedRelatives, completed, tentative
    * (trigger_setSelfComplitionStateActive)
      * triggering
        * when user switch task to active in the handmode
        * when user will have the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to active
    * (postCondition3.2.1()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks recursively" self completion state will be active
    * (postCondition3.2.2()) verify/update the future renewal pointed completion states for the user's tasks (//TODO more effective)
    * (postCondition3.2.3()) logging the changing state
    * (postCondition3.2.4()) ask the user [updateCheckNoCycle](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions) or not
* to frozen state is possible from
  * frozen state
    * (trigger_updateCheckNoCycleValidateFrozenByRenewal)
      * triggering
        * user updating the changes in existing frozen task
    * (postCondition4.1.1()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks" recursively subtask's internal relatives) self completion state will be frozen
    * (postCondition4.1.2()) [updateCheckNoCycleValidateFrozenByRenewal](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions)
  * enabled, active, FrozenWithForciblyUnlockedRelativesBy, FrozenWithForciblyUnlockedRelatives, completed
    * (preCondition4.2.1()) verify, that the task's state is one of the list - enabled, active, FrozenWithForciblyUnlockedRelativesBy, FrozenWithForciblyUnlockedRelatives, completed, tentative
    * (trigger_setSelfComplitionStateFrozen)
      * triggering
        * when user switch task to frozen in the handmode
        * user have the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to frozen
    * (postCondition4.2.1()) verify task's mentioned in state description relatives will get frozenBy status
    * (postCondition4.2.2()) verify task's with internal relatives, in case of the choozen option "freeze all internal tasks recursively safe completion state will be frozen
    * (postCondition4.2.3()) verify/update the future renewal pointed completion states for the user's tasks (//TODO more effective)
    * (postCondition4.2.4()) logging the changing state
    * (postCondition4.2.5()) ask the user [updateCheckNoCycle](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions) or not
* to frozenWithForciblyUnlockedRelativesBy is possible from
  * frozenWithForciblyUnlockedRelativesBy state
    * (trigger_updateCheckNoCycleValidateFrozenByRenewal)
      * triggering
        * user updating the changes in existing frozenWithForciblyUnlockedRelativesBy task
    * (postCondition5.1.1()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks" recursively subtask's internal relatives) self completion state will be frozenWithForciblyUnlockedRelativesBy
    * (postCondition5.1.2()) [updateCheckNoCycleValidateFrozenByRenewal](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions)
  * enabled, active, FrozenWithForciblyUnlockedRelatives, frozen, completed
    * (preCondition5.2()) verify, that the task's state is one of the list - enabled, active, FrozenWithForciblyUnlockedRelatives, frozen, completed, tentative
    * (trigger_setSelfComplitionStateFrozenWithForciblyUnlockedRelativesBy)
      * triggering
        * when user switch task to FrozenWithForciblyUnlockedRelativesBy in the handmode
        * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to StateFrozenWithForciblyUnlockedRelativesBy
    * (postCondition5.2.1()) verify task's mentioned in state description relatives will get frozenBy status
    * (postCondition5.2.2()) validate the future adding information about the unlocker to the frozenWithForciblyUnlockedRelativesBy's task, so during attempt to change state/any frozenBy condition the application authentificates the caller task and authorize it (give the right to change the frozenBy task or prohibiting the changing ig id of the caller is not the same, as the unlocker's id)
    * (postCondition5.2.3()) verify task's with internal relatives, in case of the choozen option "set FreezeWithForciblyUnlockedRelativesBy state for all internal tasks recursively" safe completion state will be FrozenWithForciblyUnlockedRelativesBy
    * (postCondition5.2.4()) verify/update the future renewal pointed completion states for the user's tasks (//TODO more effective)
    * (postCondition5.2.5()) logging the changing state
    * (postCondition5.2.6()) ask the user [updateCheckNoCycle](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions) or not
* to frozenWithforciblyUnlockedRelatives state is possible from
  * frozenWithForciblyUnlockedRelatives state
    * (trigger_updateCheckNoCycleValidateFrozenRenewal)
      * triggering
        * user updating the changes in existing frozenWithForciblyUnlockedRelatives task
    * (postCondition6.1.1()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks" recursively subtask's internal relatives) self completion state will be frozenWithForciblyUnlockedRelatives
    * (postCondition6.1.2()) [updateCheckNoCycleValidateFrozenByRenewal](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions)
  * enabled, active, FrozenWithForciblyUnlockedRelativesBy, frozen, completed
    * (preCondition6.1()) verify, that the task's state is one of the list - enabled, active, FrozenWithForciblyUnlockedRelativesBy, frozen, completed, tentative
    * (trigger_setSelfComplitionStateFrozenWithForciblyUnlockedRelatives)
      * triggering
        * when user switch task to FrozenWithForciblyUnlockedRelatives in the handmode
        * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to StateFrozenWithForciblyUnlockedRelatives
        * deleting information, if exists, about the existing frozenBy task, caused by the frozen task, so the freezing of the task doesn't affect all the relative tasks
    * (postCondition6.2.1()) verify that there won't be any frozenBy point states caused by some previous state
    * (postCondition6.2.2()) verify task's with internal relatives, in case of the choozen option "set FreezeWithForciblyUnlockedRelatives state for all internal tasks recursively" safe completion state will be FrozenWithForciblyUnlockedRelatives
    * (postCondition6.2.3()) verify/update the future renewal pointed completion states for the user's tasks (//TODO more effective) 
    * (postCondition6.2.4()) logging the changing state
    * (postCondition6.2.5()) ask the user [updateCheckNoCycle](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions) or not
* to completed state is possible from
  * completed state
    * (trigger_updateCheckNoCycleValidateFrozenRenewal)
      * triggering
        * user updating the changes in existing completed task
    * (postCondition7.1.1()) verify task's with internal relatives, in case of the choozen option "activate all internal tasks" recursively subtask's internal relatives) self completion state will be completed
    * (postCondition7.1.2()) [updateCheckNoCycleValidateFrozenByRenewal](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions)
  * enabled, active, frozen, FrozenWithForciblyUnlockedRelatives, FrozenWithForciblyUnlockedRelativesBy states
    * (preCondition7.2.1()) verify, that the task's state is one of the list - enabled, active, frozen, FrozenWithForciblyUnlockedRelatives, FrozenWithForciblyUnlockedRelativesBy, tentative
    * (trigger_setSelfComplitionStateComplited)
      * triggering
        * when user switch task to completed in the handmode
        * when user use the option to forcibly switch task's internal subtask's (and recursively subtask's internal relatives) states to completed
    * (postCondition7.2.1()) verify task's with internal relatives, in case of the choozen option "complete all internal tasks recursively" safe completion state will be completed
    * (postCondition7.2.2()) verify/update the future renewal pointed completion states for the user's tasks (//TODO more effective)
    * (postCondition7.2.3()) logging the changing state
    * (postCondition7.2.4()) ask the user [updateCheckNoCycle](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions) or not
* to tentative state is possible from
  * tentative state
    * (trigger_updateCheckNoCycleValidateFrozenRenewal)
      * triggering
        * user updating the changes in existing tentative task
    * (postCondition8.1.1()) [updateCheckNoCycleValidateFrozenByRenewal](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Abstract-options#AbstractOptions)
  * completed state
    * (preCondition8.2.1()) verify, that the task's state is completed
    * (trigger_setSelfComplitionStateTentative)
      * triggering
        * when automatically changing the state of the internal task, that belongs to a previously completed task (for example, in the case of using one of non-strict internal execution states)
    * (postCondition8.2.1()) logging the changing state

# M - Pointed completion states
## <a name="pointedCompletionStates">M - Pointed completion states description</a>
* pointed completion core semantics 
    * describing the pointed conditions in the context of the completion
    * (optional) a task can have multiple pointed completion states at any moment
    * pointed completion states priority
      * pointed completion states have higher priority, than self completion states
      * pointed completion states priority in the descending order (right now only one exists)
         * frozenBy
* pointed completion states are
  * frozenBy
    * the frozenBy state can be applied for not disabled and not completed
      * internal relatives of frozen task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
      * external relatives for frozenBy task (with strict internal execution state) and their (external relatives) external, parent, children tasks (and recursively for all their corresponding (parents for parents, children for children, external for external) relatives with strict internal execution state)
    * blocked progress can by from zero to 99,(9)%
    * any changing for the considered task is impossible for stricts (except the cases when the self completion state of the blocked (other) task is frozenWithUnlockedRelatives or frozenWithUnclockedBy (unlockers can unlock changing the frozenBy task)

## <a name="pointedCompletionStatesTransitions">M - Transitions of the pointed completion states</a>
* to frozenBy is possible from any pointed transition state
  * (trigger_setPointedComplitionStateFrozenBy)
    * triggering
      * automatically for the mentioned in descriptions relatives of some task that is in frozen or frozenWithUnlockedRelativesBy state
  * (postCondition9.1()) check than task is not finished or disabled
  * (postCondition9.2()) verify/update the renewal pointed completion states for the user's tasks
    * (postCondition9.2.1()) check that frozenBy will be for internal relatives of frozen task (any execution type, all internal subtasks and recursively for all internal subtask's internal relatives)
    * (postCondition9.2.1()) check that frozenBy will be for external relatives of frozen (strict internal execution state, all external, parent, children tasks and recursively all their relatives with strict internal execution state)
  * (postCondition9.3()) logging the changing state
