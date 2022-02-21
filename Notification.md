# Kullanım

# Metodlar

### setPushToken
#### Request
Yeni bir cihaz ile girildiğinde oluşturulan Id' yi bu cihaza ekler.
body içerisinde `title`, `description` bekler.

```json
{
    "title": "{string}",
    "description": "{string}"
}
```

### markAsSeen
#### Request
body içerisinde `notificationIds`  bekler.

```json
{
    "notificationIds": "{string}"
}
```

### removeOne
#### Request
body içerisinde `notificationId`  bekler.

```json
{
    "notificationId": "{string}"
}
```

### removeOne
#### Request

```json

```