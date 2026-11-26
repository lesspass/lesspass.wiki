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

Do not screen share while using visual fingerprint!

Everybody watching can recover your master password. They just open it the same way and try each letter to guess each letter of your password until the emoji match. For example if see this 🧪🏦💲 it means their master password starts with <kbd>a</kbd>.

If you are pasting in your entire master password (not typing it letter-by-letter) then only 16.4 bits of information is revealed. This makes guessing your password 100,000 times easier (45^3, the entropy space of the emojis) than random guess.

There is a partial mitigation implemented that helps a bit if you type quickly.

## CLI

Visual Fingerprint is also supported in CLI, but not all configuration works. Below we describe the configuration know to work:

Note: 
* visual fingerprint is generated dynamically when you type the master password
* Since `10.3.1`, `--only-fingerprint` flag enable one to generate the fingerprint without generating any password (used when automating the generation of multiple passwords, cf. [#936](https://github.com/lesspass/lesspass/pull/936))


|OS | Terminal app | Multiplexer | Shell | Status | Notes
| --- | --- | --- | --- | --- | --- 
| Ubuntu 23.04 | GNOME Terminal `3.48.0` for GNOME 44 | - | `bash@5.2.15`<br/>`zsh@5.9` | ✅ | -
| Ubuntu 23.04 | Guake `3.9.0` | tmux 3.3a | `fish@3.6.0` | ✅ | -
| Alpine 3.17_alpha20221110 | Guake `3.9.0` | - | `fish@3.6.0` | ✅ | 