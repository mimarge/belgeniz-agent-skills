# Hatalar — Şube

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### BRANCH_CAPABILITY_MISSING

- Başlık: Şubenin bu belge türü için yeteneği yok
- HTTP: 400, 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlemin yapıldığı şubede bu belge türünü göndermek ya da almak için gereken yetenek tanımlı değil; gövdedeki `documentType` ve `direction` alanları eksik yeteneği gösterir.
- Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/receipt-reply-cancel](../api/documents/receipt-reply-cancel.md), [POST /v1/documents/{id}/receipt-reply-resend](../api/documents/receipt-reply-resend.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [POST /v1/documents/{id}/reply-cancel](../api/documents/reply-cancel.md), [POST /v1/documents/{id}/reply-resend](../api/documents/reply-resend.md), [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### BRANCH_REQUIRED

- Başlık: Şube belirtilmedi
- HTTP: 400
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlemin şubesi belirlenemedi: istekte şube seçilmedi ve anahtardan tek bir şube çıkarılamadı.
- Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- Dönen uçlar: 81 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### BRANCH_SCOPE_REQUIRED

- Başlık: İşlem şube kapsamı istiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu işlem yalnız bir şubenin kendi kaydına uygulanır; istek firma geneli kapsamla (`scope=company`) geldi ya da etkin şube belirlenemedi.
- Ne yapmalı: `scope` parametresini kaldırın ya da `scope=branch` verin; birden çok şubeli anahtarda şubeyi `X-Branch` başlığıyla seçin.
- Dönen uçlar: [POST /v1/parties/{id}/branch-lists/{list}](../api/parties/own-branch-list.md), [DELETE /v1/parties/{id}/branch-lists/{list}](../api/parties/drop-branch-list.md)

### BRANCH_SENDER_NOT_ACTIVATED

- Başlık: Şubede etkin gönderici etiketi yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Şubenin bu belge türünü göndermeye yetkili, etkin bir gönderici birim etiketi yok.
- Ne yapmalı: Portalda e-Belge aktivasyonları ekranından bu şube için gönderici etiketini etkinleştirin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### BRANCH_SERVICE_NOT_ACTIVATED

- Başlık: Hizmet bu şubede etkinleştirilmemiş
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge türünün e-Belge hizmeti işlemin yapıldığı şube için etkinleştirilmemiş.
- Ne yapmalı: Portalda e-Belge aktivasyonları ekranından hizmeti bu şubede etkinleştirin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### CANNOT_DEACTIVATE_MAIN

- Başlık: Ana şube pasifleştirilemez
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Firmanın ana şubesi pasif yapılamaz; şubede değişiklik yapılmadı.
- Ne yapmalı: Ana şubeyi etkin bırakın; yalnız ana şube dışındaki şubeleri pasifleştirin.
- Dönen uçlar: [PATCH /v1/branches/{id}](../api/branches/update.md)

### CROSS_BRANCH

- Başlık: Kayıt başka şubeye ait
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Şubeye özel bir etiket ya da klasör, o şubeye ait olmayan bir kayda uygulanmak istendi.
- Ne yapmalı: Firma geneli bir etiket kullanın ya da kaydı önce etiketin şubesiyle ilişkilendirin.
- Dönen uçlar: [POST /v1/documents/assign-folder](../api/folders/assign.md), [POST /v1/documents/tags](../api/tags/assign.md), [POST /v1/parties/{id}/tags](../api/parties/set-tags.md)

### INVALID_BRANCH

- Başlık: Şube kimliği geçersiz
- HTTP: 400
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `X-Branch` başlığındaki değer geçerli bir şube kimliği (UUID) değil.
- Ne yapmalı: Başlığa şubenin UUID değerini yazın ya da başlığı kaldırın.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### NO_ACTIVE_BRANCH

- Başlık: Etkin şube yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kaydın yazılacağı şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- Ne yapmalı: `X-Branch` başlığıyla şubeyi seçin ya da anahtara varsayılan şube atayın.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### APIKEY_ALL_BRANCHES_REQUIRED

- Başlık: Bütün şubelere yetkili anahtar gerekli
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu uç yalnız bütün şubelere yetkili API anahtarıyla çağrılabilir; kullanılan anahtar şube kapsamlı.
- Ne yapmalı: Portalda "bütün şubeler" kapsamlı bir anahtar oluşturun ve isteği onunla yineleyin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### APIKEY_NO_BRANCH

- Başlık: Anahtar hiçbir şubeye bağlı değil
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: API anahtarına bağlı şube olmadığı için istek bir şubede çalıştırılamadı.
- Ne yapmalı: Portalda anahtara en az bir şube atayın ya da şubeli bir anahtar kullanın.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### BRANCH_FORBIDDEN

- Başlık: Anahtarın bu şubeye yetkisi yok
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `X-Branch` başlığında verilen şube, API anahtarının yetkili olduğu şubelerden biri değil.
- Ne yapmalı: Başlıkta anahtarın şubelerinden birini verin ya da başlığı kaldırıp varsayılan şubeyi kullanın.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### BRANCH_NOT_FOUND

- Başlık: Şube bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlemin şubesi bulunamadı ya da isteği yapanın bu şubeye erişimi yok; gönderici bilgileri şubeden okunamadı.
- Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin.
- Dönen uçlar: [GET /v1/account/aliases](../api/gib/aliases.md), [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/branch](../api/documents/move-branch.md), [POST /v1/routing-rules](../api/branches/create-routing-rule.md), [PATCH /v1/routing-rules/{id}](../api/branches/update-routing-rule.md), [POST /v1/routing-rules/preview](../api/branches/preview-routing-rule.md)

### CONTEXT

- Başlık: Şube ya da etiket bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekte verilen şube kimliği firmada yok ya da verilen etiketle bir şube çözülemedi.
- Ne yapmalı: Şube kimliğini ya da etiketi portaldaki şube bilgilerinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/account/list](../api/gib/operations.md), [POST /v1/documents](../api/documents/send.md), [GET /v1/documents/{ettn}](../api/documents/get.md)

### CONTEXT_NOT_FOUND

- Başlık: Şube bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekte verilen şube kimliği firmada yok.
- Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın.
- Dönen uçlar: 19 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### BRANCH_INACTIVE

- Başlık: Şube pasif
- HTTP: 409
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlemin yapıldığı şube pasif olduğu için yazma işlemi yapılamaz; pasif şubede yalnız görüntüleme yapılabilir.
- Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin.
- Dönen uçlar: 116 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### NO_MAIN_BRANCH

- Başlık: Firmada ana şube yok
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgeler havuza (ana şubeye) bırakılmak istendi, ancak firmada ana şube olarak işaretlenmiş şube yok.
- Ne yapmalı: Portalda bir şubeyi ana şube olarak işaretleyin ya da taşıma hedefi olarak belirli bir şube kimliği verin.
- Dönen uçlar: [POST /v1/documents/branch](../api/documents/move-branch.md)

### TARGET_BRANCH_CAPABILITY_MISSING

- Başlık: Hedef şubenin belge türü için yeteneği yok
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taşınacak belgelerden en az birinin türü ve yönü hedef şubede tanımlı değil; engellenen belgeler gövdedeki `blocked` dizisinde yazar.
- Ne yapmalı: Portalda hedef şubenin belge türü yetkilerini düzenleyin ya da engellenen belgeleri listeden çıkarıp isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/branch](../api/documents/move-branch.md)
