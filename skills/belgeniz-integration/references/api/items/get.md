# Kalem getir

`GET /v1/items/{id}`

- İşlem kimliği: `getItemsById`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/get/

Bir kalemin kartını, bakiyesini, stok değerini, şube kırılımını, varyant ve bağlı kalemlerini döner.

Bağlı (ana kaleme bağlanmış) kalemin stoğu ana kalemde toplanır: bu kalemde bakiye alanları boş, `rolled_into` dolu döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). Biçimi bozuk kimlik bulunamayan kalem gibi yanıtlanır. |
| `scope` | query | `string` | hayır | — |
| `as_of` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kalem ayrıntısı. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `scope=branch` istendi ama etkin şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- PERIOD_INVALID (400) — Tarih takvimde yok. Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin. Bu uçta: `as_of` (listede ayrıca `idle_before`) biçimce gün olup takvimde yoksa (ör. 30 Şubat).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` (firma geneli stok) için anahtarda firma yönetimi izni gerekir.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kimlik firmada yok ya da UUID biçiminde değil.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `item` | `object` | evet | — |
| `item.id` | `string` | evet | — |
| `item.code` | `string` | evet | — |
| `item.name` | `string` | evet | — |
| `item.kind` | `string` | evet | — |
| `item.base_unit` | `string` | evet | — |
| `item.vat_rate` | `string \| null` | evet | — |
| `item.sale_price` | `string \| null` | evet | Satış fiyatı, KDV hariç, ana birim başına. |
| `item.sale_price_currency` | `string \| null` | evet | — |
| `item.code_conflict` | `boolean` | evet | — |
| `item.created_from` | `string \| null` | evet | — |
| `item.code_on_document` | `boolean` | evet | — |
| `item.code_document_target` | `string \| null` | evet | — |
| `item.withholding_tax_code` | `string \| null` | evet | — |
| `item.gtip_no` | `string \| null` | evet | — |
| `item.archived_at` | `string \| null` | evet | — |
| `item.master_item_id` | `string \| null` | evet | — |
| `item.model_item_id` | `string \| null` | evet | — |
| `item.created_at` | `string` | evet | — |
| `item.updated_at` | `string` | evet | — |
| `item.flag` | `object \| null` | evet | Gözden geçirme işareti (bilgi amaçlı). |
| `item.is_model` | `boolean` | evet | — |
| `item.variant_values` | `object[]` | evet | — |
| `item.tags` | `object[]` | evet | — |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı: şube ya da firma geneli. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `as_of` | `string \| null` | evet | — |
| `rolled_into` | `object \| null` | evet | Bağlı kalemde stoğun toplandığı ana kalem; değilse null. |
| `balance` | `object \| null` | evet | — |
| `cost` | `object \| null` | hayır | Stok değeri; bağlı ya da hizmet kaleminde null. `item:view_cost` izni yoksa yanıtta yer almaz. |
| `gross_margin` | `object \| null` | hayır | Son 12 ayın brüt marjı; bağlı ya da hizmet kaleminde null. `item:view_cost` izni yoksa yanıtta yer almaz. |
| `cost_notice` | `object` | hayır | Döviz kuru çözülemeyen hareketler (stok değeri yaklaşık). `item:view_cost` izni yoksa yanıtta yer almaz. |
| `cost_notice.rates_unresolved` | `any` | evet | — |
| `movement_count` | `integer` | evet | — |
| `last_purchase` | `any` | hayır | Son alış. `item:view_cost` izni yoksa yanıtta yer almaz. |
| `last_sale` | `any` | evet | — |
| `warnings` | `object` | evet | — |
| `branches` | `object[]` | evet | — |
| `linked_items` | `object[]` | evet | — |
| `variants` | `object[]` | evet | — |
| `model` | `object \| null` | evet | — |
| `aliases` | `object[]` | evet | — |
| `conversions` | `object[]` | evet | — |
| `attributes` | `object[]` | evet | — |
| `branch_settings` | `object[]` | evet | — |
| `min_stock` | `object[]` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "item": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "code": "örnek",
    "name": "örnek",
    "kind": "örnek",
    "base_unit": "örnek",
    "vat_rate": "örnek",
    "sale_price": "örnek",
    "sale_price_currency": "TRY",
    "code_conflict": true,
    "created_from": "örnek",
    "code_on_document": true,
    "code_document_target": "örnek"
  },
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  },
  "as_of": "örnek",
  "rolled_into": {},
  "balance": {},
  "cost": {},
  "gross_margin": {},
  "cost_notice": {
    "rates_unresolved": "örnek"
  },
  "movement_count": 1,
  "last_purchase": "örnek",
  "last_sale": "örnek",
  "warnings": {}
}
```

Sayfa: https://docs.belgeniz.com/api/items/get/
