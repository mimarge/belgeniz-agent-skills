# Hatalar — Mükerrer ve çakışma

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### ALREADY_LINKED

- Başlık: Bağ zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İki belge arasında aynı türde etkin bir bağ zaten bulunuyor; gövdedeki `id` alanı mevcut bağın kimliğidir.
- Ne yapmalı: Yeni bağ kurmayın; mevcut bağı kullanın.
- Dönen uçlar: [POST /v1/documents/{id}/despatch-links](../api/documents/link-despatch.md), [POST /v1/documents/{id}/return-links](../api/documents/link-return.md)

### ATTRIBUTE_KEY_TAKEN

- Başlık: Bu anahtarla bir kalem özelliği zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Firmada aynı anahtarı taşıyan bir özellik tanımı kayıtlı; yeni tanım açılmadı.
- Ne yapmalı: Farklı bir anahtar seçin ya da mevcut tanımı güncelleyin.
- Dönen uçlar: [POST /v1/item-attributes](../api/items/create-attribute.md)

### BRANCH_NAME_TAKEN

- Başlık: Şube adı kullanımda
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmada aynı adı taşıyan bir şube (pasif şubeler dahil) zaten var; şube açılmadı ya da adı değiştirilmedi.
- Ne yapmalı: Şubeye firmada kullanılmayan farklı bir ad verin.
- Dönen uçlar: [POST /v1/branches](../api/branches/create.md), [PATCH /v1/branches/{id}](../api/branches/update.md)

### CONFLICT

- Başlık: Kayıt aynı anda değişti
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Yazılmak istenen kayıt, aynı anda yapılan başka bir yazımla çakıştı; değişiklik uygulanmadı.
- Ne yapmalı: Kaydın güncel hâlini okuyun ve isteği gerekirse değiştirerek yineleyin.
- Dönen uçlar: [PUT /v1/branches/{id}/sender-identifiers](../api/branches/set-sender-identifier.md), [PUT /v1/branding/logo](../api/branding/logo-upload.md), [POST /v1/items](../api/items/create.md), [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### CONVERSION_EXISTS

- Başlık: Bu birim için çevrim zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Kalemde aynı birim için tanımlı bir birim çevrimi var; yeni çevrim eklenmedi.
- Ne yapmalı: Çarpanı değiştirmek için mevcut çevrimi güncelleyin ya da farklı bir birim seçin.
- Dönen uçlar: [POST /v1/items/{id}/conversions](../api/items/add-conversion.md)

### DUPLICATE_DOCNO

- Başlık: Belge numarası zaten kullanılmış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aynı belge numarasıyla firmada daha önce bir belge kaydedilmiş.
- Ne yapmalı: Belgeye yeni bir numara verin ya da belgeyi numarasız gönderip numarayı sistemin vermesini sağlayın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### DUPLICATE_UUID

- Başlık: Bu ETTN ile belge zaten kayıtlı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aynı ETTN ile firmada daha önce bir belge kaydedilmiş ve istek yan etkisiz bir yeniden deneme sayılmadı.
- Ne yapmalı: Belgenin durumunu ETTN ile okuyun; yeni bir belge göndermek istiyorsanız yeni bir ETTN kullanın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ETTN_RETIRED

- Başlık: ETTN kullanımdan kaldırılmış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Bu ETTN kullanımdan kaldırıldığı için bu ETTN ile belge gönderilemez.
- Ne yapmalı: Belgeyi yeni bir ETTN ile gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ETTN_TYPE_CHANGED

- Başlık: ETTN başka bir belge türünde kullanılmış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu ETTN daha önce başka bir belge türünde gönderilmiş; aynı ETTN belge türünü korur.
- Ne yapmalı: Yeni belge türü için yeni bir ETTN kullanın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### IDEMPOTENCY_KEY_REUSED

- Başlık: Tekrar anahtarı başka bir istekle kullanılmış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aynı tekrar anahtarı daha önce farklı içerikli bir istekle kullanıldı; yeni kayıt oluşturulmadı.
- Ne yapmalı: Yeni bir istek için yeni bir tekrar anahtarı üretin; aynı isteği yinelemek için gövdeyi ilk istekle aynı gönderin.
- Dönen uçlar: [POST /v1/item-adjustments/bulk](../api/items/bulk-adjustments.md), [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md), [POST /v1/share-links](../api/shares/link-create.md)

### ITEM_EXISTS

- Başlık: Bu ad ya da kodla bir kalem zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Açılmak istenen kalemin adı ya da kodu firmadaki başka bir kalemde kayıtlı; yeni kalem açılmadı.
- Ne yapmalı: Yanıttaki kalem kimliğiyle mevcut kalemi kullanın ya da farklı bir ad veya kod verin.
- Dönen uçlar: [POST /v1/items](../api/items/create.md)

### LINK_EXPIRED

- Başlık: Tekrar anahtarının bağlantısının süresi dolmuş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aynı tekrar anahtarıyla daha önce oluşturulan bağlantının süresi doldu; yeni bağlantı oluşturulmadı.
- Ne yapmalı: Yeni bir bağlantı için yeni bir tekrar anahtarı kullanın.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md)

### LINK_REVOKED

- Başlık: Tekrar anahtarının bağlantısı iptal edilmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aynı tekrar anahtarıyla daha önce oluşturulan bağlantı iptal edildi; yeni bağlantı oluşturulmadı.
- Ne yapmalı: Yeni bir bağlantı için yeni bir tekrar anahtarı kullanın.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md), [PATCH /v1/share-links/{id}](../api/shares/link-update.md)

### PLATE_EXISTS

- Başlık: Bu plaka şubede zaten tanımlı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Aynı plaka bu şubenin plaka tanımlarında zaten kayıtlı; yeni kayıt açılmadı ya da değişiklik uygulanmadı.
- Ne yapmalı: Şubenin plaka listesindeki mevcut kaydı kullanın ya da farklı bir plaka verin.
- Dönen uçlar: [PATCH /v1/branch-plates/{id}](../api/branches/update-plate.md), [POST /v1/branches/{id}/plates](../api/branches/add-plate.md)

### RULE_NAME_TAKEN

- Başlık: Kural adı kullanımda
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmada aynı adı taşıyan bir yönlendirme kuralı zaten var; kural adları firma içinde tekildir.
- Ne yapmalı: Kurala başka bir ad verin ya da var olan kuralı güncelleyin.
- Dönen uçlar: [POST /v1/routing-rules](../api/branches/create-routing-rule.md), [PATCH /v1/routing-rules/{id}](../api/branches/update-routing-rule.md)

### TAG_EXISTS

- Başlık: Bu adla etiket zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aynı adla bir etiket var: firma geneli etiket adı firmanın tamamında, şube etiketi adı firma etiketleri ve o şubenin etiketleri içinde tekildir.
- Ne yapmalı: Başka bir ad seçin ya da mevcut etiketi kullanın.
- Dönen uçlar: [POST /v1/tags](../api/tags/create.md), [PATCH /v1/tags/{id}](../api/tags/update.md)

### VARIANT_EXISTS

- Başlık: Bu değerlerle bir varyant zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Değişiklik sonrası varyantın ayırt edici özellik değerleri modelin başka bir varyantıyla aynı olacaktı; değer yazılmadı.
- Ne yapmalı: Farklı bir değer verin ya da yanıttaki mevcut varyantı kullanın.
- Dönen uçlar: [PUT /v1/items/{id}/attributes/{definitionId}](../api/items/set-attribute-value.md), [DELETE /v1/items/{id}/attributes/{definitionId}](../api/items/delete-attribute-value.md)
