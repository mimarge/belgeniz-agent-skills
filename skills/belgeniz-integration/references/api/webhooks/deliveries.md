# Teslimleri listele

`GET /v1/webhooks/{id}/deliveries`

- İşlem kimliği: `getWebhooksByIdDeliveries`
- Alan: Webhook abonelikleri
- Kademe: Temel
- Gereken izin: `webhook:manage`
- Ortam: Test ve canlı
- Sayfa: /webhooks/deliveries/

Aboneliğin teslim günlüğü (yeniden eskiye, imleçli sayfa).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Abonelik kimliği (UUID). Bozuksa 404. |
| `cursor` | query | `string` | hayır | Önceki sayfanın `nextCursor` değeri. |
| `limit` | query | `string` | hayır | 1..100 (varsayılan 50; üstü 100'e kırpılır). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Teslimler. |

## Hatalar

- APIKEY_REQUIRED (400) — API anahtarı gerekli. Ne yapmalı: İsteği `Authorization: Bearer bz_…` başlığıyla, bir API anahtarı kullanarak gönderin.
- INVALID_CURSOR (400) — Sayfalama imleci geçersiz. Ne yapmalı: İmleci önceki sayfanın yanıtından aynen alın ya da ilk sayfadan başlayın.
- INVALID_LIMIT (400) — Sayfa boyutu geçersiz. Ne yapmalı: `limit` değerini 1 ile 100 arasında bir tam sayı olarak verin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- APIKEY_ALL_BRANCHES_REQUIRED (403) — Bütün şubelere yetkili anahtar gerekli. Ne yapmalı: Portalda "bütün şubeler" kapsamlı bir anahtar oluşturun ve isteği onunla yineleyin.
- WEBHOOK_SUBSCRIPTION_NOT_FOUND (404) — Abonelik bulunamadı. Ne yapmalı: Abonelik kimliğini abonelik listesinden alın.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın.
- AUTOMATION_AUTH_FAILED (502) — Webhook işlemi yetkilendirilemedi. Ne yapmalı: Sorun sürerse istek zamanıyla birlikte destekle iletişime geçin.
- AUTOMATION_BAD_RESPONSE (502) — Webhook işleminin sonucu okunamadı. Ne yapmalı: Kaydın durumunu okuyarak denetleyin; sorun sürerse destekle iletişime geçin.
- AUTOMATION_UNAVAILABLE (503) — Webhook işlemleri geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- CORE_UNAVAILABLE (503) — Firma bilgisi geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- WEBHOOKS_UNAVAILABLE (503) — Webhook özelliği bu ortamda kullanılamıyor. Ne yapmalı: Destekle iletişime geçin.
- AUTOMATION_TIMEOUT (504) — Webhook işlemi zamanında tamamlanmadı. Ne yapmalı: Yeniden denemeden önce kaydın durumunu okuyun; uygulanmamışsa isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `deliveries` | `object[]` | evet | — |
| `deliveries.runId` | `string` | evet | — |
| `deliveries.eventId` | `string \| null` | evet | Zarf kimliği (`evt_…`); olay dışı koşuda null. |
| `deliveries.type` | `string \| null` | evet | — |
| `deliveries.status` | `string` | evet | — |
| `deliveries.httpStatus` | `integer` | hayır | — |
| `deliveries.attempts` | `integer` | evet | — |
| `deliveries.startedAt` | `string \| null` | evet | — |
| `deliveries.finishedAt` | `string \| null` | evet | — |
| `nextCursor` | `string \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/webhooks/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/deliveries" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "deliveries": [
    {
      "runId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "eventId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "type": "örnek",
      "status": "örnek",
      "httpStatus": 200,
      "attempts": 1,
      "startedAt": "2026-12-01T09:00:00Z",
      "finishedAt": "2026-12-01T09:00:00Z"
    }
  ],
  "nextCursor": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/webhooks/deliveries/
