# Kullanım
```ts
    const appObj = await rio.getCloudObject({classId: 'App'})
    const res = await appObj.call({method: 'getMerchants'})
    const merchants = res.body.items
```


# Metodlar

## getMerchants

Tüm bayilerin listesini verir.

### Response

```json
{
    "items": [
        {
            "id": string,
            "merchantName": string,
            "address": {
                "city": string,
                "district": string
            },
            "MerchantPhonenumber": string,
            "fullName": string,
            "phonenumber": string
        }
    ],
    "merchantId": "{string}"
}
```
