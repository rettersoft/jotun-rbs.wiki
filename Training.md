# Kullanım
```ts
    const trainingsObj = await rio.getCloudObject({classId: 'Training'})
    await trainingsObj.call({method: '{method}'})
```

Eğitimler adım adım ilerlenecek şekilde tasarlandı. Eğitim adımlarında `type` değeri `Text` veya `Video` olabilir.

`Text` ise `title` ve `body`, `Video` ise `url` alani gelir.

# Metodlar

## getTrainings

Giriş yapmış kullanıcıya göre eğitim listesini döner.

```ts
    const res = await trainingsObj.call({ method: 'getTrainings' })
    const trainings = res.body.items
```

Eğitimlerde kullanıcının durumu `status` alanindan gelir. Tipleri aşağıdaki gibidir.

```ts
enum TrainingStatus {
    NotStarted = "notStarted", // Henüz başlanmadı
    Ongoing = "ongoing", // Eğitim Devam ediyor
    Completed = "completed", // Tamamlandı
    NeedToTakeExam = "needToTakeExam", // Sınava girmeniz gerek
    NeedToRetakeExam = "needToRetakeExam", // Sınavı tekrarlaman gerek
}
```

### Response

```json
{
    "counts": {
        "notStarted": "{number}",
        "ongoing": "{number}",
        "completed": "{number}",
        "needToTakeExam": "{number}",
        "needToRetakeExam": "{number}",
    },
    "items": [
        {
            "id": "{string}",
            "status": TrainingStatus,
            "title": "{string}",
            "description": "{string}",
            "shortDescription": "{string}",
            "points": "{string}",
            "duration": "{string}",
            "documents": ["{string}", "{string}"],
        }
    ]
}
```

## startTraining

Eğitime başlamak için çağrılması gerekir. Eğitim durumu `NotStarted` ise çağırılması gerekiyor.

```ts
    const res = await trainingsObj.call({
        method: 'startTraining',
        body: {
            id: "{string}"
        }
    })

    const step = res.body
```

```json
    {
        "step": 1,
        "hasNextStep": "{boolean}",
        "status": TrainingStatus,
        "data": {
            "type": "Text",
            "title": "{string}",
            "body": "{string}",
        }
    }
```

veya

```json
    {
        "step": 1,
        "hasNextStep": "{boolean}",
        "status": TrainingStatus,
        "data": {
            "type": "Video",
            "url": "{string}",
        }
    }
```

## nextStep
 
Eğitim durumu `Ongoing` ise çağırılması gerekiyor. Dönen değer `start` metodu ile aynıdır.

```ts
    const res = await trainingsObj.call({
        method: 'nextStep',
        body: {
            id: "{string}"
        }
    })
```  

## startExam
 
Eğitim durumu `NeedToTakeExam` veya `NeedToRetakeExam` ise çağırılması gerekiyor. 

```ts
    const res = await trainingsObj.call({
        method: 'startExam',
        body: {
            id: "{string}"
        }
    })
```
