This is how you can interact with a MongoDB database with the built-in Database interface:

```js
// Importing Database class (Database.js)
const Database = require('./database/Database')
// Initializing object
const db = new Database(GUILD_ID)
// Connecting to database
const connection = await db.connect()

// Getting a key value
const { staffRoleId } = connection.guild.setup.roles
// Setting a key value
connection.guild.setup.roles.staffRoleId = '123123123123'
// Saving database data
await connection.guild.save()
// Disconnecting from database
await connection.disconnect()
```

> *NOTE: if you're using it inside a function, you need to make it asynchronous*
