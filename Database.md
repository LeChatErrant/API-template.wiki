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

## Migrations

## Studio