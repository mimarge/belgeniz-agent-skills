# Logoyu getir

`GET /v1/branding/logo`

- İşlem kimliği: `getBrandingLogo`
- Alan: Marka
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branding/logo/

Etkin logoyu ve firma ile etkin şube düzeyindeki logo kayıtlarını döner.

Şube logosu firma logosunu ezer. Etkin şube `X-Branch` başlığından, yoksa anahtarın varsayılan ya da tek şubesinden belirlenir; şube belirlenemezse yalnız firma logosu döner. Baytlar içerik ucundan indirilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Logo görünümü. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Logo kayıtları okunamadı.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `branchId` | `string \| null` | evet | İsteğin etkin şubesi; belirlenemiyorsa null (yalnız firma logosu okunur). |
| `effective` | `object \| null` | evet | Belgelerde kullanılan logo: şube logosu varsa o, yoksa firma logosu; ikisi de yoksa null. |
| `effective.id` | `string` | hayır | Logo kimliği; içerik değişince (yeni yükleme) yeni kimlik verilir. |
| `effective.level` | `string` | hayır | `company`: firma logosu, `branch`: şube logosu. Değerler: `company`, `branch` |
| `effective.branchId` | `string \| null` | hayır | Şube logosunun şubesi; firma logosunda null. |
| `effective.contentType` | `string` | hayır | İçerikten belirlenen tür. Değerler: `image/png`, `image/svg+xml`, `image/webp` |
| `effective.width` | `integer` | hayır | Piksel genişlik (SVG'de kök elemandan). |
| `effective.height` | `integer` | hayır | — |
| `effective.byteSize` | `integer` | hayır | Saklanan dosyanın bayt boyutu (PNG yeniden kodlandığı için yüklenenden farklı olabilir). |
| `effective.sha256` | `string` | hayır | Saklanan baytların SHA-256 özeti (64 onaltılık); içerik ucunun `ETag` değeri. |
| `effective.placement` | `object` | hayır | Belgedeki yerleşim; kaydedilmemiş alan varsayılan değerle döner. |
| `effective.placement.scale` | `number` | evet | Ölçek (0.5–1). |
| `effective.placement.offsetX` | `integer` | evet | Yatay kayma (piksel). |
| `effective.placement.offsetY` | `integer` | evet | Dikey kayma (piksel). |
| `effective.createdAt` | `string` | hayır | Yükleme anı (ISO 8601). |
| `company` | `object \| null` | evet | Firma logosu; yoksa null. |
| `company.id` | `string` | hayır | Logo kimliği; içerik değişince (yeni yükleme) yeni kimlik verilir. |
| `company.level` | `string` | hayır | `company`: firma logosu, `branch`: şube logosu. Değerler: `company`, `branch` |
| `company.branchId` | `string \| null` | hayır | Şube logosunun şubesi; firma logosunda null. |
| `company.contentType` | `string` | hayır | İçerikten belirlenen tür. Değerler: `image/png`, `image/svg+xml`, `image/webp` |
| `company.width` | `integer` | hayır | Piksel genişlik (SVG'de kök elemandan). |
| `company.height` | `integer` | hayır | — |
| `company.byteSize` | `integer` | hayır | Saklanan dosyanın bayt boyutu (PNG yeniden kodlandığı için yüklenenden farklı olabilir). |
| `company.sha256` | `string` | hayır | Saklanan baytların SHA-256 özeti (64 onaltılık); içerik ucunun `ETag` değeri. |
| `company.placement` | `object` | hayır | Belgedeki yerleşim; kaydedilmemiş alan varsayılan değerle döner. |
| `company.placement.scale` | `number` | evet | Ölçek (0.5–1). |
| `company.placement.offsetX` | `integer` | evet | Yatay kayma (piksel). |
| `company.placement.offsetY` | `integer` | evet | Dikey kayma (piksel). |
| `company.createdAt` | `string` | hayır | Yükleme anı (ISO 8601). |
| `branch` | `object \| null` | evet | Etkin şubenin logosu; yoksa null. |
| `branch.id` | `string` | hayır | Logo kimliği; içerik değişince (yeni yükleme) yeni kimlik verilir. |
| `branch.level` | `string` | hayır | `company`: firma logosu, `branch`: şube logosu. Değerler: `company`, `branch` |
| `branch.branchId` | `string \| null` | hayır | Şube logosunun şubesi; firma logosunda null. |
| `branch.contentType` | `string` | hayır | İçerikten belirlenen tür. Değerler: `image/png`, `image/svg+xml`, `image/webp` |
| `branch.width` | `integer` | hayır | Piksel genişlik (SVG'de kök elemandan). |
| `branch.height` | `integer` | hayır | — |
| `branch.byteSize` | `integer` | hayır | Saklanan dosyanın bayt boyutu (PNG yeniden kodlandığı için yüklenenden farklı olabilir). |
| `branch.sha256` | `string` | hayır | Saklanan baytların SHA-256 özeti (64 onaltılık); içerik ucunun `ETag` değeri. |
| `branch.placement` | `object` | hayır | Belgedeki yerleşim; kaydedilmemiş alan varsayılan değerle döner. |
| `branch.placement.scale` | `number` | evet | Ölçek (0.5–1). |
| `branch.placement.offsetX` | `integer` | evet | Yatay kayma (piksel). |
| `branch.placement.offsetY` | `integer` | evet | Dikey kayma (piksel). |
| `branch.createdAt` | `string` | hayır | Yükleme anı (ISO 8601). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branding/logo" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "effective": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "level": "company",
    "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "contentType": "image/png",
    "width": 1,
    "height": 1,
    "byteSize": 1,
    "sha256": "örnek",
    "placement": {
      "scale": 1,
      "offsetX": 1,
      "offsetY": 1
    },
    "createdAt": "2026-12-01T09:00:00Z"
  },
  "company": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "level": "company",
    "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "contentType": "image/png",
    "width": 1,
    "height": 1,
    "byteSize": 1,
    "sha256": "örnek",
    "placement": {
      "scale": 1,
      "offsetX": 1,
      "offsetY": 1
    },
    "createdAt": "2026-12-01T09:00:00Z"
  },
  "branch": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "level": "company",
    "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "contentType": "image/png",
    "width": 1,
    "height": 1,
    "byteSize": 1,
    "sha256": "örnek",
    "placement": {
      "scale": 1,
      "offsetX": 1,
      "offsetY": 1
    },
    "createdAt": "2026-12-01T09:00:00Z"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/branding/logo/
