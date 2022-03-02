# Kullanım

Instance aldıktan sonra metod çağrıları yapılabilir.

# Metodlar

### addUser
Body içerisinde `msisdn` ve `profile` bekler.

```json
{
    "msisdn": "{string}",
    "profile": {
       "firstName": "{string}",
       "lastName": "{string}",
       "phoneNumber": "{string}",
       "email": "{string}",
       "district": "{string}",
       "province": "{string}"
   }
}
```
#### Response
```json
{
    "message": "success"
}
```

### updateUser
Body içerisinde `msisdn` ve `profile` bekler.

```json
{
    "msisdn": "{string}",
    "profile": {
       "firstName": "{string}",
       "lastName": "{string}",
       "phoneNumber": "{string}",
       "email": "{string}",
       "district": "{string}",
       "province": "{string}"
    }
}
```
#### Response
```json
{
    "message": "success"
}
```
# Promotion

### addPromotion
Body içerisinde `asd` bekler.

```json
{
    "promotionName": "{string}"
    "promotionDescription": "{string}"
    "promotionType": "enum": [
        "SALE",
        "SPECIAL_DATE"
      ]
    "condition": {
      "properties": {
        "qty": "{number}",
        "pack": "{number}",
        "productId": "{string}",
        "liter": "{number}",
      }
    }
    "gift": {
      "properties": {
        "jotunPoint": "{number}",
        "productId": "{string}",
        "discount": "{number}",
      }
    }
    "startDate":"{number}",
    "finishDate":"{number}"
}
```
#### Response
```json
{
    "message": "success"
}
```

### deletePromotion
Body içerisinde `asd` bekler.

```json
{
    "msisdn": "{string}"
}
```
#### Response
```json
{
    "message": "success"
}
```