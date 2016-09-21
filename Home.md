## How to Build:
- Download Eclipse (Developed with Luna)
- Download all the REST plugins for web development.
- Clone the project.
- Export the project into WAR file.

## How to Deploy to Server:


## How to Test:
- Use Postman as client to Test.

## User Role:
- ADMIN: Read/Write Permissions to all user data and User Management.
- POS: Read/Write Permissions to only own data.
- USER: Read Permission to only own data.

## List of Web Services:
- User Management
**Url:** [GET] http://192.169.196.162:8080/pos/users
**Permission:** ADMIN
**Description:** Returns info of all users in json format. 

**Url:** [GET] http://192.169.196.162:8080/pos/users
**Permission:** ADMIN
**Description:** Returns info of all users in json format.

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



{
	"userId": "user_1",
	"userName": "Customer_1",
	"userPassword": "",
	"userRole": "POS"
}



