# Şoför tanımını güncelle

`PATCH /v1/branch-drivers/{id}`

- İşlem kimliği: `patchBranchDriversById`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `despatch_definition:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/update-driver/

Şoför tanımının adını, soyadını, kimlik numarasını ya da varsayılan durumunu değiştirir.

Yalnız gönderilen alanlar değişir; ad, soyad ve kimlik numarası boşaltılamaz. Kaydın şubesi kayıttan okunur; anahtar o şubeye erişebilmelidir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | şoför tanımının kimliği (şubenin şoför listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `firstName` | `string` | hayır | — |
| `familyName` | `string` | hayır | — |
| `nationalId` | `string` | hayır | — |
| `isDefault` | `boolean` | hayır | true: varsayılan yap (öncekini kaldırır) · false: varsayılanlıktan çıkar · alan yoksa değişmez. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel şoför tanımı. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: Gönderilen ad, soyad ya da kimlik numarası boş.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir şoför tanımı yok, kimlik geçerli değil ya da kayıt anahtarın erişemediği bir şubede.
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
| `firstName` | `string` | evet | — |
| `familyName` | `string` | evet | — |
| `nationalId` | `string` | evet | Şoförün T.C. kimlik numarası. |
| `isDefault` | `boolean` | evet | Yeni irsaliye formuna ön doldurulan şoför. |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/branch-drivers/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "firstName": "örnek",
  "familyName": "örnek",
  "nationalId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "isDefault": true
}
```

Sayfa: https://docs.belgeniz.com/api/branches/update-driver/
