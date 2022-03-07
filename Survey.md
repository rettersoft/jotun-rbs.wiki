# Kullanım
```ts
    const surveyObj = await rio.getCloudObject({classId: 'Survey'})
    await surveyObj.call({method: '{method}'})
```


# Metodlar

## getSurveys

Giriş yapmış kullanıcının tamamlamadığı, aktif anket listesini döndürür.

`questions` içerisinde dizi şeklinde ankette sorulan sorular döner.

`type` alanı çoktan seçmeli mi yoksa kullanıcıdan metin girilmesini istediğini mi belirtir.

Eğer soru çoktan seçmeli ise `answers` içerisinde dizi olarak olabilecek cevaplar gelir. Kullanıcının seçtiği cevabın index değeri gönderilmelidir.

```ts
    const res = await surveyObj.call({method: 'getSurveys'})
    const surveys = res.body.items
```

```json
{
    "items": [
        {
            "id": "{string}",
            "title": "{string}",
            "description": "{string}",
            "questions": [
                {
                    "type": "multipleChoice" | "text",
                    "question": "{string}",
                    "answers": [
                        "{string}", "{string}"
                    ]
                }
            ]
        }
    ]
}
```

## submitSurvey

Kullanıcının cevaplarını göndermek için kullanılır.


```ts
    const res = await surveyObj.call({
        method: 'submitSurvey',
        body: {
            "{indexOfQuestion}": "{indexOfAnswer}",
            "{indexOfQuestion2}": "{indexOfAnswer}",
            ...
        }
    })
```
