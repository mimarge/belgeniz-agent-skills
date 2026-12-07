# Carileri listele

`GET /v1/parties`

- İşlem kimliği: `getParties`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view`, `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft` ya da `payment:record`
- Ortam: Test ve canlı
- Sayfa: /api/parties/list/

Carileri bakiye özetleriyle listeler; ada ya da VKN/TCKN parçasına göre arar, etikete göre süzer.

Varsayılan sıra ada göredir ve `total` toplam eşleşmeyi verir. Toplu tarama için `sort=id` ile `cursor` (önceki sayfanın `next_cursor` değeri) kullanın; bu kipte `total` null döner. Alanlar ve bakiyeler isteğin kapsamından okunur; bakiye ve limit alanları anahtarda mali görme izni yoksa yanıtta yer almaz. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `q` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `scope` | query | `string` | hayır | — |
| `sort` | query | `string` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `last_seen_before` | query | `string` | hayır | — |
| `ids` | query | `string` | hayır | — |
| `tag` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Cari listesi. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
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
| `total` | `integer \| null` | evet | `sort=id` taramasında null. |
| `next_cursor` | `string \| null` | evet | — |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `ledger_scope.partial` | `boolean` | evet | — |
| `ledger_scope.excluded_branch_count` | `integer` | evet | — |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.name` | `string \| null` | evet | — |
| `items.identity` | `object` | evet | VKN/TCKN ve geçerliliği. |
| `items.identity.scheme` | `string` | evet | — |
| `items.identity.value` | `string` | evet | — |
| `items.identity.valid` | `boolean` | evet | — |
| `items.tax_office` | `string \| null` | evet | — |
| `items.credit_limit` | `string \| null` | hayır | Kapsamın kredi limiti; mali görme izni yoksa alan yok. |
| `items.city` | `string \| null` | evet | — |
| `items.city_subdivision` | `string \| null` | evet | — |
| `items.last_seen_at` | `string \| null` | evet | — |
| `items.branch_ids` | `string[]` | evet | — |
| `items.tags` | `object[]` | evet | — |
| `items.tags.id` | `string` | evet | — |
| `items.tags.name` | `string` | evet | — |
| `items.tags.color` | `string` | evet | — |
| `items.stats` | `object` | hayır | Bakiye özetleri; mali görme izni yoksa alan yok. |
| `items.credit` | `object \| null` | hayır | — |
| `items.resolution` | `object` | evet | Alanların hangi katmandan geldiği. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "total": 1,
  "next_cursor": "örnek",
  "ledger_scope": {
    "kind": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sole_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "partial": true,
    "excluded_branch_count": 1
  },
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "identity": {
        "scheme": "örnek",
        "value": "örnek",
        "valid": true
      },
      "tax_office": "örnek",
      "credit_limit": "örnek",
      "city": "örnek",
      "city_subdivision": "örnek",
      "last_seen_at": "2026-12-01T09:00:00Z",
      "branch_ids": [
        "örnek"
      ],
      "tags": [
        {}
      ],
      "stats": {},
      "credit": {}
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/list/
