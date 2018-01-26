## Abstract options of task update
### Abstract task update algorithm

* Check if id is legal
* Check if it exists in db
* Validate the conditions
  * Validate the updating fields on the corresponding application tier
* Update the task with considering all the fields, including states and other relations

### Abstract task updateCheckNoCycle algorithm
The same abstract, but with the step in validation stage
  * check there are no cycle exist

### Abstract task updateCheckNoCycleVerifyFreezedByRenewal algorithm
The same abstract, but with additional steps in validation stage
  * check there are no cycle exist
  * validate the freezedBy pointed completion state renewal
