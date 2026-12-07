# Hatalar — Hizmet durumu

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### RATE_LIMITED

- Başlık: Hız sınırı aşıldı
- HTTP: 429
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Kısa sürede izin verilenden fazla istek gönderildi.
- Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın.
- Dönen uçlar: 21 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### REPORT_BUSY

- Başlık: Rapor üretim kapasitesi dolu
- HTTP: 429
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Aynı anda üretilen rapor sayısı sınıra ulaştı; istek işlenmeden geri çevrildi.
- Ne yapmalı: `Retry-After` başlığındaki süre kadar bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/reports/preview](../api/reports/preview.md), [POST /v1/reports/rows](../api/reports/rows.md)

### INTERNAL_ERROR

- Başlık: Beklenmeyen sunucu hatası
- HTTP: 500
- Gövde alanı: `error`
- Yeniden deneme: Hayır
- Ne oldu: İstek işlenirken beklenmeyen bir hata oluştu; ayrıntı yanıta yazılmaz.
- Ne yapmalı: Kaynağın durumunu okuyup gerekiyorsa isteği yineleyin; sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### AUTOMATION_AUTH_FAILED

- Başlık: Webhook işlemi yetkilendirilemedi
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: API anahtarınız geçerli, ancak webhook işlemi sunucu tarafında yetkilendirilemedi; işlem uygulanmadı.
- Ne yapmalı: Sorun sürerse istek zamanıyla birlikte destekle iletişime geçin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### AUTOMATION_BAD_RESPONSE

- Başlık: Webhook işleminin sonucu okunamadı
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Webhook işlemi beklenmeyen bir sonuçla döndü; işlemin uygulanıp uygulanmadığı bilinmiyor.
- Ne yapmalı: Kaydın durumunu okuyarak denetleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### PDF_UNAVAILABLE

- Başlık: PDF üretilemedi
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: PDF üretimi şu an yapılamadı ya da hatayla sonuçlandı.
- Ne yapmalı: Bir süre sonra isteği yineleyin.
- Dönen uçlar: [GET /v1/parties/{id}/statement.pdf](../api/parties/statement-pdf.md)

### TCMB_UNAVAILABLE

- Başlık: TCMB kur bülteni alınamadı
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: TCMB'ye ulaşılamadı ya da istenen günden geriye doğru aranan sürede yayımlanmış bülten bulunamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse daha yakın bir tarihle deneyin.
- Dönen uçlar: [GET /v1/tcmb/rates](../api/fx/rate.md)

### AUDIT_LEDGER_UNAVAILABLE

- Başlık: Eski denetim kayıtları geçici olarak okunamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: 90 günden eski denetim kayıtları bu ortamda kullanılamıyor ya da geçici olarak okunamıyor; istek işlenmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Son 90 günün kayıtları `GET /v1/audit-events` ile okunmaya devam eder.
- Dönen uçlar: [GET /v1/audit-events/older](../api/audit/older.md)

### AUTOMATION_UNAVAILABLE

- Başlık: Webhook işlemleri geçici olarak yapılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Webhook işlemleri şu an geçici olarak kullanılamıyor.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### CATALOG_UNAVAILABLE

- Başlık: Tanım kataloğu okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Kod listesi tanım kataloğu (vergi, istisna, birim, para birimi) geçici olarak okunamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; bu arada elinizdeki son katalog sürümünü kullanabilirsiniz.
- Dönen uçlar: [GET /v1/edocuments/definitions/snapshot](../api/drafts/definitions.md)

### CONTEXT_UNAVAILABLE

- Başlık: İstek bağlamı geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Firma ya da istek bağlamı geçici olarak okunamadı; istek işlenmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### CORE_UNAVAILABLE

- Başlık: Firma bilgisi geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Webhook işlemi için anahtarın ya da firmanın durumu geçici olarak okunamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### GIB_USERLIST_UNAVAILABLE

- Başlık: GİB sicil sorgusu geçici olarak yapılamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Tarafın GİB e-Fatura sicil kaydı sorgulanamadığı için istek işlenmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [GET /v1/gib/registry/{identifier}](../api/registry/lookup.md), [POST /v1/gib/user-check](../api/registry/user-check.md)

### LOGO_PROCESSING_BUSY

- Başlık: Logo işleme kapasitesi dolu
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Görsel şu anda işlenemedi çünkü eşzamanlı işleme kapasitesi dolu; hiçbir şey kaydedilmedi.
- Ne yapmalı: Yanıttaki bekleme süresi kadar bekleyip isteği yineleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### MIMKIT_UNAVAILABLE

- Başlık: Numara ya da şablon defteri erişilemez
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Belge serileri ve görünüm şablonları bu ortamda kullanılamıyor ya da geçici olarak okunamıyor.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md), [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md), [GET /v1/series](../api/series/list.md), [POST /v1/series](../api/series/create.md), [GET /v1/series/{id}](../api/series/get.md), [PATCH /v1/series/{id}](../api/series/update.md), [DELETE /v1/series/{id}](../api/series/delete.md), [POST /v1/series/{id}/default](../api/series/set-default.md), [POST /v1/series/{id}/seed](../api/series/seed.md), [GET /v1/view-templates/choices](../api/templates/choices.md)

### READ_POOL_BUSY

- Başlık: Okuma kapasitesi geçici olarak dolu
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Okuma kapasitesi geçici olarak dolu olduğu için istek işlenmedi.
- Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- Dönen uçlar: [GET /v1/documents](../api/documents/list.md), [GET /v1/documents/stats](../api/documents/stats.md)

### RENDER_UNAVAILABLE

- Başlık: Belge görüntüsü geçici olarak üretilemiyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Belgenin HTML görüntüsü şu an geçici olarak üretilemiyor.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md)

### REPORT_EXPORT_UNAVAILABLE

- Başlık: Rapor çıktısı şu an üretilemiyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Excel ya da PDF çıktısı şu an geçici olarak üretilemiyor.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [GET /v1/report-runs/{id}/export.pdf](../api/reports/runs-export-pdf.md)

### REPORT_INTERRUPTED

- Başlık: Rapor üretimi yarıda kaldı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Rapor üretimi beklenmedik biçimde yarıda kesildi; kayıt başarısız olarak kapatıldı.
- Ne yapmalı: Raporu yeniden üretin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md)

### REPORT_TIMEOUT

- Başlık: Rapor süre sınırını aştı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Rapor izin verilen süre içinde üretilemedi; istek yarıda kesildi.
- Ne yapmalı: Dönemi ya da kapsamı daraltıp isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/reports/preview](../api/reports/preview.md), [POST /v1/reports/rows](../api/reports/rows.md)

### RUN_START_FAILED

- Başlık: Teslim koşusu başlatılamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Yeniden teslim geçici olarak başlatılamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### SECRET_UNREADABLE

- Başlık: İmza sırrı okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aboneliğin kayıtlı imza sırrı çözülemediği için işlem yapılamadı.
- Ne yapmalı: Destekle iletişime geçin; gerekirse aboneliği silip yeniden oluşturun.
- Dönen uçlar: [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md)

### SECRETS_UNAVAILABLE

- Başlık: İmza sırları bu ortamda kullanılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Webhook imza sırları bu ortamda kullanılamadığı için işlem yapılamadı.
- Ne yapmalı: Destekle iletişime geçin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md)

### SERVICE_BUSY

- Başlık: Hizmet geçici olarak meşgul
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Hizmet kapasitesi geçici olarak dolu olduğu için istek işlenmedi.
- Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- Dönen uçlar: 127 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### SHARE_KEYS_UNAVAILABLE

- Başlık: Paylaşım bu ortamda kullanılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Alıcı adresleri bu ortamda saklanamadığı için paylaşım kaydı açılmadı.
- Ne yapmalı: Destek ekibiyle iletişime geçin.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md), [POST /v1/shares/resend](../api/shares/resend.md)

### SHARE_LINK_NOT_CONFIGURED

- Başlık: Bağlantılı paylaşım yapılandırılmamış
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Bağlantı adresi üretilemedi: bu ortamda bağlantılı paylaşım yapılandırılmamış.
- Ne yapmalı: Destek ekibiyle iletişime geçin.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md), [GET /v1/share-links/{id}/url](../api/shares/link-url.md)

### STORAGE_UNAVAILABLE

- Başlık: Belge deposu geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: İşlem için gereken saklı belge okunamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/contracts/{id}/pdf](../api/account/contract-pdf.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [GET /v1/documents/{id}/export](../api/documents/export.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [GET /v1/documents/{id}/replies/{uuid}/export](../api/documents/reply-export.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md)

### VALIDATE_UNAVAILABLE

- Başlık: Doğrulama geçici olarak yapılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: UBL doğrulaması şu an geçici olarak yapılamıyor ya da değerlendirme tamamlanamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/preview](../api/documents/preview.md)

### VALIDATOR_UNAVAILABLE

- Başlık: Doğrulama hizmeti geçici olarak erişilemez
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Belge doğrulanamadığı için saklanmadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### WEBHOOKS_UNAVAILABLE

- Başlık: Webhook özelliği bu ortamda kullanılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Webhook özelliği bu ortamda etkin olmadığı için istek işlenmedi.
- Ne yapmalı: Destekle iletişime geçin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### WORKFLOW_UNAVAILABLE

- Başlık: Yanıt işlemi geçici olarak yapılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Yanıt işlemi geçici olarak başlatılamadı ya da ilerletilemedi; işlem uygulanmadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [POST /v1/documents/{id}/resend](../api/documents/resend.md), [POST /v1/earsiv/report-runs](../api/documents/earsiv-report-run.md)

### XSLT_UNAVAILABLE

- Başlık: Yanıt doğrulama hizmeti geçici olarak erişilemez
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Üretilen yanıt doğrulanamadığı için gönderilmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### AUTOMATION_TIMEOUT

- Başlık: Webhook işlemi zamanında tamamlanmadı
- HTTP: 504
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Webhook işlemi süre sınırı içinde tamamlanmadı; işlem yine de uygulanmış olabilir.
- Ne yapmalı: Yeniden denemeden önce kaydın durumunu okuyun; uygulanmamışsa isteği yineleyin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)
