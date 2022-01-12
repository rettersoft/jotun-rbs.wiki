# Works

## `getWorks` Method
Herhangi parametre almiyor.

Response
```
{
   count: int
   works: [
      {
          id: string,
          images: [
          {url: string, tags: string[]}
          ]
      }
   ]
}
```


### `upsertWork` Method

Request
```
body: {
 id: string,
 createdAt: number,
 customerFirstName: string,
 customerLastName: string,
 housingType: string,
 packageType: string,
 location: {
     province: string,
     district: string
    },
 images: [
    {
     id: string,
     filename: string,
     tags: string[],
     contentType: string, (optional),
     createdAt: number,
    }
 ]
}
```
Response
```
{
  statusCode: 200,
  body: { work }
}
```

### `deleteWork` Method

Request
```
body: {
 id: string
}
```


