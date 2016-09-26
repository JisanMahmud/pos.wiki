# How to Build:
- Download Eclipse (Developed with Luna)
- Download all the REST plugins for web development.
- Clone the project.
- Export the project into WAR file.

# How to Deploy:
- Login to 192.169.196.162.
- Login as root user [sudo su].
- Go to root directory [cd /]
- Create a file named onlyne.config [It will be used for the sql server config file]
- Fill up the following data with new line [DB_URL, DB_USER_NAME, and DB_PASS must be in new line. Ohterwise it won't work.]
- DB_URL=jdbc:mysql://localhost:3306/onlynepos
- DB_USER_NAME=onlynepos
- DB_PASS=onlynepos
- Stop Tomcat [tomcat stop]
- Go to /usr/share/tomcat/webapps/ and remove all files.
- Copy the pos.war file into the directory.
- Start Tomcat [tomcat start]

# How to Test:
- Use Postman as client to Test.

# User Concept:
## User Account and User ID:
To access the POS services, user account is must. A user account can have multiple user ids. Suppose James wants 3 user ids for his shop. So There will be a user account named "James" and Under James there will be 3 user id with 3 different passwords.

## User Role:
- **ADMIN:** Read/Write Permissions to all user data and User Management.
- **POS:** Read/Write Permissions to only own data.
- **USER:** Read Permission to only own data.

## Server Admin Account:
- **ID:** super_admin
- **PASSWORD:** onlyne@admin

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
	"userId": "Test_User_1",
	"userName": "Test_User",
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

### Add New Category:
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
- **Description:** Can update category to any user account [determined by user_name]. Need to provide the category info in the above json format. All the fields in json format must be given.

***

- **Url:** [POST] http://192.169.196.162:8080/pos/categories/[user_name]
- **Permission:** POS
- **Description:** Can update category of only own user account [determined by user_name]. Need to provide the category info in the correct json format. All the fields in json format must be given. If [user_name] mismatches with the login user account, it will fail.

### Delete Category:
- **Url:** [DELETE] http://192.169.196.162:8080/pos/categories/[user_name]/[category_id]
- **Permission:** ADMIN
- **Description:** Can delete category of any user account [determined by user_name]. Need to provide the category id.

***

- **Url:** [DELETE] http://192.169.196.162:8080/pos/categories/[user_name]/[category_id]
- **Permission:** POS
- **Description:** Can delete category of only own user account [determined by user_name]. Need to provide the category id. If [user_name] mismatches with the login user account, it will fail.

## Product Management:
### Get Product Info:
- **Url:** [GET] http://192.169.196.162:8080/pos/products
- **Permission:** ADMIN
- **Description:** Get all product info from all users in json format.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** ADMIN
- **Description:** Get all product info from own account in json format. Admin can view any user's product info.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** POS, USER
- **Description:** Get all product info from own account in json format. If the [user_name] mismatches with the login user account, it will return nothing

### Add New Product:
- **Url:** [PUT] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** ADMIN
- **Description:** Can add new product to any user account [determined by user_name]. Need to provide the product info in the following json format.
{
    "category": "532b6d60-9ff7-47dc-8717-9b64c7f5a35f",
    "code": "Product",
    "codetype": "None",
    "display": "<html>Rice",
    "id": "23ce9871-b0ba-40ae-986b-62df442d69df",
    "image": "Test_Image",
    "isVPrice": false,
    "isVerpatrib": false,
    "iscom": false,
    "kitchen": false,
    "name": "Rice",
    "priceBuy": 140,
    "priceSell": 200,
    "printkb": false,
    "reference": "Product",
    "scale": false,
    "sendStatus": false,
    "service": false,
    "stockCost": 0,
    "stockVolume": 0,
    "stockunits": 0,
    "taxcat": "000",
    "textTip": "tool tip",
    "userId": 4,
    "warranty": false
}

***

- **Url:** [PUT] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** POS
- **Description:** Can add new product to only own user account [determined by user_name]. Need to provide the product info in the correct json format. If [user_name] mismatches with the login user account, it will fail.

### Update Product Info:
- **Url:** [POST] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** ADMIN
- **Description:** Can update product of any user account [determined by user_name]. Need to provide the product info in the above json format. All the fields in json format must be given.

***

- **Url:** [POST] http://192.169.196.162:8080/pos/products/[user_name]
- **Permission:** POS
- **Description:** Can update product of only own user account [determined by user_name]. Need to provide the product info in the correct json format. All the fields in json format must be given. If [user_name] mismatches with the login user account, it will fail.

### Delete Product:
- **Url:** [DELETE] http://192.169.196.162:8080/pos/products/[user_name]/[product_id]
- **Permission:** ADMIN
- **Description:** Can delete product of any user account [determined by user_name]. Need to provide the product id.

***

- **Url:** [DELETE] http://192.169.196.162:8080/pos/products/[user_name]/[product_id]
- **Permission:** POS
- **Description:** Can delete product to only own user account [determined by user_name]. Need to provide the product id. If [user_name] mismatches with the login user account, it will fail.

## Stock Management:
### Get Stock Info:
- **Url:** [GET] http://192.169.196.162:8080/pos/stockdiary
- **Permission:** ADMIN
- **Description:** Get all stock info from all users in json format.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** ADMIN
- **Description:** Get all stock info from own account in json format. Admin can view any user's stock info.

***

- **Url:** [GET] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** POS, USER
- **Description:** Get all stock info from own account in json format. If the [user_name] mismatches with the login user account, it will return nothing

### Add New Stock:
- **Url:** [PUT] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** ADMIN
- **Description:** Can add new stock to any user account [determined by user_name]. Need to provide the stock info in the following json format.
{
    "appUser": "Administrator",
    "dateNew": "Sat Sep 10 22:39:33 BDT 2016",
    "id": "aa6a2071-219a-4e09-9ab7-09e1059ce27f",
    "location": "0",
    "price": 200,
    "product": "23ce9871-b0ba-40ae-986b-62df442d69df",
    "reason": -1,
    "units": -1,
    "userId": 4
}
***

- **Url:** [PUT] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** POS
- **Description:** Can add new stock to only own user account [determined by user_name]. Need to provide the stock info in the correct json format. If [user_name] mismatches with the login user account, it will fail.

### Update Stock Info:
- **Url:** [POST] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** ADMIN
- **Description:** Can update stock of any user account [determined by user_name]. Need to provide the stock info in the above json format. All the fields in json format must be given.

***

- **Url:** [POST] http://192.169.196.162:8080/pos/stockdiary/[user_name]
- **Permission:** POS
- **Description:** Can update stock of only own user account [determined by user_name]. Need to provide the stock info in the correct json format. All the fields in json format must be given. If [user_name] mismatches with the login user account, it will fail.

### Delete Stock:
- **Url:** [DELETE] http://192.169.196.162:8080/pos/stockdiary/[user_name]/[stock_id]
- **Permission:** ADMIN
- **Description:** Can delete stock of any user account [determined by user_name]. Need to provide the stock id.

***

- **Url:** [DELETE] http://192.169.196.162:8080/pos/stockdiary/[user_name]/[stock_id]
- **Permission:** POS
- **Description:** Can delete stock to only own user account [determined by user_name]. Need to provide the stock id. If [user_name] mismatches with the login user account, it will fail.





