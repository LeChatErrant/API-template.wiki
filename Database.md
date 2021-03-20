# Database

The database used is [postgreSQL](https://www.postgresql.org/). It's stable, maintained, and will fit most general usecases.

## ORM

An ORM (Object Relational Mapping) is used to **abstract** communication with the database, to convert the relational representation into data structures understood in code and to avoid several security issues

This project uses [Prisma](https://www.prisma.io/), which is in my mind the most convenient ORM among all

It guaranties **type-safety** directly from your database model, drastically increasing **auto-completion** and **jump-to-definition** features, and comes along with a great documentation and powerful tooling (described below).

It's simple : you code **faster**, and if you're doing something wrong, the typescript compiler will **scream** on you at build time

<p align="center">
  <img src="https://github.com/LeChatErrant/API-template/blob/master/.github/assets/orm.png">
</p>

## Schema

With Prisma, schema is written in PSL (Prisma Schema Language). It makes you model pretty straightforward

The model is the unique source of truth, from which you define the shape of the data, create migrations and generate the whole data access layer

<p align="center">
  <img src="https://github.com/LeChatErrant/API-template/blob/master/.github/assets/schema.png">
</p>



**IMPORTANT** : Prisma is a **generated** ORM.

Each time you modify the [schema.prisma](/prisma/schema.prisma), you need to **regenerate** your ORM (to have up-to-date methods and types)

It can be achieved through `npm run generate`

> Notice that launching the dev mode will watch for any changed to reload the ORM automatically
>
> You **won't need** to execute `npm run generate` manually, even in production mode, but it's still good to know

## Migrations

## Studio