# Stok hareket raporu

`GET /v1/item-reports/movements`

- İşlem kimliği: `getItemReportsMovements`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:view`
- Ortam: Test ve canlı
- Sayfa: /api/items/movement-report/

Firma ya da şube genelinde stok hareket satırlarını kalem, cari, tür ve yöne göre süzerek listeler.

`type` virgüllü belge türü listesidir (EFATURA, EARSIV, EIRSALIYE, EMM, ESMM, ADJUSTMENT). Sayfalı (`limit` en çok 5000). Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `item_id` | query | `string` | hayır | — |
| `party_id` | query | `string` | hayır | — |
| `type` | query | `string` | hayır | — |
| `direction` | query | `string` | hayır | — |
| `state` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Hareket raporu. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- PERIOD_INVALID (400) — Tarih takvimde yok. Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin. Bu uçta: `from` ya da `to` gerçek bir takvim günü değil (YYYY-MM-DD) ya da başlangıç bitişten sonra.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Sorgu şemaya uymuyor ya da `type` listesinde tanımsız tür var.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` (firma geneli) için anahtarda firma yönetimi izni gerekir.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: `item_id` ile verilen kalem firmada yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı: şube ya da firma geneli. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `period` | `object` | evet | Dönem (verilmeyen uç `null`). |
| `period.from` | `string \| null` | evet | — |
| `period.to` | `string \| null` | evet | — |
| `total` | `integer` | evet | — |
| `totals` | `any` | evet | — |
| `parties` | `object[]` | evet | — |
| `rows` | `object[]` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/item-reports/movements" \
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
  "period": {
    "from": "örnek",
    "to": "örnek"
  },
  "total": 1,
  "totals": "örnek",
  "parties": [
    {}
  ],
  "rows": [
    {}
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/movement-report/
