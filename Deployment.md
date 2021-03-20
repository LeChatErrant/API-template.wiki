# Deployment

The API can be launched into
 - **development** mode, to hot reload while coding
 - **production** mode, with the whole containerized stack

| ![Deployment example](https://github.com/LeChatErrant/API-template/blob/master/.github/assets/deployment.gif) |
|---|
| Development mode | 

## Configuration

Application is configured through **environment variables**

Pre-configured environment variables are available in the [.envrc](/.envrc) file. Use it to configure your application during development

.envrc files are automatically loaded by [direnv](https://direnv.net/). I strongly recommand installing it, **along with its shell hook**, to have an isolated development environment

If, for any reason, you don't want to / you can't use direnv, simply `source .envrc` to load environment variables into your shell

> Even environment variables are typed and validated thanks to [env-var](https://www.npmjs.com/package/env-var)

## Development

To launch the project in **development** mode

1. Make sure the [.envrc](/.envrc) is loaded
2. If no database is running, simply launch one locally with `npm run dev:db`
3. Run `npm run dev`

The development mode will continuously watch your files to **reload** the API as you code, and will even **regenerate the ORM** on schema's changes!

## Production

The whole containerized stack can be launched with **docker-compose**

Run `docker-compose up --build` to launch **redis**, the **database** and the **API** connected altogether, or specify which service you desire

Environment variables are forwarded in containers, so don't forget to change sensitive informations such as root credentials

> Database is made persistent through a docker volume

## Scaling

If you are need to scale the API, have a look at [devops-template](https://github.com/LeChatErrant/devops-template) **(work still in progress)**

It provides a full Kubernetes infrastructure for the API-template, along with monitoring, SSL, alerting, and a lot more