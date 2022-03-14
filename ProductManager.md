# Kullanım
```ts
    const productObj = await rio.getCloudObject({classId: 'ProductManager'})
    await productObj.call({method: '{method}'})
```


# Metodlar

## upsert

Backoffice' e 0 dan ürün ekler.
body içerisinde eklenen ürünü döndürür.

#### Request

```json
{
    {
        "_createdBy": "{string}",
        "_updatedBy?": "{string}",
        "_createdAt?": "{number}",
        "_updatedAt?": "{number}",
        "id": "{string}",
        "attributes": "Record<string, any>"
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}"
        }[]
        "isEnabled": "{boolean}",
        "_hash": "{string}"
    }
}
```

## listProducts

Bütün mevcut ürünleri listeler.

#### Response

```json
{
    "products": [
        {
            "_createdBy": "{string}",
            "_updatedBy?": "{string}",
            "_createdAt?": "{number}",
            "_updatedAt?": "{number}",
            "id": "{string}",
            "attributes": "Record<string, any>"
            "images": {
                "id": "{string}",
                "tags": "{string[]}",
                "url": "{string}"
            }[]
            "isEnabled": "{boolean}",
            "_hash": "{string}"
        }
    ]
}
```

## TriggerExport

Bütün ürünleri ve attribute' larını içeren indirilebilir excel Url' si oluşturur. Excel'e ait bir id oluşturulur, döndürülür. Id' ye sahip excel State' e kaydedilir.

#### Response

```json
{
   "Export job has been started: ${productExport.id}"
}
```

## getFile

Bütün ürünleri ve attribute' larını locale indirmek için kullanılır. QuerryStringParams ile kullanılır yani get isteği ile çağrılır.

#### Request

```json
{
   // const input = GetFileInput.parse(data.request.queryStringParams)
}
```

#### Response

```json
{
   "message": "{string}",
   "code": "{number}"
}
```
## importProduct

Excel ziplenip string formatına (base 64) çevrilmeli. Exceldeki productlar bu şekilde eklenebilir. Girilen kategoriler önceden eklenmiş olmalı.

#### Request

```json
{
   "content": "{string}"
}
```

#### Response

```json
{
   "message": "Products are upserted"
}
```
## importPrices

Bütün ürünlerin fiyatı formata uygun bir şekilde excel formatından ziplenip string formatına (base 64) çevrilmeli.

#### Request

```json
{
    "content": "{string}"
}
```

#### Response

```json
{
    "message": "Prices are upserted"
}
```
## searchProduct

name attribute' una göre ürünleri array içersinde döndürür. Adına göre filtrelenebilir. Listenecek ürün sayısı girilebilir. Kaçıncı sıradan listelenmeye başlanılacağı girilebilir.

#### Request

```json
{
    "q": "{string}"
    "size": "{number}"
    "from": "{number}"
}
```

#### Response

```json
{
        "results": {
        "id": "{string}",
        "_createdBy": "{string}",
        "_updatedBy": "{string}",
        "_createdAt": "{number}",
        "_updatedAt": "{number}",
        "attributes": "{Record<string, any>}",
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}"
        }[]
        "isEnabled": "{boolean}",
        "hash": "{string}"
    }[]
    "q": "{string}",
    "size": "{number}",
    "from": "{number}",
    "totalCount": "{number}"
}
```
## removeProduct

Girilen id ye sahip ürün kaldırılır. Ürün yoksa uygun hata verilir.

#### Request

```json
{
    "id": "{string}"
}
```

#### Response

```json
{
    "message": "{'Product has been removed!'}"
}
```
## upladImage

Product ve kategorilere eklenebilir. Input üstüneki type' a göre belirlenir. ziplendikten sonra base 64 formatında gönderilmeli.

#### Request

```json
{
    "type": "product" | "category",
    "id": "{string}",
    "tags": "{string[]}",
    "content": "{string}"
}
```

#### Response

```json
{
     "message": "{'Image has been uploaded to ${input.type}'}"
}
```
## removeImage

Kategori ve ya producttan kaldırılabilir girilen type a göre. Bulamazsa hata döner.

#### Request

```json
{
    "type": "product" | "category",
    "id": "{string}",
    "imageId": "{string}"
}
```

#### Response

```json
{
    "message": "{`Image has been removed to ${input.type}`}"
}
```
## getProduct

Verilen girilen Id ye sahip ürün döndürülür.
Diğer fonksiyonlardan farklı olarak queryStringParams ile çağrılır ve ön bellekte tutulur.

#### Request

```json
{
    "id": "{string}"
}
```

#### Response

```json
{
    "id": "{string}",
    "_createdBy": "{string}",
    "_updatedBy": "{string}",
    "_createdAt": "{number}",
    "_updatedAt": "{number}",
    "attributes": "{Record<string, any>}",
    "images": {
        "id": "{string}",
        "tags": "{string[]}",
        "url": "{string}"
    }[]
    "isEnabled": "{boolean}",
    "hash": "{string}"
    "headers": {
      "Content-Type": "application/json",
      "Cache-Control": "max-age=86400",
    }
}
```
## getImage

Girilen Id ye sahip Image döndürülür. Ziplendikten sonra base 64 formatında ister ve ön belleğe tutulur. Resize işlemleri yapılabilir.
Diğer fonksiyonlardan farklı olarak queryStringParams ile çağrılır. 

#### Request

```json
{
    "id": "{string}",
    "width": "{number}",
    "height": "{number}",
    "quality": "{number}",
    "fit": "contain" | "cover" | "fill" | "inside" | "outside"
}
```

#### Response

```json
{
   "{string}" // resized image in base64 format
}
```
## getProductsByColor

Color Id lere göre ürünleri listeler. Color yoksa hata döndürür.

#### Request

```json
{
    "colorId": "{string}"
}
```

#### Response

```json
{
    "_createdBy": "{string}",
    "_updatedBy": "{string}",
    "_createdAt": "{number}",
    "_updatedAt": "{number}",
    "id": "{string}",
    "attributes": "{Record<string, any>"},
    "images?: {
        "id": "{string}",
        "tags": "{string[]}",
        "url": "{string}"
    }[]
    "isEnabled": "{boolean}",
    "_hash": "{string}"
}
```
## getColorList

Bütün colorları listeler.

#### Request

```json
{
    "applicationArea": "E" | "I" | "IE" | "EI"
}
```

#### Response

```json
{
    "message: "{string}"
}
```
## searchColor

Color' ın Id ve name attribute' larına göre arar ve eşleşen listeyi döndürür. Adına göre filtrelenebilir. Listenecek ürün sayısı girilebilir. Kaçıncı sıradan listelenmeye başlanılacağı girilebilir.

#### Request

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}"
}
```

#### Response

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}",
    "results": {
        "id": "{string}",
        "name": "{string}",
        "prices": "Record<string, number>",
        "rgbCode": "{string}",
        "baseCode": "{string}",
        "baseName": "{string}"
    }[]
    "totalCount": "{number}"
}
```

## filterProductsbyCategory

Tanımlı kategorilerden bir tanesini seçtikten sonra ürünler listelenir. Kategori ismine göre filtrelenebilir. Listenecek ürün sayısı girilebilir. Kaçıncı sıradan listelenmeye başlanılacağı girilebilir.

#### Request

```json
{
    "q": "("firca" | "rulo" | "aparatlar" | "kiyafet" | "kap" | "iccephe" | "discephe")[]",
    "size": "{number}",
    "from": "{number}"
}
```

#### Response

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}",
    "results": {
        "_createdBy": "{string}",
        "_updatedBy": "{string}",
        "_createdAt": "{number}",
        "_updatedAt": "{number}",
        "id": "{string}",
        "isEnabled": "{boolean}",
        "_hash": "{string}",
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}"
        }[]
        "attributes": Record<...>,
    }[]
    "totalCount": "{number}"
}
}
```
## getSurfaceList (((????))))

Tanımlı tüm yüzeyleri listeler.

#### Response

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}",
    "results": {
        "_createdBy": "{string}",
        "_updatedBy": "{string}",
        "_createdAt": "{number}",
        "_updatedAt": "{number}",
        "id": "{string}",
        "isEnabled": "{boolean}",
        "_hash": "{string}",
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}"
        }[]
        "attributes": Record<...>,
    }[]
    "totalCount": "{number}"
}
}
```
## filterProductsbySurface

Girdi olarak yüzeyin string formatını ister. Yüzey ismine göre filtrelenebilir. Listenecek ürün sayısı girilebilir. Kaçıncı sıradan listelenmeye başlanılacağı girilebilir.

#### Request

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}"
}
```

#### Response

```json
{
    "q": "{string}",
    "size": "{number}",
    "from": "{number}",
    "results": {
        "_createdBy": "{string}",
        "_updatedBy": "{string}",
        "_createdAt": "{number}",
        "_updatedAt": "{number}",
        "id": "{string}",
        "isEnabled": "{boolean}",
        "_hash": "{string}",
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}"
        }[]
        "attributes": Record<...>,
    }[]
    "totalCount": "{number}"
}
}
```
## getProdoductsbyBenefit

Aynı benefit' lere sahip ürünler listelenir.

#### Response

```json
{
    [
        "_createdBy": "{string}",
        "_updatedBy": "{string}",
        "_createdAt": "{number}",
        "_updatedAt": "{number}",
        "id": "{string}",
        "isEnabled": "{boolean}",
        "_hash": "{string}",
        "images": {
            "id": "{string}",
            "tags": "{string[]}",
            "url": "{string}",
        }[]
        "attributes": Record<...>,
    }[]
    "benefit": "{string}"
    ]
}
```
## ImportColors

Excel ziplenip base 64 formatında girilmeli. Sheet in ismi “Pigments” olmalı.

#### Request

```json
{
     "content": "{string}"
}
```

#### Response

```json
{
    "message": "{`Colors are imported`}"
}
```
## getPrice

Color productId size a göre fiyat listelenir. Tüm ürünlerin fiyatı listelenebilir.

#### Request

```json
{
    "size": "{string}",
    "productId": "{string}",
    "colorId": "{string}"
}
```

#### Response

```json
{
    "basePrice": "{number}",
    "pigmentPrice": "{number}"
}
```