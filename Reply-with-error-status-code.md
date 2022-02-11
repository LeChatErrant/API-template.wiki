# Reply with error status code

Every errors are catched thanks to the central **[errorMiddleware](https://github.com/LeChatErrant/API-template/blob/master/src/middlewares/errorMiddleware.ts)**

It means you can safely throw anywhere in your controllers

```typescript
import createError from 'http-errors'
import httpStatus from 'http-status-codes';
import { ApiError } from './appErrors';

export async function createPost(payload) {
  if (...) {
    throw new ApiError(httpStatus.UNAUTHORIZED, 'What\'s the point in coding now ?');
  }
}
```

## RO

Every responses going out of the API inherits from the same interface: the RO (Response Object). The **[errorMiddleware](https://github.com/LeChatErrant/API-template/blob/master/src/middlewares/errorMiddleware.ts)** automatically format them

```typescript
interface Ro {
  error?: {
    statusCode: number;
    message: string;
  };
}
```

It ensures maximal coherence and the thanks of the front-end team

## Crashes

If any of your route crashes, for a reason or another, the error **will still be catched** by the error middleware.

It will be printed to error output (to help developers solving the issue), and converted into a `500 - Internal server error` response
