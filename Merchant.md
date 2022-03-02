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
#### Request
```json
{
    "promotionName": "{string}"
    "promotionDescription": "{string}"
    "promotionType": "enum": [
        "SALE",
        "SPECIAL_DATE"
      ]
    "condition": {
        "qty": "{number}",
        "pack": "{number}",
        "productId": "{string}",
        "liter": "{number}",
    }
    "gift": {
        "jotunPoint": "{number}",
        "productId": "{string}",
        "discount": "{number}",
    }
    "startDate": "{number}",
    "finishDate": "{number}"
}
```
#### Response
```json
{
    "orders": "[promotions]"
}
```

### deletePromotion
Body içerisinde `promotionId` ve `permanentlyDeleted` bekler.
#### Request
```json
{
    "promotionId": "{string}",
    "permanentlyDeleted": "{string}"
}
```
#### Response
```json
{
    "promotion": "{object}"
}
```