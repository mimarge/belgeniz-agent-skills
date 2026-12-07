# Şube adresini güncelle

`PATCH /v1/branch-addresses/{id}`

- İşlem kimliği: `patchBranchAddressesById`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:profile_manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/update-address/

Adresin alanlarını değiştirir ya da adresi varsayılan yapar.

Yalnız gönderilen alanlar değişir. `isDefault` yalnız `true` olarak dikkate alınır; varsayılanlık başka bir adresi varsayılan yaparak kaldırılır. Kaydın şubesi kayıttan okunur; anahtar o şubeye erişebilmelidir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Adres kimliği (şubenin adres listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `label` | `string` | hayır | — |
| `address` | `string` | hayır | — |
| `city` | `string` | hayır | — |
| `district` | `string` | hayır | — |
| `postalCode` | `string` | hayır | Boş dizgi alanı temizler. |
| `country` | `string` | hayır | Boş dizgi `Türkiye` yapar. |
| `isDefault` | `boolean` | hayır | Yalnız `true` dikkate alınır (varsayılan yapar); `false` yok sayılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel adres. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: Gönderilen zorunlu alan boş ya da bir alan sınırını aşıyor; `reason` nedeni yazar.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir adres yok, kimlik geçerli değil ya da adres anahtarın erişemediği bir şubede.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin kimliği düzenlenebilir.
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
| `label` | `string` | evet | Adresin kısa adı. |
| `isDefault` | `boolean` | evet | Belgede gönderen adresi olarak kullanılan varsayılan adres. |
| `address` | `string` | evet | — |
| `city` | `string` | evet | — |
| `district` | `string` | evet | — |
| `postalCode` | `string \| null` | evet | — |
| `country` | `string` | evet | — |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/branch-addresses/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "label": "örnek",
  "isDefault": true,
  "address": "örnek",
  "city": "örnek",
  "district": "örnek",
  "postalCode": "örnek",
  "country": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/update-address/
