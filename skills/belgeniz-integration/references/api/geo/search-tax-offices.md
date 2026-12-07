# Vergi dairesi ara

`GET /v1/geo/tax-offices/search`

- İşlem kimliği: `getGeoTaxOfficesSearch`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/search-tax-offices/

Vergi dairelerini ada göre bütün illerde arar.

Eksik ya da çok kısa sorgu boş sonuç döner. Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `q` | query | `string` | hayır | Aranan metin. Eksik ya da çok kısa sorgu hata değil, boş sonuç döner. |
| `limit` | query | `integer` | hayır | En çok sonuç sayısı (varsayılan 50, en çok 200). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Eşleşen vergi daireleri. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `taxOffices` | `object[]` | evet | — |
| `taxOffices.id` | `string` | evet | — |
| `taxOffices.provinceId` | `string` | evet | — |
| `taxOffices.plateCode` | `string` | evet | — |
| `taxOffices.provinceName` | `string` | evet | — |
| `taxOffices.districtId` | `string \| null` | evet | — |
| `taxOffices.districtName` | `string \| null` | evet | — |
| `taxOffices.districtPttCode` | `string \| null` | evet | — |
| `taxOffices.code` | `string \| null` | evet | 6 haneli GİB vergi dairesi kodu; şubelerde null. |
| `taxOffices.name` | `string` | evet | — |
| `taxOffices.kind` | `string` | evet | Daire türü: vergi dairesi müdürlüğü, defterdarlık, şube (kodsuz) ya da sınıflanamayan kayıt; sıra enum ile aynıdır. Değerler: `TAX_OFFICE`, `TREASURY_DIRECTORATE`, `BRANCH`, `UNKNOWN` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/tax-offices/search" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "taxOffices": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "provinceId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "plateCode": "örnek",
      "provinceName": "örnek",
      "districtId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "districtName": "örnek",
      "districtPttCode": "örnek",
      "code": "örnek",
      "name": "örnek",
      "kind": "TAX_OFFICE"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/search-tax-offices/
