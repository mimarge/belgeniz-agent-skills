# İlleri listele

`GET /v1/geo/provinces`

- İşlem kimliği: `getGeoProvinces`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/provinces/

Türkiye'nin 81 ilini plaka koduyla listeler.

Coğrafya verisi geçici olarak alınamazsa uç hata vermez, boş liste döner; formda kullanıcının değeri elle yazmasına izin verin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İl listesi. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `provinces` | `object[]` | evet | — |
| `provinces.id` | `string` | evet | — |
| `provinces.plateCode` | `string` | evet | Başı sıfırlı iki haneli plaka kodu ("06", "34"). |
| `provinces.name` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/provinces" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "provinces": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "plateCode": "örnek",
      "name": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/geo/provinces/
