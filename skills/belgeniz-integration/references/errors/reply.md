# Hatalar — Ticari yanıt

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### DESPATCH_ISSUEDATE_MISSING

- Başlık: İrsaliyenin düzenlenme tarihi yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Yanıtlanan gelen e-İrsaliyenin kaydında düzenlenme tarihi olmadığı için irsaliye yanıtı üretilemez.
- Ne yapmalı: Destekle iletişime geçin; belge kaydının onarılması gerekir.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### EMPTY_REJECT_REASON

- Başlık: Ret gerekçesi eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Ret yanıtında `reason` alanı yok, boş ya da yalnız boşluktan oluşuyor.
- Ne yapmalı: Ret gerekçesini `reason` alanına yazın.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### INVALID_DELIVERY_DATE

- Başlık: Teslim tarihi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `deliveryDate` alanı YYYY-AA-GG biçiminde geçerli bir takvim günü değil.
- Ne yapmalı: Teslim tarihini YYYY-AA-GG biçiminde gönderin ya da alanı hiç göndermeyin.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### INVALID_MODE

- Başlık: Yanıt kipi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `mode` alanı yok ya da tümünü kabul, tümünü ret veya kısmi yanıt kiplerinden biri değil.
- Ne yapmalı: `mode` alanına accept_all, reject_all ya da partial değerlerinden birini yazın.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### LINE_MISMATCH

- Başlık: Yanıt kalemleri belgeyle eşleşmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Yanıttaki kalem listesi kiple ya da irsaliyenin kalemleriyle uyuşmuyor: kısmi yanıtta her irsaliye kalemine tam bir yanıt gerekir, diğer kiplerde kalem listesi gönderilmez.
- Ne yapmalı: Kısmi yanıtta irsaliyedeki her kalem için kalem kimliğiyle tek bir satır gönderin; diğer kiplerde `lines` alanını kaldırın.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### NOT_ELIGIBLE

- Başlık: Belge gelen e-İrsaliye değil
- HTTP: 400, 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İrsaliye yanıtı yalnız gelen e-İrsaliyelere verilebilir ve iptal edilebilir.
- Ne yapmalı: İşlemi yalnız gelen e-İrsaliyelerde kullanın.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md)

### QUANTITY_MISMATCH

- Başlık: Kalem miktarları tutmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bir kalemde miktarlar sonlu ve sıfır ya da pozitif değil, ya da teslim alınan, reddedilen ve eksik miktarların toplamı sevk edilen miktara eşit değil.
- Ne yapmalı: Her kalemde teslim alınan, reddedilen ve eksik miktarların toplamını sevk miktarına eşitleyin; fazla gelen miktarı ayrı alanda yazın.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### REPLY_SCHEMA_INVALID

- Başlık: Üretilen yanıt doğrulanamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge için üretilen uygulama yanıtı XSD ya da şematron doğrulamasından geçmedi.
- Ne yapmalı: Destekle iletişime geçin; yanıtlanan belgenin verisinin incelenmesi gerekir.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### SOURCE_ALIAS_MISSING

- Başlık: Belgenin zarf etiketleri eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Yanıtlanan belgenin zarf bağı ya da zarftaki etiketler eksik olduğu için yanıt zarfı kurulamıyor.
- Ne yapmalı: Destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### REPLY_NOT_FOUND

- Başlık: Yanıt belgesi bulunamadı
- HTTP: 404
- Gövde alanı: `error`
- Yeniden deneme: Hayır
- Ne oldu: Verilen yanıt kimliği bu belgeye ait saklı yanıt belgelerinden biri değil.
- Ne yapmalı: Yanıt kimliğini belgenin yanıt belgeleri listesinden alın.
- Dönen uçlar: [GET /v1/documents/{id}/replies/{uuid}/export](../api/documents/reply-export.md)

### ACTUAL_DESPATCH_UNKNOWN

- Başlık: İrsaliyenin fiili sevk zamanı bilinmiyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin tamamını reddeden yanıt yalnız malın fiili sevkinden önce geçerlidir; irsaliyede fiili sevk zamanı okunamadığı için ret gönderilmedi.
- Ne yapmalı: Belgenin tamamını reddetmek yerine kısmi kabul ya da ret yanıtı verin.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md)

### ALREADY_REPLIED

- Başlık: Belge zaten yanıtlandı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgeye daha önce ticari yanıt verildiği için ikinci bir yanıt gönderilemez.
- Ne yapmalı: Belgenin yanıt durumunu okuyun; aynı belge için yeni yanıt göndermeyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### DOCUMENT_NOT_SETTLED

- Başlık: Belge henüz yanıtlanabilir durumda değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge GİB'de uçtan uca tamamlanıp "Kutuda" durumuna geçmediği için yanıtlanamaz.
- Ne yapmalı: Belge "Kutuda" durumuna geçince isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### NEEDS_NEW_REPLY

- Başlık: Yanıt yeniden gönderilemez, yeni yanıt gerekir
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Son yanıt zarfı GİB'de belgenin kendisindeki bir hatayla (şema, kural ya da imza) reddedildi; aynı yanıtı yeniden göndermek sonucu değiştirmez.
- Ne yapmalı: Belge için yeni bir yanıt oluşturun; belge yeniden yanıt bekler durumdadır.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### NOT_COMMERCIAL

- Başlık: Belge gelen ticari fatura değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Ticari yanıt yalnız gelen ve senaryosu ticari fatura olan belgelere verilebilir.
- Ne yapmalı: İşlemi yalnız gelen ticari faturalarda kullanın.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### NOTHING_TO_RESEND

- Başlık: Yeniden gönderilecek başarısız yanıt yok
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin en son yanıt zarfı GİB'de başarısız olmamış ya da belgenin hiç yanıt zarfı yok.
- Ne yapmalı: Yanıtın durumunu belgenin yanıtlar listesinden denetleyin; yalnız başarısız yanıt yeniden gönderilir.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### REJECT_AFTER_ACTUAL_DESPATCH

- Başlık: Fiili sevkten sonra tam ret yapılamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Malın fiili sevki gerçekleşmiş; fiili sevkten sonra belgenin tamamını reddeden yanıt hükümsüz olduğu için gönderilmedi.
- Ne yapmalı: Kısmi kabul ya da ret yanıtı verin; belgenin tamamı hatalıysa malı taşıyan taraf yeni bir e-İrsaliye düzenlemelidir.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md)

### REPLY_IN_PROGRESS

- Başlık: Belgede süren bir yanıt var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge için başlatılmış bir ticari yanıt zaten sürüyor ya da eşzamanlı başka bir istek önce davrandı.
- Ne yapmalı: Belgenin yanıt durumunu okuyun; açık yanıtı geri almak için yanıt iptal ucunu kullanın.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### REPLY_NOT_IN_PROGRESS

- Başlık: İptal edilecek açık yanıt yok
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgede süren bir ticari yanıt olmadığı için iptal edilecek bir şey yok.
- Ne yapmalı: Belgenin yanıt durumunu okuyun; yanıt tamamlanmışsa iptal gerekmez.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md)

### REPLY_WINDOW_EXPIRED

- Başlık: Yanıt süresi doldu
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Ticari faturaya yanıt için tanınan 8 günlük süre doldu.
- Ne yapmalı: Bu belgeye artık yanıt göndermeyin; gerekiyorsa karşı tarafla doğrudan iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### REPLY_WORKFLOW_NOT_FOUND

- Başlık: Süren yanıt işlemi bulunamadı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgede süren bir ticari yanıt görünüyor, ancak ilgili yanıt işlemi bulunamadı ya da kapanmış.
- Ne yapmalı: Destekle iletişime geçin; belge durumunun onarılması gerekir.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md)

### RESEND_BLOCKED

- Başlık: GİB hata kodu yeniden gönderime kapalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Son yanıt zarfının aldığı GİB hata kodu, aynı yanıtın yeniden gönderilmesine izin vermiyor; kod gövdedeki alanda yazar.
- Ne yapmalı: Yanıtı yeniden göndermeyin; GİB kodunun anlamına göre karşı tarafla ya da destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### RETURN_INVOICE_NOT_REPLYABLE

- Başlık: İade faturası yanıtlanamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Fatura iade grubu tiplerinden birinde olduğu için ticari yanıt verilemez.
- Ne yapmalı: İade faturalarına ticari yanıt göndermeyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### SIGNED_REPLY_MISSING

- Başlık: Yeniden gönderilecek imzalı yanıt bulunamadı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Başarısız yanıtın imzalı kopyası saklı belgeler arasında bulunamadığı için aynı yanıt yeniden gönderilemez.
- Ne yapmalı: Belge için yeni bir yanıt oluşturun.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### SIGNED_REPLY_UNREADABLE

- Başlık: Saklı imzalı yanıt okunamadı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Başarısız yanıtın saklı imzalı kopyası okunamadı ya da belgenin kayıtlarıyla uyuşmuyor.
- Ne yapmalı: Belge için yeni bir yanıt oluşturun.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md)

### WINDOW_EXPIRED

- Başlık: İrsaliye yanıt süresi doldu
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Gelen e-İrsaliyeye yanıt verme süresi geçtiği için yanıt verilemez.
- Ne yapmalı: Süresi geçmiş irsaliyeyle ilgili karşı tarafla doğrudan iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md)
