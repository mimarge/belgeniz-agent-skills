# Hatalar — Şablon

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### INVALID_TEMPLATE_ID

- Başlık: Şablon kimliği geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `templateId` metin değil ya da harf, rakam, alt çizgi ve tireden oluşan en çok 100 karakterlik bir değer değil.
- Ne yapmalı: Şablon kimliğini portaldaki şablon listesinden alın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### TEMPLATE_CHOICE_NOT_APPLICABLE

- Başlık: Şablon seçimi bu belgede kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `templateId` yalnız imzasız ve görünüm şablonu gömülü olmayan belgede geçerlidir.
- Ne yapmalı: `templateId` alanını kaldırın.
- Dönen uçlar: [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### TEMPLATE_NOT_CONFIGURED

- Başlık: Görünüm şablonu tanımlı değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmada varsayılan görünüm şablonu tanımlı olmadığı için belgeye gömülecek görünüm bilinmiyor.
- Ne yapmalı: Portalda şablonlar ekranından varsayılan şablonu tanımlayın ya da `templateId` verin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### TEMPLATE_NOT_FOUND

- Başlık: Şablon bulunamadı
- HTTP: 400, 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen görünüm şablonu bu şubede ya da firmada yok veya kullanımdan kaldırılmış.
- Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/preview](../api/documents/preview.md), [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)

### TEMPLATE_PROFILE_UNSUPPORTED

- Başlık: Şablon bu profili desteklemiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen görünüm şablonu belgenin profilini kapsamıyor.
- Ne yapmalı: Belgenin profilini destekleyen bir şablon seçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### TEMPLATE_REJECTED

- Başlık: Şablon isteği reddedildi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görünüm şablonu isteği reddedildi.
- Ne yapmalı: Şablon ayarlarını portalda denetleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### RENDER_FALLBACK

- Başlık: Belge seçilen şablonla çizilemedi
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge seçilen şablonla çizilemediği için varsayılan görünüme düşüldü; gövdedeki `detail` hatanın iletisini taşır.
- Ne yapmalı: Şablonun belge türüne uygun olduğunu denetleyin ya da başka bir şablon seçin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md)

### TEMPLATE_DEFAULT_NOT_SET

- Başlık: Varsayılan görünüm şablonu tanımlı değil
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge türü için şubede ya da firmada varsayılan görünüm şablonu seçilmemiş.
- Ne yapmalı: Portalda görünüm şablonları ekranından belge türünün varsayılan şablonunu seçin ya da istekte şablon kimliği verin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md), [GET /v1/edocuments/drafts/{id}/preview](../api/drafts/preview.md)

### TEMPLATE_NOT_COMPILABLE

- Başlık: Görünüm şablonu derlenemedi
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen görünüm şablonu derlenemedi; gövdedeki `detail` hatanın iletisini taşır.
- Ne yapmalı: Şablonun tasarımını düzeltin ya da başka bir şablon seçin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md)

### TEMPLATE_UNAVAILABLE

- Başlık: Şablon hizmeti geçici olarak erişilemez
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Görünüm şablonu okunamadığı için belge işlenmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)
