# Bookkeeping
Serverless console: https://platform.serverless.com/services/jimmyfnugent/smashbits/dev
Serverless function: https://platform.serverless.com/services/jimmyfnugent/smashbits/dev?serviceShareToken=e0d9d24500e91b4209131d7c442d48ce8266e2c69218ba12a4003c3bde11d78e
MongoDB Atlas console: https://cloud.mongodb.com

# Local development
## Client
`npm run start`

This starts the React app on port 3000. It automatically knows to look for the server on port 3001 if it’s a local run.

## Server
`node --inspect-brk /usr/bin/serverless offline start`

This lets you debug with chrome://inspect -> DevTools for Node. It’ll wait for you to open dev tools to actually start the server, which will be on port 3001, and will automatically insert a breakpoint on the first line. The server code gets compiled by Webpack, which you can find in DevTools by Ctrl + P'ing for `server/.webpack/service/index.js`.

We recommend [Advanced REST Client](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo?hl=en-US) for issuing requests to the server for development.

## Database
Currently we have local builds editing the deployed `test` Mongo database, though we're looking into a nicer way to play with a local Mongo instance (you're welcome to install mongodb locally yourself and try it). For the Serverless function to access MongoDB Atlas, you need an API key; ping TheNuge to get it. The Node code looks for the store URI for different stages (e.g. dev, prod) under `server/secret/config.$STAGE.yml`, e.g:

```
> cat server/secret/config.dev.yml
storeUri: mongodb+srv://$USER:$PASSWORD@$MONGO_URI
```
