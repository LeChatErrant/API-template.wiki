# Validate a request

Requests **body** parameters are validated thanks to **[class-validator](https://www.npmjs.com/package/class-validator)**

1. Define the DTO (Data Transfer Object) schema for your route

```typescript
import { IsEmail, IsOptional, IsString, MinLength } from 'class-validator';

export class UserSignupDto {
  @IsEmail()
  email!: string;

  @IsString()
  @IsOptional()
  name!: string;

  @IsString()
  @MinLength(8)
  password!: string;
}
```
2. Type your controllers

```typescript
export async function signupController(payload: UserSignupDto) {
  /*  Signup logic, with typed payload  */
}
```

3. Add the **[validationMiddleware](https://github.com/LeChatErrant/API-template/blob/master/src/middlewares/validationMiddleware.ts)** to your routes

```typescript
router.get(
  '/users/signup',
  validate(UserSignupDto),
  handler(async (req, res) => {
    /*  Here, you are sure all constraints from your DTO are respected. You can safely pass it to your controller */
    await signupController(req.body);
  })
);
```

4. Start some personal projects, since you don't even need to code anymore