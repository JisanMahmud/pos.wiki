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

- **Url:** [GET] http://192.169.196.162:8080/pos/users/[user_name]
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
- **Url:** [DELETE] http://192.169.196.162:8080/pos/users/[user_name]
- **Permission:** ADMIN
- **Description:** Delete User and all its corresponding user ids.

***

- **Url:** [DELETE] http://192.169.196.162:8080/pos/users/id/[user_id]
- **Permission:** ADMIN
- **Description:** Delete the particular user id. [All user ids will be unique so no need of user name.]

## Category Management:
### Get Category Info:
- **Url:** [GET] http://192.169.196.162:8080/pos/categories
- **Permission:** ADMIN
- **Description:** Get all category info from all users in json format.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** ADMIN
- **Description:** Get all category info from own account in json format. Admin can view any user's category info.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** POS, USER
- **Description:** Get all category info from from own account in json format. If the [user_name] mismatches with the login user account, it will return nothing

### Addming New Category:
- **Url:** [PUT] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** ADMIN
- **Description:** Can add new category to any user account [determined by user_name]. Need to provide the category info in the following json format.
{
    "catShowName": true,
    "id": "532b6d60-9ff7-47dc-8717-9b64c7f5a35f",
    "image": "Test_Image",
    "name": "Food",
    "textTip": "Tool Tip",
    "userId": 4
}

***

- **Url:** [PUT] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** POS
- **Description:** Can add new category to only own user account [determined by user_name]. Need to provide the category info in the correct json format. If [user_name] mismatches with the login user account, it will fail.

### Update Category Info:
- **Url:** [POST] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** ADMIN
- **Description:** Can update category to any user account [determined by user_name]. Need to provide the category info in the above json format.

***

- **Url:** [POST] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** POS
- **Description:** Can update category of only own user account [determined by user_name]. Need to provide the category info in the correct json format. All the fields in json format must be given. If [user_name] mismatches with the login user account, it will fail.

### Delete Category:
- **Url:** [DELETE] http://192.169.196.162:8080/pos/categories/[user_name]/[category_id]
- **Permission:** ADMIN
- **Description:** Can delete category of any user account [determined by user_name]. Need to provide the category id.

***

- **Url:** [POST] http://192.169.196.162:8080/pos/categories/[user_name]/[category_id]
- **Permission:** POS
- **Description:** Can delete category to only own user account [determined by user_name]. Need to provide the category id. If [user_name] mismatches with the login user account, it will fail.



http://192.169.196.162:8080/pos/categories
http://192.169.196.162:8080/pos/categories/<user_name>
http://192.169.196.162:8080/pos/categories/<user_name>/<category_id>

http://192.169.196.162:8080/pos/products
http://192.169.196.162:8080/pos/products/<user_name>
http://192.169.196.162:8080/pos/products/<user_name>/<product_id>

http://192.169.196.162:8080/pos/stockdiary
http://192.169.196.162:8080/pos/stockdiary/<user_name>
http://192.169.196.162:8080/pos/stockdiary/<user_name>/<stock_id>




