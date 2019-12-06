#  **Profile**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Private  |  For authorized users | */profile* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| User information  | authorized  | /getInformation | POST | Authorization: Bearer &lt;access token> |
| Edit profile  | authorized | /edit | POST | Authorization: Bearer &lt;access token> |
| Change password  | authorized | /changePassword | POST | Authorization: Bearer &lt;access token> |

### JSON Schema

#### User information
```json
#Request
{
	"userId": "Number"
}
```
```json
#Response
{
	"user": "Object"
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Edit profile
```json
#Request
{
	"address": "String",
	"name": "String"
}
```
```json
#Response
{
	"id": "Number",
	"access": "String",
	"refresh": "String"
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Change password
```json
#Request
{
	"oldPassword": "String",
	"newPassword": "String"
}
```
```json
#Response
{
	"passwordWasChanged": "Bool"
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |

