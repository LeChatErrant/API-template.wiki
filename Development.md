# Development

To launch the project in **development** mode

1. Make sure the [.envrc](/.envrc) is loaded (have a look [here](https://github.com/LeChatErrant/API-template/wiki/Configuration))
2. If no database is running, simply launch one locally with `npm run dev:db`
3. Run `npm run dev`

The development mode will continuously watch your files to **reload** the API as you code, and will even **regenerate the ORM** on schema's changes!

