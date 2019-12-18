#  **Groups**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Private  |  For authorized users | */group* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Create  | authorized  | /create | POST | Authorization: Bearer &lt;access token> |
| Edit  | authorized | /edit | POST | Authorization: Bearer &lt;access token> |
| Get  | authorized | /get | POST | Authorization: Bearer &lt;access token> |
| Statistics  | authorized | /statistics | POST | Authorization: Bearer &lt;access token> |
| Get all  | authorized | /getAll | POST | Authorization: Bearer &lt;access token> |

### JSON Schema

#### Create
```json
#Request
{
  "entry": "ISO8601",
  "graduation": "ISO8601",
  "specialtyID": "Number",
  "number": "Number",
}
```
```json
#Response
{
  "created": "Boolean",
  "group": "Object",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Edit
```json
#Request
{
  "groupID": "Number",
  "entry": "ISO8601",
  "graduation": "ISO8601",
  "specialtyID": "Number",
  "number": "Number",
}
```
```json
#Response
{
  "edited": "Boolean",
  "group": "Object",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Get
```json
#Request
{
  "groupID": "Number",
}
```
```json
#Response
{
  "group": "Object",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Statistics
```json
#Request
{
  "groupID": "Number",
}
```
```json
#Response
{
  "students": "Array",
  "groupAVG": "Number",
  "marksValuesCount": "Number",
  "marksCount": "Number",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |


#### Get all
```json
#Request
{
  "specailtyID": "Number",
}
```
```json
#Response
{
  "groups": "Array",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |