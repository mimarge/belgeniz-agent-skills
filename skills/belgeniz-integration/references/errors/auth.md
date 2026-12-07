# Hatalar — Kimlik

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### APIKEY_REQUIRED

- Başlık: API anahtarı gerekli
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu uç yalnız API anahtarıyla çağrılabilir; portal oturumu ya da ajan kimliği kabul edilmez.
- Ne yapmalı: İsteği `Authorization: Bearer bz_…` başlığıyla, bir API anahtarı kullanarak gönderin.
- Dönen uçlar: [GET /v1/webhooks](../api/webhooks/list.md), [POST /v1/webhooks](../api/webhooks/create.md), [GET /v1/webhooks/{id}](../api/webhooks/get.md), [DELETE /v1/webhooks/{id}](../api/webhooks/delete.md), [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md), [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](../api/webhooks/redeliver.md), [POST /v1/webhooks/{id}/disable](../api/webhooks/disable.md), [POST /v1/webhooks/{id}/enable](../api/webhooks/enable.md), [POST /v1/webhooks/{id}/rotate-secret](../api/webhooks/rotate-secret.md), [POST /v1/webhooks/{id}/test](../api/webhooks/test.md), [GET /v1/webhooks/events](../api/webhooks/events.md)

### UNAUTHENTICATED

- Başlık: Kimlik doğrulanamadı
- HTTP: 401
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: API anahtarı yok, geçersiz ya da iptal edilmiş.
- Ne yapmalı: İsteği geçerli bir anahtarla `Authorization: Bearer bz_…` başlığında gönderin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))
