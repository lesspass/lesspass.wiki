This repository includes several separate implementations of LessPass. This document aspires to be the reference specification to which all implementations shall conform.

**STATUS: :warning: DRAFT IN-PROGRESS**

## Inputs

The password generation algorithm is a pure function with five inputs. 

1. **Master password** — the high-entropy secret which provides the basis of security for all output passwords
   -  *This is a text string, supporting any Unicode characters in UTF-8 format, which must not be the empty string.*
2. **Site** — the main domain name or other identifier for what you are logging in to
   - *This is a text string, supporting any Unicode characters in UTF-8 format, which must not be the empty string.*
3. **Login** — your username on the specified site (optional input)
   - *This is a text string, supporting any Unicode characters in UTF-8 format.*
   - *If this input is not provided, the default shall be the empty string.*
4. **Length** — the number of characters for the output password (optional input)
   - *If this input is not provided, the default shall be 16.*
5. **Character classes** — a set of one or more items from the set {`lowercase`, `uppercase`, `digits`, `symbols`} (optional input)
   - *If this input is not provided, the default shall be the set with all four items.*
   - `lowercase` represents `a`–`z`
   - `uppercase` represents  `A`–`Z`
   - `digits` represents  `0`–`9`
   - `symbols` represents  ``!\"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~`` 

## Guarantees

1. Generation is repetable, running the same inputs again on any implementation shall produce the same output password.
2. A generated password shall always include at least one of each selected character class (lowercase, uppercase, digits, symbols).
3. An adversary with access to all your output passwords, and each corresponding input, shall not be able to guess your master password any easier than by brute force on your master password and (assuming your master password is pseudorandom) is expected to take time equal to trying 50% of all possible master passwords.
4. An adversary with access to all your output passwords except one, and each corresponding input, shall not be able to guess that other one any easier than by brute force and is expected to take time equal to trying 50% of all possible output passwords. :warning:

Certain specific exception are made to guarantee 4 above:

1. :warning: If a output password is generated for a given **site** and **login** then the equivalent password will apply to another site and login where characters are removed from the right and site and added to the left of login.
   * Example: password for (site=lesspass.com, login=bob) is the same as password for (site=lesspass.co, login=mbob).
2. :warning: The same thing as above but for **login** and **counter** (considering counter as a hexadecimal number).
   - Example: password for (login=bob3, counter=17) is the same as password for (login=bob31, counter=1) (node that 17 is `11` in hexadecimal ).
3. :warning: The same thing for combinations of two things above.
   * Example: password for (site=example.com/bob, login=stevens, counter=17) is the same as password for (site=example.com/, login=bobstevens1, counter=1)
   * Example: password for (site=example.com2, login is empty, counter=1) is the same as password for (site=example.com, login is empty, counter=33)

## Test suite

Every implementation shall use at least this set of test cases to confirm proper functioning.

**Test case 1**

* Master password: `tHis is a g00d! password`
* Site: `lesspass.com`
* Login: `♥`
* Character sets: {`uppercase`,  `lowercase` , `digits` , `symbols`}
* Length: 16
* Counter: 1
* OUTPUT: `%Df0*@\A3o2d~],.`