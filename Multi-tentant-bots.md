The SDK has WIP support for multi-tenant bots.

The main use case is one app can support multiple pages. You need approval for an app, but you don't need approval for linking an app with a page. With a multi-tenant bot, you can quickly add and remove your bot to pages and only deal with the approval process once.

There's working code for this in: https://github.com/crccheck/messenger-slack-ghost But that bot does not respond. Using `res.reply` will automatically take into account the Page.