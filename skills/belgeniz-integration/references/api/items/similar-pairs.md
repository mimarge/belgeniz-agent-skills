# Benzer kalem çiftleri

`GET /v1/item-reports/similar-items`

- İşlem kimliği: `getItemReportsSimilarItems`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:merge`
- Ortam: Test ve canlı
- Sayfa: /api/items/similar-pairs/

Firmadaki kalemler arasında adı birbirine benzeyen çiftleri (birleştirme önerisi) listeler.

`threshold` 0,5–0,95 arası benzerlik eşiği; `limit` en çok 500 çift. Model kalemler ve aynı ailenin varyantları çift oluşturmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `threshold` | query | `number` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Benzer çiftler. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `threshold` | `number` | evet | — |
| `truncated` | `boolean` | evet | Çift sayısı `limit` ile kesildi. |
| `pairs` | `object[]` | evet | — |
| `pairs.score` | `number` | evet | — |
| `pairs.a` | `object` | evet | — |
| `pairs.a.id` | `string` | evet | — |
| `pairs.a.code` | `string` | evet | — |
| `pairs.a.name` | `string` | evet | — |
| `pairs.a.kind` | `string` | evet | — |
| `pairs.a.base_unit` | `string` | evet | — |
| `pairs.b` | `object` | evet | — |
| `pairs.b.id` | `string` | evet | — |
| `pairs.b.code` | `string` | evet | — |
| `pairs.b.name` | `string` | evet | — |
| `pairs.b.kind` | `string` | evet | — |
| `pairs.b.base_unit` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/item-reports/similar-items" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "threshold": 1,
  "truncated": true,
  "pairs": [
    {
      "score": 1,
      "a": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "code": "örnek",
        "name": "örnek",
        "kind": "örnek",
        "base_unit": "örnek"
      },
      "b": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "code": "örnek",
        "name": "örnek",
        "kind": "örnek",
        "base_unit": "örnek"
      }
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/similar-pairs/
