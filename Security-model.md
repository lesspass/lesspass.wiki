LessPass uses an innovative password storage/generation solution. Trade offs have been made between usability and security [to provide the best experience](https://blog.lesspass.com/lesspass-how-it-works-dde742dd18a4#.vbgschksh). Here is an overview of the risks and mitigations in place.

## I need to update an individual password

This is the purpose of the `counter`. Just increment the counter, and a new, totally different password will be generated for a specific site.

## I need to update my master password

Unfortunately, due to how lesspass works, it's not possible to change your master password without changing all your individual passwords. Fortunately, almost all websites have a `forgot my password` functionality, and thus you can update your master password now and update the individual password later using this functionality (**please verify by yourself the availability of the `forgot my password` functionality before updating**).

## What is the risk of having a weak master password

If a master password is weak (not enough entropy, attacker with supercalculator...) then bruteforcing the master password allows to derive all the other passwords. In order to bruteforce your master password, an attacker should have obtained a previously generated password, either by phishing or by data leak.

**This is why we recommend a master password of at least 20 characters, with letters, symbols, numbers. This is the only password you have to memorize, make it rock solid.**

## What are the security implication of generating passwords rather than storing them?

Storing password in a password manager means that the password database can be stolen and brute-forced offline. On the other hand, generating password means that if your your master password is compromised (bruteforcing, keylogging) all your passwords can be remotely generated.

Thus, the arbitrage you have to make is the following: **Do you prefer to secure your password database, or to secure your master password?**