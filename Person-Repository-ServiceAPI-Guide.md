Welcome to the Person-Repository-Service wiki!



/user       POST    -   create_user()
Request :
```json
{
	"user_id":	"5",
	"first_name":"vin",
	"last_name":"san",
	"age":"25"
}
```
Response:
1. 
```json
{
    "status": "User Added"
}
```
2.
```json
{
    "status": "UserId Already Exists!!"
}
```
/users  -   GET     -   get_all_users()
Response :
1. 
```json
{
    "Data": [
        {
            "age": 25,
            "user_id": 1,
            "user_name": "vin san"
        },
        {
            "age": 25,
            "user_id": 2,
            "user_name": "vin san"
        }
    ]
}
```
2. 
```json
{
    "message": "No user found !!"
}
```
/searchbyid/<user_id>   -   GET     -   get_user_by_id

/search     -   POST    -   get_user_by_name

/update     -   POST    -   update_user_details

