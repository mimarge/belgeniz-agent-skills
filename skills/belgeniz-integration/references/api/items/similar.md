# Benzer kalemler

`GET /v1/items/{id}/similar`

- İşlem kimliği: `getItemsByIdSimilar`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/similar/

Kaleme adı benzeyen, bağlanmaya aday kalemleri benzerlik puanıyla listeler.

Bağlı, arşivlenmiş ve aynı model ailesindeki kalemler önerilmez. Yalnız öneridir; hiçbir şey değiştirmez. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Aday kalemler. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.code` | `string` | evet | — |
| `items.name` | `string` | evet | — |
| `items.kind` | `string` | evet | — |
| `items.base_unit` | `string` | evet | — |
| `items.score` | `number` | evet | Ad benzerliği (0–1, 3 ondalık). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/similar" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "code": "örnek",
      "name": "örnek",
      "kind": "örnek",
      "base_unit": "örnek",
      "score": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/similar/
