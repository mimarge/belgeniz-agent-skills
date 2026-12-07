# Tüm ilçeleri listele

`GET /v1/geo/districts`

- İşlem kimliği: `getGeoDistricts`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/districts/

Bütün ilçeleri bağlı oldukları ilin adıyla listeler.

İl henüz bilinmeden ilçe önermek içindir (kullanıcı önce ilçeyi yazar, il kendiliğinden dolar). Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İlçe listesi (il adıyla). |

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
| `districts.provinceName` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/districts" \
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
      "name": "örnek",
      "provinceName": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/districts/
