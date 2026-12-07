# Süzgeç değerlerini listele

`GET /v1/reports/filter-values`

- İşlem kimliği: `getReportsFilterValues`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/filter-values/

Bir süzgecin (şehir, döviz kuru, KDV oranı) verideki değerlerini kullanım sayısıyla döner.

Değerler seçilen veri kümesinden ve dönemden (`from`, `to`; YYYY-AA-GG) okunur; `q` metinle daraltır. Bilinmeyen sorgu parametresi reddedilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `dataset` | query | `string` | evet | — |
| `filter` | query | `string` | evet | — |
| `q` | query | `string` | hayır | — |
| `scope` | query | `string` | hayır | — |
| `from` | query | `string` | hayır | — |
| `to` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Süzgeç değerleri. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamlı (`scope=branch`, varsayılan) istekte etkin şube yok: `X-Branch` başlığını verin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir (sorgu parametreleri).
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma kapsamı (`scope=company`) anahtarda ayrıca `company:manage` ister.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Tarifteki veri ailesini görme izni anahtarda yok; gövdedeki `permission` eksik izni verir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `filter` | `string` | evet | Değerler: `party_city`, `rate`, `vat_rate` |
| `values` | `object[]` | evet | — |
| `values.value` | `string` | evet | — |
| `values.label` | `string` | evet | — |
| `values.count` | `integer` | evet | — |
| `truncated` | `boolean` | evet | Liste sınırda kesildiyse true; `q` ile daraltın. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/reports/filter-values?dataset=documents&filter=party_city" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "dataset": "documents",
  "filter": "party_city",
  "values": [
    {
      "value": "örnek",
      "label": "örnek",
      "count": 1
    }
  ],
  "truncated": true
}
```

Sayfa: https://docs.belgeniz.com/api/reports/filter-values/
