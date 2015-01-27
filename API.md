Current API endpoints are prefixed with /api + '/model'

##Users 
Endpoint: **/api/users**

##### GET:
* return one / many depending on query parameters passed into request object
* no params will return all users
* schema matches will return all partial matches
```
/api/users?first="William" => returns all Users with first name of William
```

