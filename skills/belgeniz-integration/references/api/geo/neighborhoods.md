# İlçenin mahallelerini listele

`GET /v1/geo/districts/{districtId}/neighborhoods`

- İşlem kimliği: `getGeoDistrictsByDistrictIdNeighborhoods`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/neighborhoods/

Bir ilçenin mahallelerini posta koduyla listeler.

Aynı ad bir ilçede birden çok kez geçebilir (farklı belde, farklı posta kodu); seçimi `id` ile yapın. Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `districtId` | path | `string` | evet | İlçe kimliği (ilçe listelerindeki `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Mahalle listesi. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `neighborhoods` | `object[]` | evet | — |
| `neighborhoods.id` | `string` | evet | — |
| `neighborhoods.districtId` | `string` | evet | — |
| `neighborhoods.districtPttCode` | `string` | evet | — |
| `neighborhoods.districtName` | `string` | evet | — |
| `neighborhoods.provinceId` | `string` | evet | — |
| `neighborhoods.plateCode` | `string` | evet | — |
| `neighborhoods.provinceName` | `string` | evet | — |
| `neighborhoods.name` | `string` | evet | PTT'nin verdiği ad, aynen ("CAFERAĞA MAH."). |
| `neighborhoods.postalCode` | `string \| null` | evet | Kaynak geçerli bir posta kodu vermediyse null; bu durumda posta kodu üretmeyin. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/districts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/neighborhoods" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "neighborhoods": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "districtId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "districtPttCode": "örnek",
      "districtName": "örnek",
      "provinceId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "plateCode": "örnek",
      "provinceName": "örnek",
      "name": "örnek",
      "postalCode": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/neighborhoods/
