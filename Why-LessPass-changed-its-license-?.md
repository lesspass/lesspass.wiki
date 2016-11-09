# Why LessPass changed its license ?

**TL;DR:** An open community starts with a good license. That’s why we decided to change LessPass license from `MIT` to `GPLv3`.

When we started the project we wanted a permissive license in order to be **developers-friendly**. In my head I thought, If someone want to use `lesspass-core` in his software (closed or open source) he can. So when we initiated the repo, in November 2015, we chose the MIT license.

> But what’s the biggest problem an open source password manager can encounter ?

In my opinion, it's that someone found a breach in the code and don’t share it with the community.

As open source softwares will include our code, we as a community should be able to review the code to see if there bugs or regressions as well as improve as a whole.

The bigger the community become the more interesting it will be for an attacker to try to crack LessPass. So, we need to **encourage our community to go on the right direction and this should be done by desgin** not accidentally.

This is in order to fight our –developers– bias to do highly technical stuff that only a few can use, and instead think **how we can offer, not just more, but better freedom to the community**. As without our community we don't exists.

## 4 Principles of Free Software

0. The freedom to run the program as you wish, for any purpose ;
0. The freedom to study how the program works, and change it so it does your computing as you wish. Access to the source code is a precondition for this ;
0. The freedom to redistribute copies so you can help your neighbor ;
0. The freedom to distribute copies of your modified versions to others. By doing this you can give the whole community a chance to benefit from your changes. Access to the source code is a precondition for this.

The last point is very important :

> Give the whole community a chance to benefit from your changes

## John Doe can be bad

Now, imagine someone, let's call him _John Doe_, is making a closed-source software, distributing it and using `lesspass-core`. If John Doe found a bug, it could be interesting for him to stay silent and gain either financial or competitive benefits from that. This is bad for the community as it means bugs are not fixed as fast as they should and even could lead to potential exploit.

> So we should try and prevent this behavior as much as we can.

## Changing the license

One way for us to do that is through the license we use and it should forbid the above mentioned use-case.

We choose the [GNU General Public License v3.0](http://choosealicense.com/licenses/gpl-3.0/), aka `GNU GPLv3`, that is a license that forbid our software to be used in a distributed closed source software. _Distributed_ means _share to each of a number of recipients_. So if someone want to use LessPass in a closed source software without distributing it, he can. Actually one company making closed software is using `lesspass-cli`, and it’s totally find. But if he try to distribute it, **he should open the source code to be compliant with the license**.

With Édouard we think about the community we want to build. We want to protect our community from dangerous things that can happen as much as we can.

We thanks Taziden and Aerill for expressing their views on the subject. It helped me to ask me some questions.
