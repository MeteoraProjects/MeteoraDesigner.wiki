## Options of task update
### Abstract task update algorithm
* 1 - check if id is legal
* 2 - check if it exists in db
* 3 - validate the conditions
  * 3.1 - validate the updating fields on the corresponding application tier
* 4 - update the task with considering all the fields, including states and other relations
### Abstract task updateNoCycle algorithm
The same abstract, but with the step 
* 3.2 - validate if not cycle exists