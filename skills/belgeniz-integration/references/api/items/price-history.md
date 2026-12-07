# Kalem fiyat geçmişi

`GET /v1/items/{id}/price-history`

- İşlem kimliği: `getItemsByIdPriceHistory`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/price-history/

Kalemin belgelerdeki satış ya da alış birim fiyatlarını yeniden eskiye listeler.

Kapsam parametresi yoktur. `kind=purchase` (alış fiyatı) için `item:view_cost` izni de gerekir. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `kind` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Fiyat kayıtları. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: `kind=purchase` istendi ama anahtarda `item:view_cost` izni yok; gövdede `permission` döner.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `item_id` | `string` | evet | — |
| `kind` | `string` | evet | Değerler: `sale`, `purchase` |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.branch_id` | `string \| null` | evet | — |
| `items.unit_price` | `string` | evet | — |
| `items.currency` | `string` | evet | — |
| `items.source` | `string` | evet | — |
| `items.document_id` | `string \| null` | evet | — |
| `items.line_no` | `integer \| null` | evet | — |
| `items.party_id` | `string \| null` | evet | — |
| `items.recorded_at` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/price-history" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "kind": "sale",
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "unit_price": "örnek",
      "currency": "TRY",
      "source": "örnek",
      "document_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "line_no": 1,
      "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "recorded_at": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/price-history/
