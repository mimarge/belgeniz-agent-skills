# Ülkeleri listele

`GET /v1/geo/countries`

- İşlem kimliği: `getGeoCountries`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/countries/

GİB'in kabul ettiği ülkeleri ülke koduyla, Türkçe ada göre sıralı listeler.

Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Ülke listesi. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `countries` | `object[]` | evet | — |
| `countries.id` | `string` | evet | — |
| `countries.code` | `string` | evet | 2-3 harfli GİB ülke kodu, büyük harf ("TR"). |
| `countries.name` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/countries" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "countries": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "code": "örnek",
      "name": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/countries/
