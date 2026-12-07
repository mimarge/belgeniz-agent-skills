# Belgenin şube geçmişi

`GET /v1/documents/{id}/branch-history`

- İşlem kimliği: `getDocumentsByIdBranchHistory`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/branch-history/

Belgenin bugünkü şubesini, ilk şubeye nasıl atandığını ve şubeler arası taşımalarını döner.

Şube adı yalnız anahtarın erişebildiği şubelerde dolu; diğerlerinde `name` null.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şube geçmişi. |

## Hatalar

- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok ya da kimlik bozuk.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `current` | `object` | evet | — |
| `current.id` | `string \| null` | evet | — |
| `current.name` | `string \| null` | evet | — |
| `origin` | `object` | evet | — |
| `origin.resolved_by` | `string \| null` | evet | — |
| `origin.direction` | `string` | evet | Değerler: `in`, `out` |
| `origin.at` | `string` | evet | — |
| `origin.branch` | `object` | evet | — |
| `origin.branch.id` | `string \| null` | evet | — |
| `origin.branch.name` | `string \| null` | evet | — |
| `origin.rule` | `object \| null` | evet | — |
| `origin.rule.id` | `string \| null` | hayır | — |
| `origin.rule.name` | `string \| null` | hayır | — |
| `origin.rule.deleted` | `boolean` | hayır | — |
| `moves` | `object[]` | evet | — |
| `moves.at` | `string` | evet | — |
| `moves.from` | `object` | evet | — |
| `moves.from.id` | `string \| null` | evet | — |
| `moves.from.name` | `string \| null` | evet | — |
| `moves.to` | `object` | evet | — |
| `moves.to.id` | `string \| null` | evet | — |
| `moves.to.name` | `string \| null` | evet | — |
| `moves.pool` | `boolean` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/branch-history" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "current": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "name": "örnek"
  },
  "origin": {
    "resolved_by": "RULE",
    "direction": "in",
    "at": "örnek",
    "branch": {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek"
    },
    "rule": {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "deleted": true
    }
  },
  "moves": [
    {
      "at": "örnek",
      "from": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek"
      },
      "to": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek"
      },
      "pool": true
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/branch-history/
