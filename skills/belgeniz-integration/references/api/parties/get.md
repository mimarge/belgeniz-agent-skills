# Cariyi getir

`GET /v1/parties/{id}`

- İşlem kimliği: `getPartiesById`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view`, `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft` ya da `payment:record`
- Ortam: Test ve canlı
- Sayfa: /api/parties/get/

Carinin kapsamdaki bilgilerini, adreslerini, tanımlayıcılarını, kişilerini ve bakiye özetini döner.

`preferred_einvoice_profile` carinin varsayılan e-Fatura profilidir (ana kayıt alanı, her kapsamda aynı); null "Otomatik" demektir: profil gönderimde firma ayarından seçilir. `edit` bu kapsamdan yapılacak düzenlemenin hangi katmana gideceğini söyler. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (listede `id`, UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Cari ayrıntısı. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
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
| `id` | `string` | evet | — |
| `name` | `string \| null` | evet | — |
| `identity` | `object` | evet | VKN/TCKN ve geçerliliği. |
| `identity.scheme` | `string` | evet | — |
| `identity.value` | `string` | evet | — |
| `identity.valid` | `boolean` | evet | — |
| `tax_office` | `string \| null` | evet | — |
| `email` | `string \| null` | evet | — |
| `phone` | `string \| null` | evet | — |
| `last_seen_at` | `string \| null` | evet | — |
| `addresses` | `object[]` | evet | — |
| `addresses.id` | `string` | evet | — |
| `addresses.street_name` | `string \| null` | evet | — |
| `addresses.building_name` | `string \| null` | evet | — |
| `addresses.building_number` | `string \| null` | evet | — |
| `addresses.room` | `string \| null` | evet | — |
| `addresses.city_subdivision` | `string \| null` | evet | — |
| `addresses.city` | `string \| null` | evet | — |
| `addresses.postal_zone` | `string \| null` | evet | — |
| `addresses.country` | `string \| null` | evet | — |
| `addresses.is_default` | `boolean` | evet | — |
| `addresses.last_seen_at` | `string` | evet | — |
| `identifiers` | `object[]` | evet | — |
| `identifiers.id` | `string` | evet | — |
| `identifiers.scheme` | `string` | evet | — |
| `identifiers.value` | `string` | evet | — |
| `identifiers.source` | `string` | evet | — |
| `identifiers.apply_to_documents` | `boolean` | evet | — |
| `identifiers.document_eligible` | `boolean` | evet | — |
| `contacts` | `object[]` | evet | — |
| `credit_limit` | `string \| null` | hayır | — |
| `tags` | `object[]` | evet | — |
| `tags.id` | `string` | evet | — |
| `tags.name` | `string` | evet | — |
| `tags.color` | `string` | evet | — |
| `doc_count` | `integer` | evet | — |
| `tx_count` | `integer` | evet | — |
| `bucket_siblings` | `object[]` | evet | — |
| `ledger_scope` | `object` | evet | Yanıtın kapsamı. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `ledger_scope.partial` | `boolean` | evet | — |
| `ledger_scope.excluded_branch_count` | `integer` | evet | — |
| `stats` | `object` | hayır | Bakiye özetleri; mali görme izni yoksa alan yok. |
| `credit` | `object \| null` | hayır | — |
| `resolution` | `object` | evet | Alanların hangi katmandan geldiği. |
| `edit` | `object \| null` | evet | Bu kapsamdan yapılan düzenlemenin katmanı. |
| `edit.layer` | `string` | hayır | Değerler: `branch`, `master` |
| `edit.branch_id` | `string \| null` | hayır | — |
| `edit.align_branch_id` | `string \| null` | hayır | — |
| `preferred_einvoice_profile` | `string \| null` | evet | Carinin varsayılan e-Fatura profili (ana kayıt; her kapsamda aynı). null = tercih yok (Otomatik). |
| `preferred_alias` | `object` | evet | Tercih edilen e-Fatura etiketi (şube katmanı). |
| `relations` | `object \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "name": "örnek",
  "identity": {
    "scheme": "örnek",
    "value": "örnek",
    "valid": true
  },
  "tax_office": "örnek",
  "email": "örnek",
  "phone": "örnek",
  "last_seen_at": "2026-12-01T09:00:00Z",
  "addresses": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "street_name": "örnek",
      "building_name": "örnek",
      "building_number": "örnek",
      "room": "örnek",
      "city_subdivision": "örnek",
      "city": "örnek",
      "postal_zone": "örnek",
      "country": "örnek",
      "is_default": true,
      "last_seen_at": "2026-12-01T09:00:00Z"
    }
  ],
  "identifiers": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "scheme": "örnek",
      "value": "örnek",
      "source": "örnek",
      "apply_to_documents": true,
      "document_eligible": true
    }
  ],
  "contacts": [
    {}
  ],
  "credit_limit": "örnek",
  "tags": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "color": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/get/
