# Şubeyi güncelle

`PATCH /v1/branches/{id}`

- İşlem kimliği: `patchBranchesById`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/update/

Şubenin adını ya da etkin/pasif durumunu değiştirir.

Yalnız gönderilen alanlar değişir; boş gövde hiçbir şey yazmadan şubeyi döner. Yalnız anahtarın erişebildiği şubeler güncellenebilir; diğerleri 404 döner. Pasif şubede yazım yapılamaz, okuma sürer.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | Şube adı; baş ve sondaki boşluklar kırpılır, en çok 120 karakter, kontrol karakteri içeremez. |
| `status` | `string` | hayır | `inactive`: şube pasifleşir (ana şube pasifleştirilemez). Değerler: `active`, `inactive` |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel şube. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `name` boş, 120 karakterden uzun ya da kontrol karakteri içeriyor; `reason` nedeni yazar.
- CANNOT_DEACTIVATE_MAIN (400) — Ana şube pasifleştirilemez. Ne yapmalı: Ana şubeyi etkin bırakın; yalnız ana şube dışındaki şubeleri pasifleştirin. Bu uçta: Ana şube pasifleştirilemez.
- INVALID_STATUS (400) — Durum değeri geçersiz. Ne yapmalı: `status` alanını `active` ya da `inactive` olarak verin veya alanı çıkarın. Bu uçta: `status` yalnız `active` ya da `inactive` olabilir.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Şube kimliği geçerli değil, bu firmada böyle bir şube yok ya da anahtar bu şubeye erişemiyor.
- BRANCH_NAME_TAKEN (409) — Şube adı kullanımda. Ne yapmalı: Şubeye firmada kullanılmayan farklı bir ad verin. Bu uçta: Firmada bu adda başka bir şube var (pasif şubeler dahil).
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Şube kimliği; `X-Branch` başlığında ve yol parametrelerinde kullanılır. |
| `name` | `string` | evet | — |
| `isMain` | `boolean` | evet | Firmanın ana şubesi mi. |
| `status` | `string` | evet | Pasif şubede yalnız okuma yapılabilir. Değerler: `active`, `inactive` |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "name": "örnek",
  "isMain": true,
  "status": "active"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/update/
