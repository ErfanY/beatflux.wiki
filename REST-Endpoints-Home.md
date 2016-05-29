Welcome to the beatflux wiki!
# REST Endpoints Specification
## StudentRS
### `\student\list`
*Description*:  
Lists all students in database.  
*Input*:  
No input parameters required.  
*Output*:  
* _Sucess_  
Response with HTTP status `200` with JSON array of students as body. Example:  
```
[  
   {  
      "id":1,
      "registertimestamp":1464015954000,
      "lastName":"farhat",
      "PN":"8107304647",
      "firstName":"nasrin"
   }
]
```
* _Fail_  
Response with HTTP status `500` as an internal server error.  

### `\student\query`
*Description*:  
Query students by personalnumber.  
*Input*:  
personalnumber.  
*Output*:  
* _Sucess_  
Response with HTTP status `200` with JSON of a student as body. Example:  
```
[  
   {  
      "id":1,
      "registertimestamp":1464015954000,
      "lastName":"farhat",
      "PN":"8107304647",
      "firstName":"nasrin"
   }
]
```
* _Fail_  
Response with HTTP status `500` as an internal server error.  

### `\student\add`
*Description*:  
Add student to DB.  
*Input*:  
Student object.  
*Output*:  
* _Sucess_  
Response with HTTP status `200`.  

* _Fail_  
Response with HTTP status `500` as an internal server error. 

### `\student\delete`
*Description*:  
Delete a student from DB.  
*Input*:  
An student ID.  
*Output*:  
* _Sucess_  
Response with HTTP status `200`.  

* _Fail_  
Response with HTTP status `500` as an internal server error. 

### `\student\update`
*Description*:  
Update an existing student in DB.  
*Input*:  
Student object with specific id.  
*Output*:  
* _Sucess_  
Response with HTTP status `200`.  

* _Fail_  
Response with HTTP status `500` as an internal server error.  