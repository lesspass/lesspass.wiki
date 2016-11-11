## How does this compare with KeePass ?

| Keepass | LessPass |
| ---- | ---- |
store password in an encrypted vault | compute a unique password for every site based on a unique information you know
| While this is great, you need a way to sync your vault between all your devices | No need to sync your passwords.
| "fat client" | a web app, a Firefox and Chrome extension as well as a CLI tool


## Why there is no auto-fill functionality in the web extension

We remove auto-fill generated password because :

 * auto-fill generated password came with breaches (see last LastPass breach)
 * web extension load LessPass script on every site even if you don't open the extension. We don't want that.

So we remove the functionality
