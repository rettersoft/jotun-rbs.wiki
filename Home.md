## Hukuki Metinler

Hukuki metinleri servisten almak için **Content** servisi kullanılmalıdır.

Content servisinden instance alındıktan sonra bu servis altında yer alan methodlardan _getContentById_ kullanılmalıdır. Bu servise ihtiyacınız olan contentin idsini vermeniz gerekmektedir.

Atılan istekler GET istegi olmalıdır ve 300 saniye cache süresi vardır.

Örnek request:

{
    "contentId": "user-clarification"
}

Content id listesi aşağıdaki gibidir;
* user-clarification // Üye aydınlatma metni 
* merchant-clarification // Bayi aydınlatma metni
* user-agreement // Kullanıcı sözleşmesi
* merchant-agreement // Bayi sözleşmesi
* distance-sales-contract // Mesafeli satış sözleşmesi

