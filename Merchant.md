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
    "promotionType": "{"SALE" OR "SPECIAL_DATE"}"
    "condition",
    "gift",
    "startDate",
    "finishDate"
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