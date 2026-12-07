# Cari bakiyelerini listele

`GET /v1/parties/balances`

- İşlem kimliği: `getPartiesBalances`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view_financials`
- Ortam: Test ve canlı
- Sayfa: /api/parties/balances/

Carileri TL bakiyeleriyle listeler; borçlu, alacaklı, sıfır olmayan ya da limiti aşan carilere süzülebilir.

Bakiye 4 ondalık TL; + = cari size borçlu, − = siz cariye borçlusunuz. Varsayılan sıra `balance_desc`, sayfa 50 satır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | hayır | — |
| `balance` | query | `string` | hayır | — |
| `sort` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bakiyeler. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- OVER_LIMIT_BRANCH_ONLY (400) — Limit aşımı süzgeci yalnız şubede çalışır. Ne yapmalı: İsteği şube kapsamında (`scope` vermeden, gerekirse `X-Branch` ile) yineleyin. Bu uçta: `balance=over_limit` yalnız şube kapsamında çalışır; `scope=company` ya da etkin şubesiz anahtarla reddedilir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `ledger_scope.partial` | `boolean` | evet | — |
| `ledger_scope.excluded_branch_count` | `integer` | evet | — |
| `sort` | `string` | evet | — |
| `balance` | `string \| null` | evet | Uygulanan bakiye süzgeci; verilmediyse null. |
| `total` | `integer` | evet | — |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.name` | `string` | evet | — |
| `items.balance` | `string` | evet | TL bakiye, 4 ondalık; + = cari size borçlu, − = siz cariye borçlusunuz. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/balances" \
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
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "partial": true,
    "excluded_branch_count": 1
  },
  "sort": "örnek",
  "balance": "örnek",
  "total": 1,
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "balance": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/balances/
