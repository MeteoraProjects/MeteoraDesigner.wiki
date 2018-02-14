## Request table
|URL path|Request method|Description|Permitted for users|Permitted for admins|
|--|--|--|--|--|
|**User**|
|users/|GET|get all users||yes|
|users/|DELETE|delete all users||yes|
|users/|POST|create user|
|users/{id}|GET|get user by id|
|users/byParameters|GET|get user by parameters|
|users/{id}|PUT|update user by id|
|users/{id}|DELETE|delete user by id|
|users/{id}/portfolios|GET|get all user portfolios|
|users/{id}/contexts|GET|get all user contexts|
|users/{id}/tasks|GET|get all user tasks|
|users/{id}/tasks|GET|get all user tasks|
