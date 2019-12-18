#  **Classes**

|  type | access | route prefix |
| ------------ | ------------ | ------------ |
| Private  |  For authorized users | */class* |

### Routes
| name | access| route | type | headers |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| Create class  | authorized  | /create | POST | Authorization: Bearer &lt;access token> |
| Edit class  | authorized | /edit | POST | Authorization: Bearer &lt;access token> |
| Get class  | authorized | /get | POST | Authorization: Bearer &lt;access token> |
| Get group classes  | authorized | /getGroupClasses | POST | Authorization: Bearer &lt;access token> |
| Set mark  | authorized | /setMark | POST | Authorization: Bearer &lt;access token> |
| Get marks  | authorized | /getMarks | POST | Authorization: Bearer &lt;access token> |
| Get statistics  | authorized | /getStatistics | POST | Authorization: Bearer &lt;access token> |

### JSON Schema

#### Create class
```json
#Request
{
  "teacherID": "Number",
  "subgroups": "Boolean",
  "groupID": "Number",
  "subgroupID": "Number",
  "subjectID": "Number",
}
```
```json
#Response
{
  "created": "Boolean",
  "class": "Object",
}
```
Errors:

| name  | description | error const |
| ------------ | ------------ |------------|
| | | | |

