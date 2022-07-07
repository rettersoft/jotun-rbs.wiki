## Hukuki Metinler

Hukuki metinleri servisten almak için **Content** servisi kullanılmalıdır.

Content servisinden instance alındıktan sonra bu servis altında yer alan methodlardan _getContentById_ kullanılmalıdır. Bu servise ihtiyacınız olan contentin idsini vermeniz gerekmektedir.

Örnek request:

{
    "contentId": "user-clarification" // Çekmek istediğiniz content id
}

Content id listesi aşağıdaki gibidir;
* user-clarification // Üye aydınlatma metni 
* merchant-clarification // Bayi aydınlatma metni
* user-agreement // Kullanıcı sözleşmesi
* merchant-agreement // Bayi sözleşmesi
* distance-sales-contract // Mesafeli satış sözleşmesi

