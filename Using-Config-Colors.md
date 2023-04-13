This is how you can use the built-in colors on your code:

```js
const { Colors } = require('./config.js')

console.log(Colors.clear.Green) 
// Returns the green decimal color number (7844437 -> #77B255)
console.log(Colors.dark.Purple)
// Returns the dark purple decimal color number (5846677 -> #593695)
console.log(Colors.custom.Booster)
// Return the discord booster pink decimal color number (16023551 -> #f47fff)
```

> *NOTES:* 
>
> *You can also import the `Colors` object from the client:*
> ```js
> const { Colors } = intearction.client.config
> ```

> *When adding new colors, the key value must be the decimal color code. You can use a HEX to decimal converter website [like this one](https://www.rapidtables.com/convert/number/hex-to-decimal.html) for it.*
> 