#  **Authorization**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Public  |  For everyone | */auth* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Sign in  | public  | /signIn | POST | none |
| Sign up  | public | /signUp | POST | none |
| Log out  | authorized  | /logOut | POST | Authorization: Bearer &lt;acsess token> |
| Log out from all diveces | authorized | /logOutAll | POST | Authorization: Bearer &lt;acsess token> |
| Forgot password  | public  | /forgot | POST | none |

### JSON Schema

#### Sign in
```json
#Request
{
	"email": "String",
	"password": "String",
	
	"optionals": {
		"rememberMe": "bool"
	}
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
| Email is used  |  There is an account with this email | ERROR_AUTH_EMAIL_IS_USED |
| Password is not secure  | The password must consist of letters lower and upper case and numbers with minimum length $PASSWORD_MIN_LENGTH | ERROR_AUTH_PASSWORD_IS_NOT_SECURE |

