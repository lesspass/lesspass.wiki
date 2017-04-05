## Options limits

### Password Length

* The minimum length is 5.
* The maximum length is 35, because of the length of the entropy that LessPass consume.

### Password Counter

* The minimum counter is 1.
* The maximum counter is not defined.

### Crypto

Due to a limit fixed by the webcrypto used by the browser, the digest is sha256 and the keylen is equal to 32.

## Default Password Profile

```
defaultPasswordProfile = {
  version: 2,
  lowercase: true,
  numbers: true,
  uppercase: true,
  symbols: true,
  keylen: 32,
  digest: 'sha256',
  length: 16,
  counter: 1,
  iterations: 100000
};
```