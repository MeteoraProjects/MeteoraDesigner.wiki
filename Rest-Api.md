## Request tables
|URL path|Request method|Description|Permitted for users|Permitted for admins|
|--|--|--|--|--|
|**User**|
|users/|GET|get all users||yes|
|users/|DELETE|delete all users|||
|users/|POST|create user|yes||
|users/{id}|GET|get user by id|yes||
|users/byParameters|GET|get user by parameters|yes||
|users/{id}|PUT|update user by id|yes||
|users/{id}|DELETE|delete user by id|yes||
|users/{id}/portfolios|GET|get all user portfolios|yes||
|users/{id}/tasks|GET|get all user tasks|yes||
|users/{id}/contexts|GET|get all user contexts|yes||
|**Portfolio**|
|portfolios/|GET|get all porfolios||yes|
|portfolios/|DELETE|delete all porfolios|||
|portfolios/|POST|create portfolio|yes||
|portfolios/{id}|GET|get portfolio by id|yes||
|portfolios/byParameters|GET|get portfolio by parameters|yes||
|portfolios/{id}|PUT|update portfolio by id|yes||
|portfolios/{id}|DELETE|delete portfolio by id|yes||
|portfolios/{id}/user|GET|get user of portfolio||yes|
|portfolios/{id}/tasks|GET|get task of portfolio|yes||
