The SDK has WIP support for multi-tenant bots.

The main use case is one app can support multiple pages. You need approval for an app, but you don't need approval for linking an app with a page. With a multi-tenant bot, you can quickly add and remove your bot to pages and only deal with the approval process once.

There's working code for this in: https://github.com/crccheck/messenger-slack-ghost But that bot does not respond. Using `res.reply` will automatically take into account the Page.

## How to

when starting a new `Messenger` instance, pass in a `pages` config that's a map of page ids to page access tokens.
For example:

```js
const { Messenger } = require('launch-vehicle-fbm')

const pages = {
  987654321012345: null,
  "999999999999999": "EAAZAwVJrsqyMaryHadALittleLamb"
}
new Messenger({ pages })
```

As you can see, it doesn't matter if you quote the pageId, JavaScript doesn't care. If you have a choice, you should prefer to quote page ids.