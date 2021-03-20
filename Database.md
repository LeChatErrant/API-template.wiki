# Database

The database used is **[postgreSQL](https://www.postgresql.org/)**. It's stable, maintained, and will fit most general usecases.

## ORM

An ORM (Object Relational Mapping) is used to **abstract** communication with the database, to convert the relational representation into data structures understood in code and to avoid several security issues

This project uses **[Prisma](https://www.prisma.io/)**, which guaranties **type-safety** directly from your database model, drastically increasing **auto-completion** and **jump-to-definition** features, and comes along with a great documentation and powerful tooling (described below).

It's simple : you code **faster**, and if you're doing something wrong, the typescript compiler will **scream** on you at build time

<p align="center">
  <img src="https://github.com/LeChatErrant/API-template/blob/master/.github/assets/orm.png">
</p>

## Schema

With Prisma, **[schema](https://github.com/LeChatErrant/API-template/blob/master/prisma/schema.prisma)** is written in PSL (Prisma Schema Language). It makes you model pretty straightforward

The model is the unique **source of truth**, from which you define the **shape** of the data, create migrations and generate the whole data access layer

<p align="center">
  <img src="https://github.com/LeChatErrant/API-template/blob/master/.github/assets/schema.png">
</p>



**IMPORTANT** : Prisma is a generated ORM.

Each time you modify the **[schema.prisma](https://github.com/LeChatErrant/API-template/blob/master/prisma/schema.prisma)**, you need to **regenerate** your ORM (to have up-to-date methods and types)

It can be achieved through `npm run generate`

> Notice that launching the dev mode will watch for any changed to reload the ORM automatically
>
> You **won't need** to execute `npm run generate` manually, even in production mode, but it's still good to know

## Migrations

Changing your database model **is not changing what's in your database**. That's why you need **migrations**: migrations describe those changes in your database.

Generate it with `npm run db:migrate` once you're satisfied with your new model
> It will be generated in **[prisma/migration](https://github.com/LeChatErrant/API-template/blob/master/prisma/migrations)**

Don't forget: migrations are part of your code and need to be **pushed** with it

`db:migrate` automatically apply migrations on your current database. In fact, this command shall only be used when working locally, to create new migrations

Once migrations are generated and pushed to your codebase, you can apply it on you production database with `npm run db:up`
> Be careful! It is a potentially **destructive** operation (eg: removing user table)
>
> *Triple* check before destroying your production database

Migrations are automatically applied on your database when launching the dev mode or docker-compose thanks to npm scripts, so once again it's not a command you need to type all days :wink:

I recommand reading more on Prisma Migration tool here : **[Prisma Migrate](https://www.prisma.io/docs/concepts/components/prisma-migrate)**

| ![Prisma migrations](https://i.imgur.com/OImder6.png) |
|---|
| *Migration workflow from [prisma documentation](https://www.prisma.io/docs/reference/tools-and-interfaces/prisma-migrate)* |


## Studio

The **studio** is a nice web interface allowing to visualize and edit your database in real time

Simply launch an instance with `npm run db:studio`

![Prisma studio](https://d33wubrfki0l68.cloudfront.net/6c7061054a1005d0cdfebd5dd8e353b56091beb9/65ecb/blog/posts/2020-11-studio.png)
