# Hatalar — Taslak

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### ASSIGNEE_OUT_OF_SCOPE

- Başlık: Kişi bu taslağa atanamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Atanmak istenen kullanıcı yok, başka bir firmada, devre dışı ya da taslağı görme yetkisi yok.
- Ne yapmalı: Kullanıcı kimliğini firmanın etkin ve taslağı görebilen kullanıcılarından seçin ya da atamayı kaldırmak için `null` gönderin.
- Dönen uçlar: [PUT /v1/edocuments/drafts/{id}/assignee](../api/drafts/assign.md)

### SAMPLE_TYPE_NOT_SUPPORTED

- Başlık: Örnek belge bu türde kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Örnek belge yalnız e-Fatura ve e-Arşiv faturasında kullanılabilir.
- Ne yapmalı: Örneği bir fatura türünde oluşturun ya da kaydı olağan taslak olarak tutun.
- Dönen uçlar: [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### DRAFT_NOT_FOUND

- Başlık: Taslak bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Verilen kimlikle etkin şubede bir taslak yok ya da kimlik bozuk.
- Ne yapmalı: Taslak kimliğini taslak listesinden alın ve doğru şubeyi seçin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}](../api/drafts/get.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md), [DELETE /v1/edocuments/drafts/{id}](../api/drafts/delete.md), [PUT /v1/edocuments/drafts/{id}/assignee](../api/drafts/assign.md), [GET /v1/edocuments/drafts/{id}/changes](../api/drafts/changes.md), [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md), [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md), [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md), [POST /v1/edocuments/drafts/{id}/tags](../api/drafts/tags.md)

### DRAFT_ALREADY_CONVERTED

- Başlık: Taslak zaten belgeye dönüştürülmüş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Taslak daha önce bir belgeye bağlanmış; gövdede `convertedDocumentId` varsa bağlı belgeyi gösterir.
- Ne yapmalı: Dönüşümü yinelemeyin; taslağı okuyup bağlı belgeyi kullanın.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md)

### DRAFT_BRANCH_MISMATCH

- Başlık: Belge taslağın şubesinde değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taslağın ETTN'iyle gönderilen belge taslağın şubesinden başka bir şubede kayıtlı; taslak dönüştürülmedi.
- Ne yapmalı: Belgeyi taslağın şubesinden gönderin ya da dönüşümü belgenin şubesindeki taslakla yapın.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md)

### DRAFT_CHANGED

- Başlık: Taslak verilen sürümden sonra değişti
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `version` taslağın güncel sürümü değil; taslak gönderilmedi.
- Ne yapmalı: Taslağı yeniden okuyun, içeriği denetleyin ve güncel sürümle gönderin.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### DRAFT_CONVERTED

- Başlık: Dönüşmüş taslak silinemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Taslak belgeye dönüştürülmüş olduğu için silinemez.
- Ne yapmalı: Taslağı silmeyin; belgeyi kendi uçlarıyla yönetin.
- Dönen uçlar: [DELETE /v1/edocuments/drafts/{id}](../api/drafts/delete.md)

### DRAFT_ETTN_MISMATCH

- Başlık: Belgenin ETTN'i taslağınkiyle aynı değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dönüşümde verilen `ettn` bu taslağın ETTN'i değil; taslak dönüştürülmedi.
- Ne yapmalı: Gövdede taslağın kendi ETTN'ini verin.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md)

### DRAFT_IS_SAMPLE

- Başlık: Örnek belge gönderilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: ETTN ya da taslak bir örnek belgeye ait; örnek belgeler gönderilmez ve belgeye dönüştürülmez.
- Ne yapmalı: Örnekten yeni bir taslak üretip onu gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md)

### DRAFT_NOT_OPEN

- Başlık: Taslak açık değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Taslak belgeye dönüştürülmüş ya da iptal edilmiş olduğu için bu işlem yapılamaz.
- Ne yapmalı: Taslağın durumunu okuyun; değişiklik gerekiyorsa yeni bir taslak oluşturun.
- Dönen uçlar: [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md), [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md)

### DRAFT_OTHER_BRANCH

- Başlık: Taslak başka bir şubede
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taslak, anahtarın erişebildiği başka bir şubeye ait; o şubenin kimliği yanıt gövdesindeki `branchId` alanında yazar.
- Ne yapmalı: İsteği yanıttaki şube kimliğiyle (`X-Branch` başlığı ya da `branchId`) yineleyin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}](../api/drafts/get.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md), [DELETE /v1/edocuments/drafts/{id}](../api/drafts/delete.md), [PUT /v1/edocuments/drafts/{id}/assignee](../api/drafts/assign.md), [GET /v1/edocuments/drafts/{id}/changes](../api/drafts/changes.md), [POST /v1/edocuments/drafts/{id}/convert](../api/drafts/convert.md), [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md), [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md), [POST /v1/edocuments/drafts/{id}/tags](../api/drafts/tags.md)

### DRAFT_UUID_SAMPLE

- Başlık: ETTN bir örnek belgeye ait
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki ETTN bir örnek belgede kullanılıyor; örnekten üretilen taslak yeni bir ETTN almalı.
- Ne yapmalı: Gövdedeki ETTN'i kaldırın ya da yeni bir ETTN verin.
- Dönen uçlar: [POST /v1/edocuments/drafts](../api/drafts/create.md)

### DRAFT_UUID_TAKEN

- Başlık: Bu ETTN ile belge zaten gönderilmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Gövdedeki ETTN ile bir belge zaten gönderilmiş; bu ETTN ile yeni taslak oluşturulamaz.
- Ne yapmalı: Gönderilmiş belgeyi giden belgelerde bulun ya da yeni bir ETTN ile taslak oluşturun.
- Dönen uçlar: [POST /v1/documents/{id}/correction-draft](../api/documents/correction-draft.md), [POST /v1/edocuments/drafts](../api/drafts/create.md)

### DRAFT_VERSION_CONFLICT

- Başlık: Taslak bu arada güncellendi
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `version` taslağın güncel sürümü değil; güncel sürüm yanıt gövdesindeki `currentVersion` alanında yazar.
- Ne yapmalı: Taslağı yeniden okuyun, değişikliklerinizi güncel sürüme uygulayıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### DRAFT_BODY_UNBUILDABLE

- Başlık: Taslaktan belge kurulamadı
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taslağın gövdesinden UBL belgesi kurulamadı; belge gönderilmedi. Sorunlu alanlar gövdedeki `issues` dizisinde yazar.
- Ne yapmalı: Taslağı `issues` dizisindeki alanlara göre güncelleyip gönderimi yineleyin.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### DRAFT_NOT_RENDERABLE

- Başlık: Taslak henüz görüntülenemiyor
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taslağın belge gövdesi okunamadı ya da zorunlu alanları eksik olduğu için görüntü üretilemedi.
- Ne yapmalı: Taslağı tamamlayıp kaydedin, sonra isteği yineleyin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)

### DRAFT_NOT_SENDABLE

- Başlık: Taslak gönderilebilir durumda değil
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Taslak gönderim koşullarını sağlamıyor (ör. zorunlu alan, seri ya da tür eksik); belge gönderilmedi. Sebep gövdedeki `reason`, bulgular `issues` alanında yazar.
- Ne yapmalı: Taslağı sebebe göre güncelleyip gönderimi yineleyin.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### DRAFT_TEMPLATE_EMBED_FAILED

- Başlık: Şablon taslağa gömülemedi
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Seçilen görünüm şablonu taslaktan kurulan belgeye gömülemediği için görüntü üretilmedi.
- Ne yapmalı: Destekle iletişime geçin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)

### DRAFT_PREVIEW_PDF_FAILED

- Başlık: Taslağın PDF'i üretilemedi
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Taslak görüntüsünden PDF üretimi hatayla sonuçlandı.
- Ne yapmalı: HTML biçimini deneyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)

### DRAFT_PREVIEW_TRANSFORM_FAILED

- Başlık: Taslak görüntüsü üretilemedi
- HTTP: 502
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Taslak seçilen şablonla çizilemedi.
- Ne yapmalı: Taslağın şablonunu denetleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)
