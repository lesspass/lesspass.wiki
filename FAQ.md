## What does the counter do?

The counter change the generated password without changing your master password. 

## How does this compare with KeePass?

| Keepass | LessPass |
| ---- | ---- |
store password in an encrypted vault | compute a unique password for every site based on a unique information you know
| While this is great, you need a way to sync your vault between all your devices | No need to sync your passwords.
| "fat client" | a web app, a Firefox and Chrome extension as well as a CLI tool

## Why no Desktop App?

There ~is~ was a desktop application built with electron. 

Due to the low number of downloads and the lack of time to maintain the code. However, you can get the source code from the commit 
[/desktop@495e8b3](https://github.com/lesspass/lesspass/tree/495e8b3323cb3a7f24dce03e4d01158affa8ccf7/desktop)

## Why there is no auto-fill feature in the web extension?

We remove auto-fill generated password for the following reasons:

 * auto-fill generated password came with breaches (see last [LastPass breach](https://news.ycombinator.com/item?id=12171547), [Advertisers capturing your data](https://twitter.com/sawaba/status/947459948329472000)) ;
 * require to inject a script on every page, even if you don't open the extension, to get the auto-fill. We don't want that.

So we remove the feature.

## You should never save your master password

Even encrypted on a database, passwords got stolen, so do databases. 

If you create an account on LessPass Database to save your profiles, don't use your master password! Instead use a LessPass generated password.

To prevent users from doing this mistake, we added a new feature on the login form:

![encrypt_my_master_password](http://i.imgur.com/jwVooSs.png)

This will replace your master password into a LessPass generated password with default password profile.

## How much does LessPass cost per year?

 * servers and backups on Vultr : $200
 * domain name on Gandi: $15

To operate properly LessPass costs us $215/year. For you the service is free.

## Does lesspass use a hosted database?

You can use LessPass offline without any database.
But we all know sites with stupid password rules. For example, my bank only allows numbers. I don't want to remember those options (=no letters, no symbols, length of 8, etc) 

So we created a "connected" version to help users to memorize complex password profiles.


## What information are saved in LessPass Database?

We save your email and password.
We save your password profiles when you click the save button.

A password profile looks like this:

     {
        "id": "01af05117-429f-953e-zz2f-1a1125471d179",
        "login": "contact@lesspass.com",
        "site": "example.org",
        "lowercase": false,
        "uppercase": false,
        "symbols": false,
        "numbers": true,
        "counter": 1,
        "length": 8,
        "version": 2,
        "created": "2016-11-10T10:57:25.147095Z",
        "modified": "2017-02-08T12:42:34.880316Z"
    }

## How does the local storage work?

Default configuration of LessPass can be saved locally.

Local storage is only here to improve user experience.
Data stored in localStorage has no expiration time, even if you close your browser, data stay in local.

See [When is localStorage cleared?](http://stackoverflow.com/a/37105645/866886) to clean local storage

## What is the keyboard shortcut to open the web extension pop up?

<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd>.