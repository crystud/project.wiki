**There are such roles in the system:**
* Admin ['admin']
* User ['user']
* Student ['student']
* Teacher ['teacher']

For check, user roles use verifyUser[&lt;role&gt;...] middleware.

You can add this middleware to a single route: 
```javascript
router.post('/create', verifyUser([ 'teacher', 'admin' ]), checkSchema({}, (req, res) => {})
```
or all routes of module:

```javascript
import verifyUser from '../../middlewares/verifyUser'

const router = Router()

router.use(verifyUser['admin'])
...
export default router
```