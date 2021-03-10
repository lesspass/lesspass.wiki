**Visual fingerprint** (or _visual checksum_) is here to help **detect and correct typos** on the master password.

This repository includes several separate implementations of LessPass. This document aspires to be the reference specification to which all implementations shall conform.

## Example

![fingerprint](https://user-images.githubusercontent.com/1212392/35401094-e6152456-01f8-11e8-946e-a814f55697e3.png)

## Behavior

### Randomness

When you type, icons will change randomly, this is a feature to [prevent information leak](https://github.com/lesspass/lesspass/issues/48) as we used to compute the hash on each new character (this is not the case anymore :). 

### Debounce

The delay you have before getting a new set of icons is due to the _randomness_ issue and the time it takes to compute the real hash.

### Toggling visibility

Revealing the Master password when you click the fingerprint is a feature not a bug. When you have a long passphrase edit it is faster than re-typing the whole thing.

## Emoji selection

(THIS SECTION IS NOT SPECIFIED YET.)