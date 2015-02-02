Current API endpoints are prefixed with /api + '/model'

##Users 
Endpoint: **/api/user**

##### GET:
* return all / any depending on query parameters passed into request object
* no params will return all users
* schema matches will return all partial matches
```
/api/user?first="William" => returns all Users with first name of William
```
##### POST:
* if _id value is passed data will update _id item otherwise new item is created
* takes JSON formatted key:value pairs (from body params) as per the User schema
* on success returns new User object
* on failure returns http status 403 (is this correct?)


***


Endpoint: **/api/user/getUserItems**

##### GET:
* returns all Items that belong to user
* user is found by filtering on query parameters passed into request object
* all items belonging to that user are returned or 404 (no items)
```
/api/user/getUserItems?CellNumber=(408)-555-1000
/api/user/getUserItems?_id=50982340321948023423
```

***

## Items

Endpoint: **/api/item**

##### GET:
* returns all / any depending on query parameters passed in based on Item schema
* no params returns all Items
* schema matches with return partial results
```
/api/item?ZipCode=95050
```

##### POST:
* if _id value is passed data will update _id item otherwise new item is created
* take JSON formatted key:value pair matching Item schema
* on success, returns new Item
* on failure returns http status 403

