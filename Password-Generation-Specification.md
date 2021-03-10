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