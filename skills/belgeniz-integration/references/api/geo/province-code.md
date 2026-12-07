# İl plaka kodunu bul

`GET /v1/geo/province-code`

- İşlem kimliği: `getGeoProvinceCode`
- Alan: Coğrafya ve kur
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/geo/province-code/

İl adından plaka kodunu bulur (ör. "İstanbul" → "34").

Tanınmayan il, boş ad ya da verinin geçici olarak alınamaması hata değil, `{ "code": null }` döner; bu durumda kodu tahmin etmeyin, kullanıcıdan isteyin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `name` | query | `string` | hayır | İl adı ("İstanbul"). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Plaka kodu ya da null. |

## Hatalar

Bu uca özgü hata kodu yok.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `code` | `string \| null` | evet | Plaka kodu; il tanınmazsa ya da veri geçici olarak alınamazsa null (tahmin üretilmez). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/geo/province-code" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "code": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/geo/province-code/
