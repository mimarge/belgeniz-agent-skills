# Kalemleri listele

`GET /v1/items`

- İşlem kimliği: `getItems`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/list/

Kalemleri stok bakiyesi, stok değeri ve uyarılarıyla listeler (arama, tür, arşiv ve etiket süzgeçli).

Bakiyeler etkin şubeye göre hesaplanır; `scope=company` firma genelini verir. `as_of` verilirse bakiyeler o günün sonuna göredir. Tüm kalemleri kararlı sırayla taramak için `sort=id` ile `next_cursor` imlecini kullanın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `q` | query | `string` | hayır | — |
| `kind` | query | `string` | hayır | — |
| `filter` | query | `string` | hayır | — |
| `archived` | query | `string` | hayır | — |
| `scope` | query | `string` | hayır | — |
| `as_of` | query | `string` | hayır | — |
| `sort` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `merge_for` | query | `string` | hayır | — |
| `attr` | query | `string \| string[]` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `idle_before` | query | `string` | hayır | — |
| `flagged` | query | `string` | hayır | — |
| `tag` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kalem sayfası ve kapsam. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `scope=branch` istendi ama etkin şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- PERIOD_INVALID (400) — Tarih takvimde yok. Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin. Bu uçta: `as_of` (listede ayrıca `idle_before`) biçimce gün olup takvimde yoksa (ör. 30 Şubat).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` (firma geneli stok) için anahtarda firma yönetimi izni gerekir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı: şube ya da firma geneli. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `as_of` | `string \| null` | evet | Bakiyelerin hesaplandığı gün; verilmediyse null (bugün). |
| `total` | `integer` | evet | Süzgeçlere uyan kalem sayısı (sayfalamadan bağımsız). |
| `next_cursor` | `string \| null` | evet | Sonraki sayfa imleci; yalnız `sort=id` ile, son sayfada null. |
| `cost_notice` | `object` | hayır | Döviz kuru çözülemeyen hareketler (stok değeri yaklaşık). `item:view_cost` izni yoksa yanıtta yer almaz. |
| `cost_notice.rates_unresolved` | `any` | evet | — |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.code` | `string` | evet | — |
| `items.name` | `string` | evet | — |
| `items.kind` | `string` | evet | — |
| `items.base_unit` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/items" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  },
  "as_of": "örnek",
  "total": 1,
  "next_cursor": "örnek",
  "cost_notice": {
    "rates_unresolved": "örnek"
  },
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "code": "örnek",
      "name": "örnek",
      "kind": "örnek",
      "base_unit": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/list/
