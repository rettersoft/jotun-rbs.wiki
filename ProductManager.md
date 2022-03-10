# Kullanım
```ts
    const surveyObj = await rio.getCloudObject({classId: 'ProductManager'})
    await surveyObj.call({method: '{method}'})
```


# Metodlar

## upsert

Backoffice' e 0 dan ürün ekler.
body içerisinde eklenen ürünü döndürür.

#### Request

```json
{
   "id": "{string}",
   "name": "{string}",
   #type: "["string", "number", "boolean", "array", "enum", "record"]",
   #default: "z.any().optional()", //optional
   "isRequired": "{boolean}" //default: false,
   "isLocalized": "{boolean}" // default: false,
   #options: z.string().array().optional(), // Possible Values
   "listing": "{boolean}" //default(false)
}
```
