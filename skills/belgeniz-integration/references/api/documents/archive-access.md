# Arşiv erişim özeti

`GET /v1/documents/{id}/archive-access`

- İşlem kimliği: `getDocumentsByIdArchiveAccess`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/archive-access/

Belgenin paylaşılan arşiv bağlantısından kaç kez sunulduğunu ya da reddedildiğini ve son erişimi döner.

Son erişimin IP adresi maskelenmiş döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Erişim özeti. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok ya da anahtarın etkin şubesinde değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `served` | `integer` | evet | — |
| `rejected` | `integer` | evet | — |
| `firstAccessAt` | `string \| null` | evet | — |
| `lastAccess` | `object \| null` | evet | — |
| `lastAccess.at` | `string` | hayır | — |
| `lastAccess.outcome` | `string` | hayır | Değerler: `served`, `denied` |
| `lastAccess.client` | `string \| null` | hayır | — |
| `lastAccess.ip` | `string \| null` | hayır | Maskelenmiş IP adresi. |
| `lastAccess.label` | `string \| null` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/archive-access" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "served": 1,
  "rejected": 1,
  "firstAccessAt": "2026-12-01T09:00:00Z",
  "lastAccess": {
    "at": "örnek",
    "outcome": "served",
    "client": "örnek",
    "ip": "örnek",
    "label": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/archive-access/
