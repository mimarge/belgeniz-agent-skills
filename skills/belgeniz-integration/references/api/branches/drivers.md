# Şube şoförlerini listele

`GET /v1/branches/{id}/drivers`

- İşlem kimliği: `getBranchesByIdDrivers`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `despatch_definition:manage` ya da `despatch:draft`
- Ortam: Test ve canlı
- Sayfa: /api/branches/drivers/

Şubenin e-İrsaliye şoför tanımlarını döner.

Varsayılan şoför yalnız form ön doldurmasıdır; belgeye kendiliğinden eklenmez. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Şoför tanımları. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `drivers` | `object[]` | evet | Varsayılan önce, sonra soyada ve ada göre. |
| `drivers.id` | `string` | evet | — |
| `drivers.firstName` | `string` | evet | — |
| `drivers.familyName` | `string` | evet | — |
| `drivers.nationalId` | `string` | evet | Şoförün T.C. kimlik numarası. |
| `drivers.isDefault` | `boolean` | evet | Yeni irsaliye formuna ön doldurulan şoför. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/drivers" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "drivers": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "firstName": "örnek",
      "familyName": "örnek",
      "nationalId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "isDefault": true
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/drivers/
