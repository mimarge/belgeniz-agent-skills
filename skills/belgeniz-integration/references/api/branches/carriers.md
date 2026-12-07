# Şube taşıyıcılarını listele

`GET /v1/branches/{id}/carriers`

- İşlem kimliği: `getBranchesByIdCarriers`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `despatch_definition:manage` ya da `despatch:draft`
- Ortam: Test ve canlı
- Sayfa: /api/branches/carriers/

Şubenin e-İrsaliye taşıyıcı firma tanımlarını döner.

Varsayılan taşıyıcı yalnız form ön doldurmasıdır; belgeye kendiliğinden eklenmez. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taşıyıcı tanımları. |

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
| `carriers` | `object[]` | evet | Varsayılan önce, sonra ada göre. |
| `carriers.id` | `string` | evet | — |
| `carriers.taxNumber` | `string` | evet | Taşıyıcı firmanın VKN (10 hane) ya da TCKN (11 hane) değeri. |
| `carriers.name` | `string` | evet | — |
| `carriers.taxOffice` | `string \| null` | evet | — |
| `carriers.address` | `string \| null` | evet | — |
| `carriers.district` | `string` | evet | — |
| `carriers.city` | `string` | evet | — |
| `carriers.postalCode` | `string \| null` | evet | — |
| `carriers.country` | `string` | evet | — |
| `carriers.isDefault` | `boolean` | evet | Yeni irsaliye formuna ön doldurulan taşıyıcı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/carriers" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "carriers": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "taxNumber": "örnek",
      "name": "örnek",
      "taxOffice": "örnek",
      "address": "örnek",
      "district": "örnek",
      "city": "örnek",
      "postalCode": "örnek",
      "country": "örnek",
      "isDefault": true
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/carriers/
