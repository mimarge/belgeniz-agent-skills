# Teslimi yeniden gönder

`POST /v1/webhooks/{id}/deliveries/{runId}/redeliver`

- İşlem kimliği: `postWebhooksByIdDeliveriesByRunIdRedeliver`
- Alan: Webhook abonelikleri
- Kademe: Temel
- Gereken izin: `webhook:manage`
- Ortam: Test ve canlı
- Sayfa: /webhooks/redeliver/

Bitmiş bir teslimi aynı olay kimliği ve verisiyle yeniden gönderir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Abonelik kimliği (UUID). Bozuksa 404. |
| `runId` | path | `string` | evet | Teslim (koşu) kimliği. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Yeni teslim koşusu kuyruğa alındı. |

## Hatalar

- APIKEY_REQUIRED (400) — API anahtarı gerekli. Ne yapmalı: İsteği `Authorization: Bearer bz_…` başlığıyla, bir API anahtarı kullanarak gönderin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- APIKEY_ALL_BRANCHES_REQUIRED (403) — Bütün şubelere yetkili anahtar gerekli. Ne yapmalı: Portalda "bütün şubeler" kapsamlı bir anahtar oluşturun ve isteği onunla yineleyin.
- WEBHOOK_DELIVERY_NOT_FOUND (404) — Teslim bulunamadı. Ne yapmalı: Teslim kimliğini aboneliğin teslim listesinden alın.
- WEBHOOK_SUBSCRIPTION_NOT_FOUND (404) — Abonelik bulunamadı. Ne yapmalı: Abonelik kimliğini abonelik listesinden alın.
- AUTOMATION_PAUSED (409) — Firmanın otomasyonu duraklatıldı. Ne yapmalı: Otomasyonu portaldan yeniden başlatın, ardından isteği yineleyin.
- WEBHOOK_DELIVERY_IN_PROGRESS (409) — Teslim hâlâ sürüyor. Ne yapmalı: Teslim tamamlanınca isteği yineleyin.
- WEBHOOK_DELIVERY_NOT_REDELIVERABLE (409) — Teslim yeniden gönderilemez. Ne yapmalı: Yeniden gönderimi yalnız tamamlanmış olay teslimleri için isteyin.
- WEBHOOK_SUBSCRIPTION_DISABLED (409) — Abonelik kapalı. Ne yapmalı: Aboneliği açın, ardından isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın.
- AUTOMATION_AUTH_FAILED (502) — Webhook işlemi yetkilendirilemedi. Ne yapmalı: Sorun sürerse istek zamanıyla birlikte destekle iletişime geçin.
- AUTOMATION_BAD_RESPONSE (502) — Webhook işleminin sonucu okunamadı. Ne yapmalı: Kaydın durumunu okuyarak denetleyin; sorun sürerse destekle iletişime geçin.
- AUTOMATION_UNAVAILABLE (503) — Webhook işlemleri geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- CORE_UNAVAILABLE (503) — Firma bilgisi geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- RUN_START_FAILED (503) — Teslim koşusu başlatılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- WEBHOOKS_UNAVAILABLE (503) — Webhook özelliği bu ortamda kullanılamıyor. Ne yapmalı: Destekle iletişime geçin.
- AUTOMATION_TIMEOUT (504) — Webhook işlemi zamanında tamamlanmadı. Ne yapmalı: Yeniden denemeden önce kaydın durumunu okuyun; uygulanmamışsa isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `runId` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/webhooks/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/deliveries/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/redeliver" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 202`

```json
{
  "runId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
}
```

Sayfa: https://docs.belgeniz.com/webhooks/redeliver/
