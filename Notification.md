# Kullanım

# Metodlar

### setPushToken
Yeni bir cihaz ile girildiğinde oluşturulan Id' yi bu cihaza ekler.

#### Request
Body içerisinde `title`, `description` bekler.

```json
{
    "title": "{string}",
    "description": "{string}"
}
```

### markAsSeen
Alınan `notificationIds` 'lere sahip olan `notificationId`' lerin `seen` ' lerini `true` yapar ve `seenAt` ' lerini `Date.Now()` ' a eşitler.

#### Request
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
body içerisinde `notificationId`  bekler.

```json
{
   "notificationId": "{string}"
}
```

### removeAll
#### Request
Tüm notificationları siler.
