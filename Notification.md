# Kullanım

# Metodlar

### setPushToken
#### Request
Yeni bir cihaz ile girildiğinde oluşturulan Id' yi bu cihaza ekler.
Body içerisinde `title`, `description` bekler.

```json
{
    "title": "{string}",
    "description": "{string}"
}
```

### markAsSeen
#### Request
Alınan `notificationIds` 'lere sahip olan `notificationId`' lerin `seen` ' lerini `true` yapar ve `seenAt` ' lerini `Date.Now()` ' a eşitler.
Body içerisinde `notificationIds`  bekler.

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