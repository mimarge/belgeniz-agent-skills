# Cari ekstresini getir

`GET /v1/parties/{id}/ledger`

- İşlem kimliği: `getPartiesByIdLedger`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view_financials`
- Ortam: Test ve canlı
- Sayfa: /api/parties/ledger/

Carinin dönem ekstresini açılış, kapanış bakiyesi ve satırlarıyla döner.

Dönem dışında kalan önceki satırlar açılışa devreder. Satır sayısı `limit`i aşarsa (`truncated: true`) eski satırlar açılışa katlanır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Ekstre. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- PERIOD_INVALID (400) — Tarih takvimde yok. Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin. Bu uçta: `from` ya da `to` takvimde olmayan bir günse ya da `from` `to`dan sonraysa döner.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `party_id` | `string` | evet | — |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `ledger_scope.partial` | `boolean` | evet | — |
| `ledger_scope.excluded_branch_count` | `integer` | evet | — |
| `summary` | `object` | evet | Cari özeti: `stats` ve `credit`. |
| `branches` | `object[]` | evet | — |
| `period` | `object` | evet | — |
| `period.from` | `string \| null` | evet | — |
| `period.to` | `string \| null` | evet | — |
| `opening_balance` | `string` | evet | Dönem başı TL bakiye (devreden), 2 ondalık. |
| `opening_currency_balances` | `object` | evet | — |
| `closing_balance` | `string` | evet | Dönem sonu TL bakiye, 2 ondalık. |
| `closing_currency_balances` | `object` | evet | Birim başına bakiye, 4 ondalık. |
| `truncated` | `boolean` | evet | Dönem satırları `limit`i aştı; öncesi açılışa katlandı. |
| `lines` | `object[]` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/ledger" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "partial": true,
    "excluded_branch_count": 1
  },
  "summary": {},
  "branches": [
    {}
  ],
  "period": {
    "from": "örnek",
    "to": "örnek"
  },
  "opening_balance": "örnek",
  "opening_currency_balances": {},
  "closing_balance": "örnek",
  "closing_currency_balances": {},
  "truncated": true,
  "lines": [
    {}
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/ledger/
