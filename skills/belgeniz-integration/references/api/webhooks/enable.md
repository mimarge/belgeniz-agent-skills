# Webhook aboneliğini aç

`POST /v1/webhooks/{id}/enable`

- İşlem kimliği: `postWebhooksByIdEnable`
- Alan: Webhook abonelikleri
- Kademe: Temel
- Gereken izin: `webhook:manage`
- Ortam: Test ve canlı
- Sayfa: /webhooks/enable/

Aboneliği yeniden açar; izinler oluşturma anındaki gibi kalır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Abonelik kimliği (UUID). Bozuksa 404. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Açılan abonelik. |

## Hatalar

- APIKEY_REQUIRED (400) — API anahtarı gerekli. Ne yapmalı: İsteği `Authorization: Bearer bz_…` başlığıyla, bir API anahtarı kullanarak gönderin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- APIKEY_ALL_BRANCHES_REQUIRED (403) — Bütün şubelere yetkili anahtar gerekli. Ne yapmalı: Portalda "bütün şubeler" kapsamlı bir anahtar oluşturun ve isteği onunla yineleyin.
- WEBHOOK_SUBSCRIPTION_NOT_FOUND (404) — Abonelik bulunamadı. Ne yapmalı: Abonelik kimliğini abonelik listesinden alın.
- FLOW_LIMIT (409) — Yayındaki akış sınırına ulaşıldı. Ne yapmalı: Kullanmadığınız abonelikleri ya da akışları kapatın veya silin, ardından isteği yineleyin.
- NOT_PUBLISHED (409) — Abonelik akışı yayında değil. Ne yapmalı: Aboneliği silip yeniden oluşturun; sorun sürerse destekle iletişime geçin.
- REPUBLISH_REQUIRED (409) — Abonelik akışı yeniden yayın bekliyor. Ne yapmalı: Aboneliği silip aynı olaylarla yeniden oluşturun.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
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
| `subscription` | `object` | evet | — |
| `subscription.id` | `string` | evet | — |
| `subscription.urlOrigin` | `string` | evet | Hedefin kökeni (şema + sunucu + port). |
| `subscription.urlPathMasked` | `string` | evet | Maskeli yol; tam adres (yol/sorgu) hiçbir yanıtta dönmez. |
| `subscription.events` | `string[]` | evet | — |
| `subscription.status` | `string` | evet | Değerler: `active`, `disabled`, `unhealthy` |
| `subscription.description` | `string` | hayır | — |
| `subscription.createdAt` | `string` | evet | — |
| `subscription.flowIds` | `string[]` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/webhooks/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/enable" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "subscription": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "urlOrigin": "örnek",
    "urlPathMasked": "örnek",
    "events": [
      "örnek"
    ],
    "status": "active",
    "description": "örnek",
    "createdAt": "2026-12-01T09:00:00Z",
    "flowIds": [
      "örnek"
    ]
  }
}
```

Sayfa: https://docs.belgeniz.com/webhooks/enable/
