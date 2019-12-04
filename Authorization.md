#  **Authorization**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Public  |  For everyone | */auth* |

### Routes
| name | type | route | headers |
| ------------ | ------------ | ------------ | ------------ |
| Sign in  | public  | /signIn | none |
| Sign up  | public | /signUp | none |
| Log out  | authorized  | /logOut  | Authorization: Bearer &lt;acsess token> |
| Log out from all diveces | authorized  | /logOutAll | Authorization: Bearer &lt;acsess token> |
| Forgot password  | public  | /forgot | none |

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

