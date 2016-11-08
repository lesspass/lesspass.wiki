Managing your Internet passwords is not easy. You probably use a password manager to help you. The system is simple, the tool generates random passwords whenever you need them and save them into a file protected with a strong password.

This system is very robust, you only need to remember one password to rule them all! Now you have a unique password for each site on the Internet.

I have used this system for a long time. But every time I met the same problems:

* How do I synchronize this file on all my devices?
* How do I access a password on my parents’ computer without installing my password manager?
* How do I access a password on my phone, without any installed app?

So I searched for a simpler solution and as none satisfied all those criterion I created LessPass.

The trick is to compute passwords rather than generate and store random passwords.

**LessPass generates unique passwords for websites, email accounts, or anything else based on a master password and information you know.**

LessPass is different from other password managers that you can find on the Internet because:

 * It does not save your passwords in a database ;
 * It does not need to sync your devices together ;
 * It is open source (source code can be audited).

The system uses a [pure function](https://en.wikipedia.org/wiki/Pure_function), i.e. a function that given the same parameters will always give the same result. In our case, given a login, a master password, a site and options it will returns a unique password.

No need to save your passwords in an encrypted file. You just need to access the tool to recalculate a password from information that you know (mostly the login).

To raise the cost of breaking your master password, the generation of the password must be time consuming, especially by brute force. So LessPass uses [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) with 8192 iterations and a hash function sha-256.

![algo](https://cdn-images-1.medium.com/max/800/1*2ttVYuImHj_Rj_nXcDnsRQ.png)