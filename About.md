# About

## Linter

## Logging

## Handlers

**Express doesn't handle errors thrown in an async context**.

It means that even with an error middleware, errors won't be catched if they are thrown from an async handler, and your app will crash

I know

It's insane

To avoid this problem, handlers need to be wrapped in [express-async-handler](https://www.npmjs.com/package/express-async-handler)

```javascript
router.post('/signin', handler(async (req, res) => {
  /*  Errors can safely be thrown */
}));
```
