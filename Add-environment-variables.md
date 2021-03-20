# Add environment variables

> :warning: If you haven't read the **[Getting started - Configuration](https://github.com/LeChatErrant/API-template/wiki/Getting-started#Configuration)** section, you should start with it

Environment variables are made available into the app through the **[appConfig](https://github.com/LeChatErrant/API-template/blob/master/src/appConfig.ts)** file.

To add a new one : 
 1. Add it into the **[appConfig](https://github.com/LeChatErrant/API-template/blob/master/src/appConfig.ts)**
 2. Add it into your **[docker-compose](https://github.com/LeChatErrant/API-template/blob/master/.envrc)**, to correctly forward it when running `docker-compose up`
 3. Give it a default value in your **[.envrc](https://github.com/LeChatErrant/API-template/blob/master/.envrc)**
 4. Reload your **[.envrc](https://github.com/LeChatErrant/API-template/blob/master/.envrc)** (`direnv allow` or `source .envrc`)
