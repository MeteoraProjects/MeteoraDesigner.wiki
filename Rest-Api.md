## Request table
|URL path|Request method|Description|Permitted for users|Permitted for admins|
|--|--|--|--|--|
|**User**|
|users/|GET|get all users||yes|
|users/|DELETE|delete all users||yes|
|users/|POST|create user|yes|yes|
|users/{id}|GET|get user by id|yes|yes|
|users/byParameters|GET|get user by parameters|yes|yes|
|users/{id}|PUT|update user by id|yes|yes|
|users/{id}|DELETE|delete user by id|yes|yes|
|users/{id}/portfolios|GET|get all user portfolios|yes|yes|
|users/{id}/contexts|GET|get all user contexts|yes|yes|
|users/{id}/tasks|GET|get all user tasks|yes|yes|
|users/{id}/tasks|GET|get all user tasks|yes|yes|
