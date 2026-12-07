# Hatalar — İzin

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### AGENT_FORBIDDEN

- Başlık: İşlem ajan bağlantısına kapalı
- HTTP: 403
- Gövde alanı: `error`
- Yeniden deneme: Hayır
- Ne oldu: İstek bir ajan bağlantısından geldi; bu işlem ajan üzerinden yapılamaz.
- Ne yapmalı: İşlemi portaldan ya da bir API anahtarıyla kendiniz yapın.
- Dönen uçlar: [POST /v1/edocuments/drafts/{id}/send](../api/drafts/send.md)

### COMPANY_SCOPE_FORBIDDEN

- Başlık: Firma geneli kapsam için yetki yok
- HTTP: 403
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firma geneli döküm ya da ana kayıt yazımı istendi, ancak anahtarda firma yönetimi yetkisi yok.
- Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin.
- Dönen uçlar: 50 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### EDITOR_LACKS

- Başlık: Anahtarda akış oluşturma izinleri eksik
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aboneliğin akışını kurmak için gereken tetik ya da eylem izinleri API anahtarında yok.
- Ne yapmalı: Anahtara otomasyon tetik ve eylem izinlerini verin, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### FORBIDDEN

- Başlık: Bu işlem için izin yok
- HTTP: 403
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: API anahtarı bu ucun istediği izne ya da istekte seçilen kaynağa yetkili değil; gereken izin varsa gövdedeki `permission` alanında yazar.
- Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### PERMISSION_DENIED

- Başlık: Bu belge türünde işlem izni yok
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Anahtarın bu belge türünde istenen işlem için izni yok; gereken izin varsa gövdedeki `permission` alanında yazar.
- Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin.
- Dönen uçlar: 23 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### PUBLISHER_LACKS

- Başlık: Anahtarda akış yayınlama yetkisi yok
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Abonelik akışını yayına almak için gereken otomasyon rolü ya da tetik izinleri API anahtarında yok.
- Ne yapmalı: Anahtara otomasyon rolünü ve tetik izinlerini verin, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### SHARE_LINK_MANAGE_DENIED

- Başlık: Bağlantıyı yönetme izni yok
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağlantı başkası tarafından oluşturuldu ve anahtarda `share:manage` izni yok.
- Ne yapmalı: Portalda anahtara `share:manage` iznini verin ve isteği yineleyin.
- Dönen uçlar: [PATCH /v1/share-links/{id}](../api/shares/link-update.md), [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md), [POST /v1/share-links/{id}/revoke](../api/shares/link-revoke.md), [GET /v1/share-links/{id}/url](../api/shares/link-url.md)

### SHARE_LINK_REVEAL_DENIED

- Başlık: Bağlantı adresini görme izni yok
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağlantının adresi yeniden gösterilmek istendi, ancak anahtarda `share:send_link` izni yok.
- Ne yapmalı: Portalda anahtara `share:send_link` iznini verin ve isteği yineleyin.
- Dönen uçlar: [PATCH /v1/share-links/{id}](../api/shares/link-update.md), [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md), [GET /v1/share-links/{id}/url](../api/shares/link-url.md)

### SHARE_LINKS_DISABLED

- Başlık: Bağlantılı paylaşım firmada kapalı
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın bağlantılı paylaşım ayarı kapalı olduğu için bağlantı oluşturulmadı.
- Ne yapmalı: Portalda paylaşım ayarlarından bağlantılı paylaşımı açın ve isteği yineleyin.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md), [PATCH /v1/share-links/{id}](../api/shares/link-update.md), [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md)

### PUBLISHER_SCOPE_LACKS

- Başlık: Anahtarın kapsamı akışı karşılamıyor
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Akışın erişeceği kaynaklar API anahtarının şube ya da izin kapsamının dışında kalıyor.
- Ne yapmalı: Anahtarın kapsamını genişletin ya da yeterli kapsamlı bir anahtarla isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)
