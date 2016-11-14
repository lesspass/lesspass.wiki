## How does this compare with KeePass ?

| Keepass | LessPass |
| ---- | ---- |
store password in an encrypted vault | compute a unique password for every site based on a unique information you know
| While this is great, you need a way to sync your vault between all your devices | No need to sync your passwords.
| "fat client" | a web app, a Firefox and Chrome extension as well as a CLI tool


## Why there is no auto-fill feature in the web extension?

We remove auto-fill generated password for the following reasons:

 * auto-fill generated password came with breaches (see last [LastPass breach](https://news.ycombinator.com/item?id=12171547)) ;
 * require to inject a script on every page, even if you don't open the extension, to get the auto-fill. We don't want that.

So we remove the feature.

## You should never save your master password

Your master password should not be saved, even encrypted on a database. Databases get stolen. If you create an account on LessPass Database to save your profiles, you should not use your master password. You should use the LessPass generated password for site `lesspass.com` and your `email`.
There is a feature on the login form to do so:

 * enter your email
 * enter your master password in the password field
 * click on the checkbox `Check me if you want to use your master password here.` **It will replace your master password into a LessPass generated password with default password profile.**

![login form](http://i.imgur.com/voejbcy.png)