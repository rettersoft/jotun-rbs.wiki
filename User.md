# Works

 ### getWorks

#### Response
```json
{
   "count": "{int}"
   "works": [
      {
          "id": "{string}",
          "images": [
          {"url": "{string}", "tags": "string[]"}
          ]
      }
   ]
}
```


 ### upsertWork

#### Request
Body içerisine beklediği parametreler.

```json
{
  "id": "{string}",
  "customerFirstName": "{string}",
  "customerLastName": "{string}",
  "housingType": "{string}",
  "packageType": "{string}",
  "location": {
     "province": "{string}",
     "district": "{string}"
    },
  "images": [
    {
     "id": "{string}",
     "filename": "{string}",
     "tags": "string[]",
     "contentType": "{string}", (optional) Default: "image/jpeg"
    }
 ]
}
```
#### Response
```json
{
   "id": "{string}",
   "customerFirstName": "{string}",
   "customerLastName": "{string}",
   "housingType": "{string}",
   "packageType": "{string}",
 "location": {
     "province": "{string}",
     "district": "{string}"
    },
 "images": [
    {
     "id": "{string}",
     "filename": "{string}",
     "tags": "string[]",
     "contentType": "{string}"
    }
  ]
}

```

### deleteWork 

#### Request

Body içerisinden `id` bekler.

```json
{
    "id": "{string}"
}
```

 ### addImage

#### Request
Body içerisine beklediği parametreler.
```json
{
 "workId": "{string}",
 "image": "base64",
 "tags": "string[]",
 "contentType": "{string}" (optional) Default: "image/jpeg"
}
```
#### Response
```json
{
   "id": "{string}",
   "customerFirstName": "{string}",
   "customerLastName": "{string}",
   "housingType": "{string}",
   "packageType": "{string}",
 "location": {
     "province": "{string}",
     "district": "{string}"
    },
 "images": [
    {
     "id": "{string}",
     "filename": "{string}",
     "tags": "string[]",
     "contentType": "{string}"
    }
  ]
}
```


### deleteImage

#### Request
Body içerisinden `workId` ve `imageId` bekler.

```json
{
 "workId": "{string}",
 "imageId": "{string}"
}
```

### getImage

#### Request
Body içerisinden `workId` ve `imageId` bekler.
```json
{
 "workId": "{string}",
 "imageId": "{string}"
}
```
#### Response
```json
{
  "statusCode": "200",
  "body": "b64String",
  "headers": {
  "Content-Type": "image.contentType"
  }
}
```
         
# Profile

### profile 

#### Response

```json
{
    "firstName": "{string}",
    "lastName": "{string}",
    "phoneNumber": "{string}",
    "email": "{string}",
    "district": "{string}",
    "province": "{string}",
    "profilePicturePath": "{string}"

}
```

### updateProfile 

#### Request

Body içerisine bu parametreleri bekler.

```json
{
    "firstName": "{string}",
    "lastName": "{string}",
    "phoneNumber": "{string}",
    "email": "{string}", (optional)
    "district": "{string}", (optional)
    "province": "{string}" (optional)
    "profilePicturePath": "{string}" (optional)
}
```

# Addresses

### upsertAddress 

#### Request

Body içerisine bu parametreleri bekler. 

```json
{
    "id": "{string}"
    "alias": "{string}"
    "city": "{string}"
    "district": "{string}"
    "addressText": "{string}"
    "building": "{string}"
    "doorNumber": "{string}"
}
```
### deleteAddress 

#### Request

Body içerisinden `id` parametresi bekler.

```json
{
   "id":"{string}"
}
```

# Paynet

### getPaynetToken 

#### Response

```json
{
   "token":"{string}"
}
```

## addPaynetUserId

#### Request

Body içerisinden `paynetUserId` parametresi bekler.

```json
{
   "paynetUserId":"{string}"
}
```

# Loyalty

### getSpendableLoyaltyPoint 

#### Response

Harcanabilir sadakat puanını ve harcanabilir sadakat puanı'nın tl karşılığını döner.

```json
{
   "spendableLoyaltyPoint":"{number}",
   "spendableTL":"{number}"
}
```

# Settings

### updateSettings 

#### Request
Bildirim ayarı, anahtar kelimeleri {'notifications.email', 'notifications.sms', 'notifications.phoneCall'}
Body içerisinden `key` ve `value` parametresi bekler.
```json
{
   "notifications.email":"{boolean}"
   "notifications.sms":"{boolean}"
   "notifications.phoneCall":"{boolean}"
   "defaultPaymentMethod":"{string}"
   "defaultDeliveryMethod":"{string}"
}
```










