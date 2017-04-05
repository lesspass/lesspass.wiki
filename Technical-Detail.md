## Limits to the options

### Password Length

The minimum length is 5.<br>
The maximum length is 35, because of the length of the entropy that LessPass consume.

### Password Counter

The minimum counter is 1.<br>
The maximum counter is not defined.

### Crypto

Due to a limit fixed by the webcrypto used by the browser, the digest is sha256 and the keylen is equal to 32.

## Default Option Password

See for more informations: https://github.com/lesspass/core/blob/master/src/lesspass.js#L30-L41

For the v2, by default, lowercase, uppercase, numbers, and symbols are set at true.<br>
The length of the password is set at 16, with a counter of 1.<br>
The keylen is 32 (see above), digest is sha256 and there are 100000 iterations!