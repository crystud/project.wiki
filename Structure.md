#  **Classes**

| route prefix |
| ------------ |
| */class* |

### Routes
| name | route | type | headers |
| ------------ | ------------ | ------------ | ------------ |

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

