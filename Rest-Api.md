## Request tables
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
|users/{id}/tasks|GET|get all user tasks|yes|yes|
|users/{id}/contexts|GET|get all user contexts|yes|yes|
|users/{id}/roles|GET|get all user roles|yes|yes|
|**Portfolio**|
|portfolios/|GET|get all porfolios||yes|
|portfolios/|DELETE|delete all porfolios||yes|
|portfolios/|POST|create portfolio|yes|yes|
|portfolios/{id}|GET|get portfolio by id|yes|yes|
|portfolios/byParameters|GET|get portfolio by parameters|yes|yes|
|portfolios/{id}|PUT|update portfolio by id|yes|yes|
|?portfolios/|DELETE|delete all user portfolios|yes|yes|
|portfolios/{id}|DELETE|delete portfolio by id|yes|yes|
|portfolios/{id}/user|GET|get user of portfolio||yes|
|portfolios/{id}/tasks|GET|get task of portfolio|yes|yes|
|portfolios/{id}/description|GET|get description of portfolio|yes|yes|
