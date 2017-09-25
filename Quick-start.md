Follow this guide for how to set up an Application and a Page: https://developers.facebook.com/docs/messenger-platform/guides/quick-start

## Hello world

```
const { Messenger, Text } = require('launch-vehicle-fbm')
const reqPromise = require('request-promise')

const messenger = new Messenger()

messenger.on('text', ({ reply, text }) => {
  reply(new Text(text))
})

messenger.start()
```