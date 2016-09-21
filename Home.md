# How to Build:
- Download Eclipse (Developed with Luna)
- Download all the REST plugins for web development.
- Clone the project.
- Export the project into WAR file.

# How to Deploy to Server:


# How to Test:
- Use Postman as client to Test.

# User Role:
- ADMIN: Read/Write Permissions to all user data and User Management.
- POS: Read/Write Permissions to only own data.
- USER: Read Permission to only own data.

# List of Web Services:
## User Management:
### Get User Info:
- **Url:** [GET] http://192.169.196.162:8080/pos/users
- **Permission:** ADMIN
- **Description:** Returns info of all users in json format. 

***

- **Url:** [GET] http://192.169.196.162:8080/pos/users/<user_name>
- **Permission:** ADMIN
- **Description:** Returns info of <user_name> in json format. 

### Create New User:
- **Url:** [PUT] http://192.169.196.162:8080/pos/users
- **Permission:** ADMIN
- **Description:** Creates a New User. New User data has to be passed in the following json format.
{
	"userId": "user_1",
	"userName": "Customer_1",
	"userPassword": "",
	"userRole": "POS"
} 

### Delete User:
- **Url:** [DELETE] http://192.169.196.162:8080/pos/users/<user_name>
- **Permission:** ADMIN
- **Description:** Delete User and all its corresponding user ids.

***

- **Url:** [DELETE] http://192.169.196.162:8080/pos/users/id/<user_id>
- **Permission:** ADMIN
- **Description:** Delete the particular user id. [All user ids will be unique so no need of user name.]

http://192.169.196.162:8080/pos/users/<user_name>
http://192.169.196.162:8080/pos/users/id/<user_id>

http://192.169.196.162:8080/pos/categories
http://192.169.196.162:8080/pos/categories/<user_name>
http://192.169.196.162:8080/pos/categories/<user_name>/<category_id>

http://192.169.196.162:8080/pos/products
http://192.169.196.162:8080/pos/products/<user_name>
http://192.169.196.162:8080/pos/products/<user_name>/<product_id>

http://192.169.196.162:8080/pos/stockdiary
http://192.169.196.162:8080/pos/stockdiary/<user_name>
http://192.169.196.162:8080/pos/stockdiary/<user_name>/<stock_id>




