# Yönlendirme kurallarını listele

`GET /v1/routing-rules`

- İşlem kimliği: `getRoutingRules`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/routing-rules/

Firmanın gelen belge yönlendirme kurallarını motorun değerlendirme sırasıyla listeler.

İlk eşleşen kural kazanır; sıra öncelik, sonra oluşturma zamanıdır. Kural kümesi firma düzlemindedir: `X-Branch` başlığı listeyi ya da kuralı daraltmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kurallar. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `rules` | `object[]` | evet | Motorun değerlendirme sırasıyla (öncelik, oluşturma zamanı, kimlik). |
| `rules.id` | `string` | evet | Kuralın kimliği. |
| `rules.name` | `string` | evet | — |
| `rules.priority` | `integer` | evet | Küçük değer önce değerlendirilir; eşitlikte önce oluşturulan kural önce gelir. |
| `rules.condition` | `object` | evet | Koşul ağacı: `{all:[…]}`, `{any:[…]}` grupları ya da tek karşılaştırma. Derinlik, düğüm, grup genişliği ve değer uzunluğu sınırları kural alanları ucunun `limits` alanındadır. |
| `rules.condition.all` | `any[]` | hayır | Bütün alt koşullar sağlanmalı (VE). |
| `rules.condition.any` | `any[]` | hayır | En az bir alt koşul sağlanmalı (VEYA). |
| `rules.condition.field` | `string ("note")` | hayır | — |
| `rules.condition.op` | `string ("contains")` | hayır | — |
| `rules.condition.value` | `string` | hayır | Karşılaştırılan değer (en fazla 256 karakter; büyük/küçük harf ve Türkçe I/ı/İ/i ayrımı önemsenmez). |
| `rules.condition.min` | `string \| null` | hayır | Alt sınır (dahil); `null` = sınırsız. |
| `rules.condition.max` | `string \| null` | hayır | Üst sınır (dahil); `null` = sınırsız. İki uçtan en az biri verilmelidir. |
| `rules.condition.scheme` | `string` | hayır | Taraf kimlik şeması (ör. `MUSTERINO`). |
| `rules.condition.part` | `string` | hayır | Değerler: `id`, `documentType`, `documentTypeCode` |
| `rules.targetBranchId` | `string` | evet | — |
| `rules.targetBranchName` | `string \| null` | evet | — |
| `rules.enabled` | `boolean` | evet | — |
| `rules.createdAt` | `string` | evet | ISO 8601 zaman damgası. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/routing-rules" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "rules": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "priority": 1,
      "condition": {
        "all": []
      },
      "targetBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "targetBranchName": "örnek",
      "enabled": true,
      "createdAt": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/routing-rules/
