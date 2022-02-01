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
     "contentType": "{string}", (optional),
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
 "contentType": "{string}"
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
Body içerisinde `id` bekler.

```
body: {
 "workId": "{string}",
 "imageId": "{string}"
}
```

### `getImage` Method
Body içerisinde `workId` ve `imageId` bekler.

#### Request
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
       





