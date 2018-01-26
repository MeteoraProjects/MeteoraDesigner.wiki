## Options of task update
### Abstract task update algorithm

* Check if id is legal
* Check if it exists in db
* Validate the conditions
  * Validate the updating fields on the corresponding application tier
* Update the task with considering all the fields, including states and other relations

### Abstract task updateNoCycle algorithm
The same abstract, but with the step in validation stage
  * - validate if not cycle exists
