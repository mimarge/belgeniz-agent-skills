# Tanım kataloğu

`GET /v1/edocuments/definitions/snapshot`

- İşlem kimliği: `getEdocumentsDefinitionsSnapshot`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/definitions/

Taslak hazırlarken kullanılan vergi, tevkifat, muafiyet, birim ve para birimi tanımlarını sürüm numarasıyla döner.

Katalog firmaya özgü değildir; `version` değişmedikçe içerik aynıdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Tanım kataloğu. |

## Hatalar

- CATALOG_UNAVAILABLE (503) — Tanım kataloğu okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; bu arada elinizdeki son katalog sürümünü kullanabilirsiniz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `data` | `object` | evet | — |
| `data.taxes` | `object[]` | evet | — |
| `data.withholdingTaxes` | `object[]` | evet | — |
| `data.exemptions` | `object[]` | evet | — |
| `data.units` | `object[]` | evet | — |
| `data.currencies` | `object[]` | evet | — |
| `data.version` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/edocuments/definitions/snapshot" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "data": {
    "taxes": [
      {}
    ],
    "withholdingTaxes": [
      {}
    ],
    "exemptions": [
      {}
    ],
    "units": [
      {}
    ],
    "currencies": [
      {}
    ],
    "version": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/definitions/
