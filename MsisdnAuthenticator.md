# Kullanım

MsisdnAuthenticator class'ı için instance alınırken initial payload olarak `msisdn` gönderilmesi gerekmektedir.

```json
{
    "msisdn": "905443332211"
}
```

Instance aldıktan sonra metod çağrıları yapılabilir.

# Metodlar

### sendOtp
Body içerisinden `captcha` bekler.

```json
{
    "captcha": "{string}"
}
```

#### Response
`too_soon_for_another_otp`
Yeni otp gönderebilmek için zaman geçmesi gerektiğini belirtir.
```json
{
    "message": "too_soon_for_another_otp"
}
```

`otp_sent`
OTP gönderilmiştir. validateOtp metodu çağırılabilir.
```json
{
    "message": "otp_sent"
}
```

### validateOtp
Body içerisinden  `captcha` ve `otp` bekler.

```json
{
    "captcha": "{string}",
    "otp": "{string}"
}
```

#### Response
`incorrect_otp`
Yanlış otp girilmiş. validateOtp tekrar çağırılabilir.
```json
{
    "message": "incorrect_otp"
}
```


`try_again_later`
Hatalı deneme sayısına ulaşılmıştır. sendOtp'nin tekrar çağırılması gerekir.
```json
{
    "message": "try_again_later"
}
```

`signup_required`
Kayıtlı olmayan kullanıcı. Kayıt olması gerekiyor. `signupToken` ile `signUp` metodu çağırılmalı.
```json
{
    "message": "signup_required",
    "signupToken": "{string}"
}
```

`auth_success`
Kayıtlı kullanıcı, giriş yapabilir. SDK üzerinden authenticateWithCustomToken çağırılmalı.
```json
{
    "message": "auth_success",
    "status: "pending" | "approved" | "rejected",
    "customToken": "{string}"
}
```


### signup
Body içerisinden `signupToken`, [`profile`](https://github.com/rettersoft/jotun-rbs/blob/main/react-native-example/src/providers/auth.tsx#L7) ve [`terms`](https://github.com/rettersoft/jotun-rbs/blob/main/react-native-example/src/providers/auth.tsx#L20) bekler.

```json
{
    "signupToken": "{string}",
    "profile": "{object}",
    "terms": "{object}",
}
```

#### Response
`signup_complete`
Kullanıcı kayıt edilmiştir, giriş yapabilir. SDK üzerinden authenticateWithCustomToken çağırılmalı.
```json
{
    "message": "signup_complete",
    "status: "pending" | "approved" | "rejected",
    "customToken": "{string}"
}
```