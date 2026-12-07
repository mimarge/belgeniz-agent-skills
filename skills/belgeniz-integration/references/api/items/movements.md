# Kalem hareketleri

`GET /v1/items/{id}/movements`

- İşlem kimliği: `getItemsByIdMovements`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/movements/

Kalemin dönem içindeki stok hareketlerini açılış ve kapanışıyla ekstre olarak döner.

Bağlı kalemde yalnız kalemin kendi satırları, ana kalemde bağlıların satırları da gelir. `include_uncounted=true` sayılmayan satırları gerekçesiyle ekler. Döviz kuru çözülemezse hata dönmez; etkilenen hareketler `cost_notice.rates_unresolved` içinde bildirilir. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `include_uncounted` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Hareket ekstresi. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- PERIOD_INVALID (400) — Tarih takvimde yok. Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin. Bu uçta: `from` ya da `to` gerçek bir takvim günü değil (YYYY-MM-DD) ya da başlangıç bitişten sonra.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` (firma geneli) için anahtarda firma yönetimi izni gerekir.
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
| `stock_item_id` | `string` | evet | Stoğun tutulduğu kalem (bağlı kalemde ana kalem). |
| `base_unit` | `string` | evet | — |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı: şube ya da firma geneli. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `period` | `object` | evet | Dönem (verilmeyen uç `null`). |
| `period.from` | `string \| null` | evet | — |
| `period.to` | `string \| null` | evet | — |
| `cost_currency` | `string` | hayır | Maliyet para birimi (TRY). `item:view_cost` izni yoksa yanıtta yer almaz. |
| `cost_notice` | `object` | hayır | Döviz kuru çözülemeyen hareketler (değer yaklaşık). `item:view_cost` izni yoksa yanıtta yer almaz. |
| `cost_notice.rates_unresolved` | `any` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/movements" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "stock_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "base_unit": "örnek",
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  },
  "period": {
    "from": "örnek",
    "to": "örnek"
  },
  "cost_currency": "TRY",
  "cost_notice": {
    "rates_unresolved": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/items/movements/
