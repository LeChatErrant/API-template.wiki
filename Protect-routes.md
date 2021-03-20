# Authentification

Some routes need the user to be **logged in**

You can protect such routes with the *authMiddleware*

```javascript
import authMiddleware from '../../middlewares/authMiddleware';

router.get(
  '/some-confidential-informations',
  authMiddleware,
  handler(async (req, res) => {
    /*  Here, you are sure the user is logged in*/
  })
);
```

# Ownership

The Ownership middleware scopes an API resource to a specific user
Basically, it ensures **nobody** except the user owning the resource can access it, unless admin

In summary, it does 3 things :
 - It checks if the user is logged in
 - It checks if the user has the right to access the requested resources
   - If the user has the role `USER`, he cannot access resources from other users
   - If the user has the role `ADMIN`, he can access resources from every users

```javascript
import ownershipMiddleware from '../../middlewares/ownershipMiddleware';

router.get(
  '/users/:userId/resources',
  handler(async (req, res) => {
    /* Any user can GET /users/XXX/resource */
  })
);

router.post(
  '/users/:userId/resources',
  ownershipMiddleware,
  handler(async (req, res) => {
    /* Only the user XXX can POST /users/XXX/resource */
  })
);

```
