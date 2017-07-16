# Introduction
It is preferable to use `Keep-Alive` HTTP connection. If you using this way, your client MUST support `Keep-Alive` header!
Server will return valid `Content-Length` header for all GET responses.

# Authorization
This server use OAuth2 authentication type(Bearer HTTP Authorization type). This means that client MUST provide OAuth2 token with all requests to server resources, except login, with `Authorization` header.
Authorization url is `/login`. Parameters are login and password. Key will be expired in 1 day after key generation or after server restart.
### Response codes
| Code   |      Meaning      |  Return |
|----------|:-------------:|------:|
| 200 |  KeyPass pair is valid | OAuth2 token |
| 403 |    KeyPass pair is not valid   |   None |
### Example
Request:
```GET /login?login=admin&password=test HTTP/1.1
Connection: keep-alive
```
Response: 
```HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 16
Content-Type: text/html; charset=UTF-8

AbSDEfLwAlDlSlEl
```