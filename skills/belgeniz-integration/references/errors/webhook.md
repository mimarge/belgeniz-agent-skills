# Hatalar — Webhook

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### CONNECTION_INVALID

- Başlık: Webhook adresi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Abonelik için verilen hedef adres çözümlenemedi ya da biçimi bozuk.
- Ne yapmalı: Tam bir https adresi verin ve isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### WEBHOOK_DELIVERY_NOT_FOUND

- Başlık: Teslim bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Verilen teslim kimliği bu aboneliğe ait bir teslim değil.
- Ne yapmalı: Teslim kimliğini aboneliğin teslim listesinden alın.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### WEBHOOK_SUBSCRIPTION_NOT_FOUND

- Başlık: Abonelik bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Verilen kimlikle firmanızda bir abonelik yok ya da kimlik bozuk.
- Ne yapmalı: Abonelik kimliğini abonelik listesinden alın.
- Dönen uçlar: [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md)

### AUTOMATION_PAUSED

- Başlık: Firmanın otomasyonu duraklatıldı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın otomasyon çalışması duraklatıldığı için yeni teslim koşusu başlatılmadı.
- Ne yapmalı: Otomasyonu portaldan yeniden başlatın, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### FLOW_LIMIT

- Başlık: Yayındaki akış sınırına ulaşıldı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın aynı anda yayında tutabileceği akış sayısı doldu; abonelik akışı yayına alınamadı.
- Ne yapmalı: Kullanmadığınız abonelikleri ya da akışları kapatın veya silin, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md)

### NOT_PUBLISHED

- Başlık: Abonelik akışı yayında değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aboneliğe bağlı akış yayında olmadığı için abonelik açılamadı.
- Ne yapmalı: Aboneliği silip yeniden oluşturun; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md)

### REPUBLISH_REQUIRED

- Başlık: Abonelik akışı yeniden yayın bekliyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aboneliğin akışı sistem tarafından kapatıldığı için yalnız açarak etkinleştirilemiyor.
- Ne yapmalı: Aboneliği silip aynı olaylarla yeniden oluşturun.
- Dönen uçlar: [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md)

### WEBHOOK_DELIVERY_IN_PROGRESS

- Başlık: Teslim hâlâ sürüyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen teslim henüz tamamlanmadığı için yeniden gönderilemez.
- Ne yapmalı: Teslim tamamlanınca isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### WEBHOOK_DELIVERY_NOT_REDELIVERABLE

- Başlık: Teslim yeniden gönderilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Seçilen teslimin türü ya da durumu yeniden gönderime uygun değil.
- Ne yapmalı: Yeniden gönderimi yalnız tamamlanmış olay teslimleri için isteyin.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### WEBHOOK_SUBSCRIPTION_CONFLICT

- Başlık: Abonelik eşzamanlı kayıtla çakıştı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Aynı anda yapılan başka bir kayıt nedeniyle abonelik oluşturulamadı.
- Ne yapmalı: Abonelik listesini okuyun; kayıt yoksa isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### WEBHOOK_SUBSCRIPTION_DISABLED

- Başlık: Abonelik kapalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Abonelik kapalı olduğu için teslim yeniden gönderilemez.
- Ne yapmalı: Aboneliği açın, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md)

### WEBHOOK_EVENT_NOT_VISIBLE

- Başlık: Olay için görme izni yok
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Anahtar, abone olunan olayın konusu olan kayıtları göremediği için abonelik oluşturulmadı.
- Ne yapmalı: Anahtara yanıttaki `anyOf` izinlerinden en az birini verin ve aboneliği yeniden oluşturun.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### WEBHOOK_EVENT_UNKNOWN

- Başlık: Olay türü tanınmıyor
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Abonelikteki olaylardan en az biri olay kataloğunda yok.
- Ne yapmalı: Olay adlarını olay kataloğundan alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### WEBHOOK_TARGET_BLOCKED

- Başlık: Webhook hedefi engellendi
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Hedef adres iç ya da ayrılmış bir ağ adresine çıkıyor veya izinli olmayan bir port kullanıyor.
- Ne yapmalı: İnternetten erişilebilen, 443 ya da 8443 portlu bir https adresi verin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)
