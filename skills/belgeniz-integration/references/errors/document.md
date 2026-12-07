# Hatalar — Belge

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### DOCUMENT_RATE_MISSING

- Başlık: Belgenin kuru yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem birimi belgenin biriminden farklı, ancak belgede bağ tutarını çevirecek kur yok; işlem kaydedilmedi.
- Ne yapmalı: Gövdedeki `document_id` belgesini istekten çıkarın ya da işlemi belgenin biriminde kaydedin.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### INVALID_DIRECTION

- Başlık: Belgelerin yönü bağa uymuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İrsaliye bağında iki belge aynı yönde (ikisi de giden ya da ikisi de gelen), iade bağında ise zıt yönlerde olmalıdır.
- Ne yapmalı: Bağlanacak belgeyi yön kuralına uyan belgelerden seçin.
- Dönen uçlar: [POST /v1/documents/{id}/despatch-links](../api/documents/link-despatch.md), [POST /v1/documents/{id}/return-links](../api/documents/link-return.md)

### INVALID_TYPE

- Başlık: Belge türü bağa uymuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İrsaliye bağının bir ucu e-İrsaliye, öbür ucu fatura (e-Fatura ya da e-Arşiv) olmalıdır.
- Ne yapmalı: Bağlanacak belgeleri bu türlerden seçin.
- Dönen uçlar: [POST /v1/documents/{id}/despatch-links](../api/documents/link-despatch.md)

### DOCUMENT_NOT_FOUND

- Başlık: Belge bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: Verilen kimlikle erişilebilir bir belge yok ya da kimlik bozuk.
- Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin.
- Dönen uçlar: 28 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### NOT_FOUND

- Başlık: Kayıt bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: Kayıt yok ya da anahtarın bu kaydı görme izni yok.
- Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun.
- Dönen uçlar: 88 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### ALREADY_CANCELLED

- Başlık: Belge zaten iptal edilmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge daha önce iptal edildiği için yeniden iptal edilemez.
- Ne yapmalı: Belgenin durumunu belge ayrıntısından denetleyin; ek işlem gerekmez.
- Dönen uçlar: [POST /v1/documents/{id}/cancel](../api/documents/cancel.md)

### ALREADY_DELIVERED

- Başlık: Belge alıcıya teslim edildi
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge alıcıya teslim edildiği için yeniden gönderilemez.
- Ne yapmalı: Yeniden göndermeyin; belge teslim süreci tamamlandı.
- Dönen uçlar: [POST /v1/documents/{id}/resend](../api/documents/resend.md)

### DOCUMENT_NOT_PAYABLE

- Başlık: Belgeye ödeme bağlanamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağlanmak istenen belgelerden en az biri ödeme alabilecek durumda değil (ör. reddedilmiş ya da iptal edilmiş); işlem kaydedilmedi.
- Ne yapmalı: Gövdedeki `blocked[]` listesindeki belgeleri istekten çıkarın ya da belgenin durumunu düzeltip yineleyin.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### DOCUMENT_NOT_SIGNED

- Başlık: Belgenin imzalı XML'i yok
- HTTP: 409
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: İmzalı XML istendi, ancak belgenin imzası tamamlanmadan süreç sona erdi; imzasız XML verilmez.
- Ne yapmalı: Belgenin durumunu portalda denetleyin; imzalı XML şartı olmadan indirmek için bu şartı kaldırın.
- Dönen uçlar: [GET /v1/documents/{id}/export](../api/documents/export.md), [POST /v1/shares](../api/shares/create.md)

### DOCUMENT_NOT_SIGNED_YET

- Başlık: Belgenin imzası sürüyor
- HTTP: 409
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İmzalı XML istendi, ancak belge henüz numaralama ya da imza aşamasında.
- Ne yapmalı: Belgenin imzası tamamlanınca isteği yineleyin.
- Dönen uçlar: [GET /v1/documents/{id}/export](../api/documents/export.md)

### DOCUMENT_SUPERSEDED

- Başlık: Belgenin daha yeni bir kaydı var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aynı ETTN ile oluşturulmuş daha yeni ya da etkin bir kayıt bu kaydın yerini aldı; işlem eski kayıt üzerinden yapılamaz.
- Ne yapmalı: İşlemi yeni kayıt üzerinden yapın; kimliği görünüyorsa gövdedeki `supersededBy` alanında yazar.
- Dönen uçlar: [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md), [POST /v1/documents/{id}/resend](../api/documents/resend.md)

### LINK_DOCUMENTS_BLOCKED

- Başlık: Belgeler bağlantıyla paylaşılamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen belgelerden en az biri bağlantıyla paylaşılabilir durumda değil (saklı kaynağı yok ya da iptal edilmiş).
- Ne yapmalı: Gövdedeki `documents` listesindeki belgeleri çıkarıp isteği yineleyin.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md)

### LOCKED

- Başlık: Kayıt kilitli
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge ya da taslak bir kullanıcı tarafından kilitlenmiş; kilit açılmadan değiştirilemez.
- Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/cancel](../api/documents/cancel.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [POST /v1/documents/{id}/resend](../api/documents/resend.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md), [DELETE /v1/edocuments/drafts/{id}](../api/drafts/delete.md), [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md), [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### NO_SOURCE

- Başlık: Belgenin saklı XML'i yok
- HTTP: 409
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: Belge kaydı var, ancak saklanmış bir XML'i olmadığı için dışa aktarılacak ya da paylaşıma eklenecek kaynak yok.
- Ne yapmalı: Belgenin durumunu denetleyin; gönderimi tamamlanmamış belgenin XML'i henüz saklanmamış olabilir.
- Dönen uçlar: [GET /v1/documents/{id}/export](../api/documents/export.md), [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md), [POST /v1/shares](../api/shares/create.md)

### NOT_CANCELLABLE

- Başlık: Belge bu durumda iptal edilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin türü, yönü ya da durumu iptale uygun değil; gövdedeki açıklama belgenin türünü, yönünü ve durumunu yazar.
- Ne yapmalı: İptali yalnız uç belgesinde sayılan belge türü ve durumlarında kullanın.
- Dönen uçlar: [POST /v1/documents/{id}/cancel](../api/documents/cancel.md)

### NOT_CORRECTABLE

- Başlık: Belge düzeltilerek yeniden gönderilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge giden bir e-Fatura ya da e-İrsaliye değil veya gönderimi başarısız durumda değil.
- Ne yapmalı: Düzeltmeyi yalnız gönderimi başarısız olmuş giden e-Fatura ve e-İrsaliye için isteyin.
- Dönen uçlar: [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md)

### NOT_FROM_DRAFT

- Başlık: Belge portal taslağından oluşturulmamış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge bir portal taslağından doğmadığı için düzeltme taslağı açılamaz.
- Ne yapmalı: Belgeyi gönderdiğiniz sistemde düzeltip aynı ETTN ile yeniden gönderin.
- Dönen uçlar: [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md)

### NOT_RESENDABLE

- Başlık: Yeniden gönderilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belgenin ya da yanıtın durumu yeniden gönderime uygun değil; ayrıntı gövdedeki açıklamada ve uç notunda yazar.
- Ne yapmalı: Belgenin durumunu denetleyin; yanıtta yeni bir yanıt oluşturun.
- Dönen uçlar: [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [POST /v1/documents/{id}/resend](../api/documents/resend.md), [POST /v1/shares/resend](../api/shares/resend.md)

### OUTBOUND_LINK_IMMUTABLE

- Başlık: Giden faturanın irsaliye bağı kaldırılamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Bağ, kesilen giden faturanın kendi içinde beyan ettiği irsaliyeyi gösteriyor; bu bağ elle kaldırılamaz.
- Ne yapmalı: Bağı kaldırmayın. Fatura iptal olur ya da gönderilemezse bağ kendiliğinden düşer ve irsaliye yeniden faturalanabilir.
- Dönen uçlar: [DELETE /v1/documents/{id}/despatch-links/{otherId}](../api/documents/unlink-despatch.md)

### SEND_IN_PROGRESS

- Başlık: Belgenin gönderimi sürüyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Belge şu an gönderiliyor ya da gönderimi zaten sürüyor; yeniden gönderim yalnız başarısız gönderimde açılır.
- Ne yapmalı: Gönderimin sonucunu bekleyin; belge başarısız olursa yeniden gönderin.
- Dönen uçlar: [POST /v1/documents/{id}/resend](../api/documents/resend.md)

### SHARE_NOT_ALLOWED

- Başlık: Konu paylaşılamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Paylaşım konusu bu kanalda paylaşılabilir durumda değil (ör. iptal edilmiş belge).
- Ne yapmalı: Konunun durumunu denetleyin; paylaşılabilir bir konuyla isteği yineleyin.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md), [POST /v1/shares/resend](../api/shares/resend.md)

### EXPORT_PDF_FAILED

- Başlık: PDF üretilemedi
- HTTP: 502
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: Belge görüntüsünden PDF üretimi hatayla sonuçlandı; gövdedeki `reason` hatanın özetini taşır.
- Ne yapmalı: Belgeyi XML biçiminde indirin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/documents/{id}/export](../api/documents/export.md), [GET /v1/documents/{id}/replies/{uuid}/export](../api/documents/reply-export.md), [POST /v1/documents/export](../api/documents/bulk-export.md), [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md)

### EXPORT_TRANSFORM_FAILED

- Başlık: Belge görüntüsü üretilemedi
- HTTP: 502
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Hayır
- Ne oldu: Belgenin saklı XML'i okunamadı ya da görüntüye dönüştürülemedi; gövdedeki `reason` ayrıntıyı verir.
- Ne yapmalı: Belgeyi XML biçiminde indirmeyi deneyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/documents/{id}/export](../api/documents/export.md), [GET /v1/documents/{id}/replies/{uuid}/export](../api/documents/reply-export.md), [POST /v1/documents/export](../api/documents/bulk-export.md), [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md)
