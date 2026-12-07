# Taşıyıcı tanımı ekle

`POST /v1/branches/{id}/carriers`

- İşlem kimliği: `postBranchesByIdCarriers`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `despatch_definition:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/add-carrier/

Şubeye e-İrsaliye taşıyıcı firma tanımı (VKN/TCKN, ünvan, adres) ekler.

VKN/TCKN yalnız uzunluk ve rakam olarak denetlenir. İlk kayıt kendiliğinden varsayılan olmaz; varsayılan yalnız form ön doldurmasıdır. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `taxNumber` | `string` | evet | Taşıyıcı firmanın VKN (10 hane) ya da TCKN (11 hane) değeri. |
| `name` | `string` | evet | Taşıyıcı firmanın ünvanı. |
| `taxOffice` | `string` | hayır | — |
| `address` | `string` | hayır | — |
| `district` | `string` | evet | İlçe (irsaliyede taşıyıcı adresi için zorunlu). |
| `city` | `string` | evet | İl (irsaliyede taşıyıcı adresi için zorunlu). |
| `postalCode` | `string` | hayır | — |
| `country` | `string` | hayır | Verilmezse `Türkiye`. |
| `isDefault` | `boolean` | hayır | true: bu kayıt yeni irsaliye formuna ön doldurulur, şubenin önceki varsayılanı kaldırılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Eklenen taşıyıcı tanımı. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `taxNumber`, `name`, `district` ya da `city` eksik veya `taxNumber` 10 ya da 11 haneli rakam değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin tanımları düzenlenebilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `taxNumber` | `string` | evet | Taşıyıcı firmanın VKN (10 hane) ya da TCKN (11 hane) değeri. |
| `name` | `string` | evet | — |
| `taxOffice` | `string \| null` | evet | — |
| `address` | `string \| null` | evet | — |
| `district` | `string` | evet | — |
| `city` | `string` | evet | — |
| `postalCode` | `string \| null` | evet | — |
| `country` | `string` | evet | — |
| `isDefault` | `boolean` | evet | Yeni irsaliye formuna ön doldurulan taşıyıcı. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/carriers" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "taxNumber": "örnek",
    "name": "örnek",
    "district": "örnek",
    "city": "örnek"
  }'
```

## Örnek yanıt

`HTTP 201`

```json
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
```

Sayfa: https://docs.belgeniz.com/api/branches/add-carrier/
