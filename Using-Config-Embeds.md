This is how you can use the built-in Embeds generators on your code:

```js
const { Embeds } = require('./config.js')

const errorEmbed = Embeds.ERROR('Error description', interaction)
console.log(errorEmbed)
/*
Returns:
EmbedBuilder {
  data: {
    description: 'Error description',
    color: 16712704,
    author: {
      name: GUILD_NAME,
      url: undefined,
      icon_url: GUILD_ICON_URL
    }
  }
}
*/

// Using it to reply an interaction
interaction.reply({ embeds: [errorEmbed] })
```

> *NOTEs: you can also import the `Embeds` object from the client:*
> ```js
> const { Embeds } = intearction.client.config
> ```

> *Available generators:*
> * *`ERROR`*
> * *`SUCCESS`*
> * *`INFO`*

