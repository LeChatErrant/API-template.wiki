## Integration tests

Application routes are tested with **[jest](https://jestjs.io/)** and **[supertest](https://www.npmjs.com/package/supertest)**

1. Launch database and redis (`npm run dev:db && npm run dev:redis`)
2. Launch tests `npm run integration`

![Integration tests](https://github.com/LeChatErrant/API-template/blob/master/.github/assets/integration.png)

Code **coverage** is displayed at the end to make sure the application is truly tested

## TDD

If you are familiar with **TDD** (Test Driven Development), you can try `npm run integration:watch`

It will launch jest watcher, continuously launching tests as you code, and displaying a nice CLI to have more control over the test suite

![TDD](https://github.com/LeChatErrant/API-template/blob/master/.github/assets/TDD.png)

## Unit tests

> Coming soon