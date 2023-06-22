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

## :bomb: Security concern

There are 45 potential emojis and 3 are chosen. This makes a space of up to 16.4 bits.

If the visual fingerprint is exposed (possibly during screen recording) this will expose over 16 bits of your entropy from your master password.

Furthermore, if you are entering your password interactively (e.g. typing) and you take longer than the debounce (currently 0.5 seconds) to type it then you will have exposed over 16 bits of entropy on the reduced amount of your password in addition to the 16 bits at the end. (This is 32 bits of entropy leaked per second.)

To illustrate, if

* if your password was 12 words long and using the same type of password used for a Bitcoin wallet (total entropy 132 bits)
* an attacker watched you with on screen recording
* the attacker used a commercially available BITMAIN AntMiner S17e (64Th/s) machine (divided by 1 iterations [not using PBKDF2] is 2^45 guesses per second)
* you type less than 2 words per second (2 words in BIP-39 is 22 bits of entropy)

then your attacker can crack your master password in realtime. 

**Fun fact: if you type at less than 3 words per second, then the attacker can crack your password and take all your cryptocurrency before you finish typing your master password.**

## CLI

Visual Fingerprint is also supported, but not all configuration works. Below we describe the configuration know to work:
Note: visual fingerprint is generated when you type the master password. Thus, if you set `LESSPASS_MASTER_PASSWORD` variable, you won't be asked for it your password will be printed directly.

|OS | Terminal app | Multiplexer | Shell | Status | Notes
| --- | --- | --- | --- | --- | --- 
| Ubuntu 23.04 | GNOME Terminal `3.48.0` for GNOME 44 | - | `bash` `5.2.15`<br/>`zsh` `5.9` | ✅ | -
| Ubuntu 23.04 | Guake `3.9.0` | tmux 3.3a | `fish` `3.6.0` | ✅ | -
| Alpine 3.17_alpha20221110 | Guake `3.9.0` | - | `fish` `3.6.0` | ✅ | 