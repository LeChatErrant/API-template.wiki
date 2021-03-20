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

The *ownershipMiddleware* scopes an API resource to a specific user
Basically, it ensures **nobody** except the user owning the resource can access it, unless admin

> Since it needs it, it checks if the user is logged in too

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
