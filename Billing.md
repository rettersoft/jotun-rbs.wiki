# Kullanım

# Metodlar

### setSession
#### Request
body içerisinde `session_id`, `token_id`, `client_redirect_url` bekler.

```json
{
    "session_id": "{string}",
    "token_id": "{string}",
    "client_redirect_url": "{string}",
}
```
#### Response
```json
{
    "": ""
}
```

### finishPayment
Body içerisinde `msisdn` ve `profile` bekler.

```json
{
    "": "{}",
}
```
#### Response
```json
{
    "": ""
}
```