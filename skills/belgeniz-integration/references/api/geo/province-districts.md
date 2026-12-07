# İlin ilçelerini listele

`GET /v1/geo/provinces/{plateCode}/districts`

- İşlem kimliği: `getGeoProvincesByPlateCodeDistricts`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/province-districts/

Bir ilin ilçelerini PTT ilçe koduyla listeler.

Tanınmayan plaka kodu hata değil, boş liste döner. Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `plateCode` | path | `string` | evet | Plaka kodu ("34" ya da "6") veya il kimliği. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İlçe listesi. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `districts` | `object[]` | evet | — |
| `districts.id` | `string` | evet | — |
| `districts.provinceId` | `string` | evet | — |
| `districts.plateCode` | `string` | evet | — |
| `districts.pttCode` | `string` | evet | PTT ilçe kodu. |
| `districts.name` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/provinces/örnek/districts" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "districts": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "provinceId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "plateCode": "örnek",
      "pttCode": "örnek",
      "name": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/province-districts/
