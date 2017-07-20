# Introduction
It is preferable to use `Keep-Alive` HTTP connection. If you using this way, your client MUST support `Keep-Alive` header!
Server will return valid `Content-Length` header for all GET responses.

# Authorization
This server use OAuth2 authentication type(Bearer HTTP Authorization type). This means that client MUST provide OAuth2 token with all requests to server resources, except login, with `Authorization` header.
Authorization url is `/api/login`. Parameters are login, password and level(access level). Key will be expired in 1 day after key generation or after server restart.
### Response codes
| Code   |      Meaning      |  Return |
|----------|:-------------:|------:|
| 200 |  KeyPass pair is valid | OAuth2 token |
| 401 |    KeyPass pair is not valid   |   None |
| 400 |    Request is not valid or has invalid acces level   |   None |
| 403 |    Server/client doesn't have access to requested access level   |   None |
### Example
Request:
```GET /login?login=admin&password=test&level=1 HTTP/1.1
Connection: keep-alive
```
Response: 
```HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 16
Content-Type: text/html; charset=UTF-8

AbSDEfLwAlDlSlEl
```

# Access levels
All information has specified Access levels

|  Code | Meaning  | 
|:-:|:-:|
| 1 | Basic information, all members can access it(like login, avatar or some scores) | 
| 2 | Private information, only specific user can access it(like private documents) |  
| 3 | Confidential information, this information MUST BE SECURE AND CLIENT MUST USE SECURED CONNECTION WHILE ACCESSING IT! Token will be valid for an hour! | 