# Kural önerilerini al

`GET /v1/routing-rules/suggestions`

- İşlem kimliği: `getRoutingRulesSuggestions`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `routing:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/routing-suggestions/

Şube adreslerinin il ve ilçesinden yönlendirme kuralı önerileri üretir.

İl tek şubedeyse il kuralı, birden çok şubedeyse il ve ilçe kuralı önerilir; ayrışmayan ya da zaten kuralı olan koşul önerilmez. Öneri kaydedilmez. Yalnız bütün şubelere erişen anahtarla çağrılabilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Öneriler. |

## Hatalar

- MAIN_USER_ONLY (403) — Yalnız bütün şubelere erişen çağırana açık. Ne yapmalı: İsteği bütün şubelere erişen bir API anahtarıyla yineleyin. Bu uçta: Anahtar bütün şubelere erişmiyor; öneri bütün şubelerin adreslerini okur.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `suggestions` | `object[]` | evet | — |
| `suggestions.targetBranchId` | `string` | evet | — |
| `suggestions.targetBranchName` | `string` | evet | — |
| `suggestions.condition` | `object` | evet | Koşul ağacı: `{all:[…]}`, `{any:[…]}` grupları ya da tek karşılaştırma. Derinlik, düğüm, grup genişliği ve değer uzunluğu sınırları kural alanları ucunun `limits` alanındadır. |
| `suggestions.condition.all` | `any[]` | hayır | Bütün alt koşullar sağlanmalı (VE). |
| `suggestions.condition.any` | `any[]` | hayır | En az bir alt koşul sağlanmalı (VEYA). |
| `suggestions.condition.field` | `string ("note")` | hayır | — |
| `suggestions.condition.op` | `string ("contains")` | hayır | — |
| `suggestions.condition.value` | `string` | hayır | Karşılaştırılan değer (en fazla 256 karakter; büyük/küçük harf ve Türkçe I/ı/İ/i ayrımı önemsenmez). |
| `suggestions.condition.min` | `string \| null` | hayır | Alt sınır (dahil); `null` = sınırsız. |
| `suggestions.condition.max` | `string \| null` | hayır | Üst sınır (dahil); `null` = sınırsız. İki uçtan en az biri verilmelidir. |
| `suggestions.condition.scheme` | `string` | hayır | Taraf kimlik şeması (ör. `MUSTERINO`). |
| `suggestions.condition.part` | `string` | hayır | Değerler: `id`, `documentType`, `documentTypeCode` |
| `suggestions.name` | `string` | evet | Önerilen kural adı. |
| `suggestions.title` | `string` | evet | Önerinin okunabilir cümlesi. |
| `suggestions.basis` | `string` | evet | `city`: il tek şubede; `district`: il ortak, il+ilçe ayırıyor. Değerler: `city`, `district` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/routing-rules/suggestions" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "suggestions": [
    {
      "targetBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "targetBranchName": "örnek",
      "condition": {
        "all": []
      },
      "name": "örnek",
      "title": "örnek",
      "basis": "city"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/routing-suggestions/
