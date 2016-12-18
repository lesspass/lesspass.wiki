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

Even encrypted on a database, passwords got stolen, so do databases. 

If you create an account on LessPass Database to save your profiles, don't use your master password! Instead use a LessPass generated password.

To prevent users from doing this mistake, we added a new feature on the login form:

> [ ] Check me if you want to use your master password here.

![login form: check to use generated password](http://i.imgur.com/voejbcy.png)

This will replace your master password into a LessPass generated password with default password profile.

## How much does LessPass cost per year?

 * servers and backups on Vultr : $180
 * domain name on Gandi: $15
 * SSL certificate on Comodo: 5$ 

To operate properly LessPass costs us $200/year. For you the service is free.