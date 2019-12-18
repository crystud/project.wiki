#  **Schedule**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Private  |  For authorized users | */schedule* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Create schedule  | authorized  | /create | POST | Authorization: Bearer &lt;access token> |
| Get day schedule  | authorized | /day | POST | Authorization: Bearer &lt;access token> |
| Get week schedule  | authorized | /week | POST | Authorization: Bearer &lt;access token> |

### JSON Schema

#### Create schedule
```json
#Request
{
  "day": "Object",
  "classID": "Object",
  "timetableID": "Object",
  "roomID": "Object",
  "isNumerator": "Object"
}
```
```json
#Response
{
  "created": "Boolean",
  "schedule": "Object",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Get day schedule
```json
#Request
{
  "day": "Number",
  "groupID": "Number",
}
```
```json
#Response
{
  "fetched": "Boolean",
  "schedule": "Array",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Get week schedule
```json
#Request
{
  "groupID": "Number"
}
```
```json
#Response
{
  "fetched": "Boolean",
  "days": "Array",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |

