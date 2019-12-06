#  **Authorization**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Public  |  For everyone | */auth* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Sign in  | public  | /signIn | POST | none |
| Sign up  | public | /signUp | POST | none |
| Refresh  | authorized| /refresh | POST | none |
| Log out  | authorized  | /logOut | POST | Authorization: Bearer &lt;access token> |
| Log out from all devices | authorized | /logOutAll | POST | Authorization: Bearer &lt;accesstoken> |
| Forgot password  | public  | /forgot | POST | none |

### JSON Schema

#### Sign in
```json
#Request
{
	"email": "String",
	"password": "String"
}
```
```json
#Response
{
	"access": "String",
	"refresh": "String"
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Sign up
```json
#Request
{
	"email": "String",
	"password": "String",
	"address": "String",
	"name": "String"
}
```
```json
#Response
{
	"access": "String",
	"refresh": "String"
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |

