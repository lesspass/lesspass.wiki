Open a terminal:

1. Get a valid jwt:

```
$ curl -X POST -H "Content-Type: application/json" -d '{"email":"","password":""}' https://lesspass.com/api/tokens/auth/
{"token":"YOUR_TOKEN"}
```

2. Save your password profiles with YOUR_TOKEN

```
$ curl -H "Authorization: JWT YOUR_TOKEN" https://lesspass.com/api/passwords/ > profiles.json
```