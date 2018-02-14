## Request tables
|URL path|Request method|Description|Permitted for users|Permitted for admins|
|--|--|--|--|--|
|**User**|
|users/|POST|create user|yes||
|users/|GET|get all users||yes|
|users/{id}|GET|get user by user id|yes||
|users/byParameters|GET|get user by parameters|yes||
|users/{id}|PUT|update user by user id|yes||
|users/{id}|DELETE|delete user by user id|yes||
|users/{id}/portfolios|GET|get all user portfolios by user id|yes||
|users/{id}/tasks|GET|get all user tasks by user id|yes||
|users/{id}/contexts|GET|get all user contexts by user id|yes||
|**Portfolio**|
|portfolios/|POST|create portfolio|yes||
|portfolios/{id}|GET|get user portfolio by portfolio id|yes||
|portfolios/byParameters|GET|get user portfolios by parameters|yes||
|portfolios/{id}|PUT|update user portfolio by portfolio id|yes||
|portfolios/|DELETE|delete all user porfolios|yes||
|portfolios/{id}|DELETE|delete user portfolio by portfolio id|yes||
|portfolios/{id}/user|GET|get user of portfolio by portfolio id||yes|
|portfolios/{id}/tasks|GET|get tasks of user portfolio by portfolio id|yes||
