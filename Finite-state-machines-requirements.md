## FSM Self Completion States (old version, current updated logic is in the [completion states page](https://github.com/MeteoraProjects/MeteoraDesigner/wiki/Completion-states#SelfCompletionStates)).
[[https://github.com/MeteoraProjects/MeteoraDesigner/blob/master/src/main/resources/external/fsm/self_completion_states/FSM_self_compl_state.png|alt=StateMachine SelfCompletionState]]

## Updating Pointed Completion State: FrozenBy
### Updating master tasks after actor task has been set to Freezed/FreezedWithForciblyUnlockedRelativesBy (snippet)
[[https://github.com/MeteoraProjects/MeteoraDesigner/blob/master/src/main/resources/external/fsm/pointed_completion_states/to_frozen_by/UpdateMasterTasksFrozenByStatesForRelativesOfSetToFreezedOrFreezedWIthForciblyUnlockedRelativesByTask.png|alt=StateMachine PointedCompletionStates]]
### Updating children tasks after actor task has been set to Freezed/FreezedWithForciblyUnlockedRelativesBy (snippet)
[[https://github.com/MeteoraProjects/MeteoraDesigner/blob/master/src/main/resources/external/fsm/pointed_completion_states/to_frozen_by/UpdateChildrenTasksFrozenByStatesForRelativesOfSetToFreezedOrFreezedWIthForciblyUnlockedRelativesByTask.png|alt=StateMachine PointedCompletionStates]]
### Updating master tasks after actor task has been set to any completion state from  Freezed/FreezedWithForciblyUnlockedRelativesBy (snippet)
[[https://github.com/MeteoraProjects/MeteoraDesigner/blob/master/src/main/resources/external/fsm/pointed_completion_states/from_frozen_by/UpdateMaterTasksFrozenByStatesForRelativesOfSetToAnyFromFreezedOrFreezedWithForciblyUnlockedRelativesByTask.png|alt=StateMachine PointedCompletionStates]]
### Updating children tasks after actor task has been set to any completion state from  Freezed/FreezedWithForciblyUnlockedRelativesBy (snippet)
[[https://github.com/MeteoraProjects/MeteoraDesigner/blob/master/src/main/resources/external/fsm/pointed_completion_states/from_frozen_by/UpdateChildrenTasksFrozenByStatesForRelativesOfSetToAnyFromFreezedOrFreezedWithForciblyUnlockedRelativesByTask.png|alt=StateMachine PointedCompletionStates]]