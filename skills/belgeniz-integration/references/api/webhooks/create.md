# Webhook aboneliği oluştur

`POST /v1/webhooks`

- İşlem kimliği: `postWebhooks`
- Alan: Webhook abonelikleri
- Kademe: Temel
- Gereken izin: `webhook:manage`
- Ortam: Test ve canlı
- Sayfa: /webhooks/create/

Webhook aboneliği oluşturur; imza sırrı (`whsec_…`) YALNIZ bu yanıtta bir kez döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `url` | `string` | evet | https hedefi (port 443 ya da 8443); iç/ayrılmış ağ adresi reddedilir (422 WEBHOOK_TARGET_BLOCKED). |
| `events` | `string[]` | evet | Abone olunacak olaylar (GET /v1/webhooks/events); tekrarlar ayıklanır. |
| `description` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Abonelik oluşturuldu. |

## Hatalar

- APIKEY_REQUIRED (400) — API anahtarı gerekli. Ne yapmalı: İsteği `Authorization: Bearer bz_…` başlığıyla, bir API anahtarı kullanarak gönderin.
- CONNECTION_INVALID (400) — Webhook adresi geçersiz. Ne yapmalı: Tam bir https adresi verin ve isteği yineleyin.
- INVALID_INPUT (400) — Abonelik girdisi geçersiz. Ne yapmalı: Olay sayısını ve açıklama uzunluğunu sınırlar içine getirip isteği yineleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- APIKEY_ALL_BRANCHES_REQUIRED (403) — Bütün şubelere yetkili anahtar gerekli. Ne yapmalı: Portalda "bütün şubeler" kapsamlı bir anahtar oluşturun ve isteği onunla yineleyin.
- EDITOR_LACKS (403) — Anahtarda akış oluşturma izinleri eksik. Ne yapmalı: Anahtara otomasyon tetik ve eylem izinlerini verin, ardından isteği yineleyin.
- PUBLISHER_LACKS (403) — Anahtarda akış yayınlama yetkisi yok. Ne yapmalı: Anahtara otomasyon rolünü ve tetik izinlerini verin, ardından isteği yineleyin.
- FLOW_LIMIT (409) — Yayındaki akış sınırına ulaşıldı. Ne yapmalı: Kullanmadığınız abonelikleri ya da akışları kapatın veya silin, ardından isteği yineleyin.
- WEBHOOK_SUBSCRIPTION_CONFLICT (409) — Abonelik eşzamanlı kayıtla çakıştı. Ne yapmalı: Abonelik listesini okuyun; kayıt yoksa isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- PUBLISHER_SCOPE_LACKS (422) — Anahtarın kapsamı akışı karşılamıyor. Ne yapmalı: Anahtarın kapsamını genişletin ya da yeterli kapsamlı bir anahtarla isteği yineleyin.
- WEBHOOK_EVENT_NOT_VISIBLE (422) — Olay için görme izni yok. Ne yapmalı: Anahtara yanıttaki `anyOf` izinlerinden en az birini verin ve aboneliği yeniden oluşturun. Bu uçta: Gövdedeki `events` dizisi görülemeyen her olay için `type` ve anahtara verilmesi gereken izin seçeneklerini (`anyOf`, en az biri yeterli) taşır.
- WEBHOOK_EVENT_UNKNOWN (422) — Olay türü tanınmıyor. Ne yapmalı: Olay adlarını olay kataloğundan alıp isteği yineleyin.
- WEBHOOK_TARGET_BLOCKED (422) — Webhook hedefi engellendi. Ne yapmalı: İnternetten erişilebilen, 443 ya da 8443 portlu bir https adresi verin.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın.
- AUTOMATION_AUTH_FAILED (502) — Webhook işlemi yetkilendirilemedi. Ne yapmalı: Sorun sürerse istek zamanıyla birlikte destekle iletişime geçin.
- AUTOMATION_BAD_RESPONSE (502) — Webhook işleminin sonucu okunamadı. Ne yapmalı: Kaydın durumunu okuyarak denetleyin; sorun sürerse destekle iletişime geçin.
- AUTOMATION_UNAVAILABLE (503) — Webhook işlemleri geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- CORE_UNAVAILABLE (503) — Firma bilgisi geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- SECRETS_UNAVAILABLE (503) — İmza sırları bu ortamda kullanılamıyor. Ne yapmalı: Destekle iletişime geçin.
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
| `signingSecret` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/webhooks" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "örnek",
    "events": [
      "örnek"
    ]
  }'
```

## Örnek yanıt

`HTTP 201`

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
  },
  "signingSecret": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/webhooks/create/
