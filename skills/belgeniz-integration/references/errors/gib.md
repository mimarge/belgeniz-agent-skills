# Hatalar — GİB

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### BRANCH_SENDER_CLOSED_AT_GIB

- Başlık: Gönderici etiketi GİB'de kapalı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Şubenin bu belge türünü gönderdiği gönderici birim etiketi GİB kayıtlarında kapalı görünüyor.
- Ne yapmalı: Başka bir gönderici etiketi seçin ya da etiketi GİB'de yeniden açtırın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SEAL_CONSENT_REQUIRED

- Başlık: Mali mühür muvafakati yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İmzasız belge firma adına mali mühürle imzalanacaktı, ancak firmanın mühür muvafakati yok.
- Ne yapmalı: Portaldan mali mühür muvafakatini verin ya da belgeyi kendi imzanızla imzalayıp gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### TENANT_GIB_ACCOUNTS_CLOSED

- Başlık: Firmanın GİB hesapları kapalı
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Firmanın e-Belge hesapları GİB kaydıyla kapatıldığı için belge düzenlenemez ve yanıt verilemez.
- Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/cancel](../api/documents/cancel.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [POST /v1/documents/{id}/resend](../api/documents/resend.md)

### TENANT_GIB_ISSUE_DATE_AFTER_CLOSURE

- Başlık: Belge tarihi hesap kapanışından sonra
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kapanış sürecindeki hesapla yalnız kapanış tarihi ve öncesi tarihli belge düzenlenebilir.
- Ne yapmalı: Belge tarihini gövdedeki `reason` alanında yazan kapanış tarihi ya da öncesi yapın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### NEEDS_RESIGN

- Başlık: Belge düzeltilip yeniden imzalanmalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgenin son zarfı GİB'de belgenin kendisindeki bir hatayla reddedildi; zarfı aynen yeniden göndermek aynı reddi üretir.
- Ne yapmalı: Belgeyi düzeltip yeniden imzalayın ve aynı ETTN ile yeni belge olarak gönderin.
- Dönen uçlar: [POST /v1/documents/{id}/resend](../api/documents/resend.md)

### NOT_CORRECTABLE_GIB

- Başlık: GİB reddi düzeltme gerektirmiyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin son GİB reddi içerik ya da imza hatası değil; belge düzeltmeden yeniden gönderilir ya da hiç gönderilmez.
- Ne yapmalı: Gövdedeki GİB koduna bakın; içerik hatası değilse belgeyi düzeltmeden yeniden gönderin.
- Dönen uçlar: [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md)

### NOT_RESENDABLE_GIB

- Başlık: GİB hata kodu yeniden gönderime kapalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin son zarfının aldığı GİB hata kodu yeniden gönderime izin vermiyor; kod gövdedeki alanda yazar.
- Ne yapmalı: Belgeyi yeniden göndermeyin; ilk zarf hâlâ işlemdeyse sonucunu bekleyin, değilse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/resend](../api/documents/resend.md)
