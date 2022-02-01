# Works

 ### getWorks
Body içerisine bir parametre beklemez.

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
  "statusCode": 200,
  "body": "{ work }"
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
  "statusCode": 200,
  "body": "{ work }"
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
       
# Triggers

### changeStatus 

#### Request

Body içerisinden `id` bekler.

```json
{
    "id": "{string}"
}
```

       
# Profile

### profile 

#### Response

Body içerisine bir parametre beklemez.

```json
{
    "body": "{ profile }"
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
}
```

# Addresses

### upsertAddress 

#### Request

Body içerisinden `id` ve `addressData` parametrelerini bekler.

```json
{
   "id":"{string}",
   "addressData":"{object}"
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






