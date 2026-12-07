# Şube oluştur

`POST /v1/branches`

- İşlem kimliği: `postBranches`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:create`
- Ortam: Test ve canlı
- Sayfa: /api/branches/create/

Firmaya yeni (ana olmayan, etkin) bir şube ekler.

Şube sayısı firmanın şube kotasıyla sınırlıdır; pasif şubeler de sayılır. Yeni şubeye yalnız tüm şubelere erişen anahtar (`allBranches`) erişebilir; belirli şubelere bağlı bir anahtar oluşturduğu şubeyi göremez, şube erişimi ayrıca verilmelidir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | evet | Şube adı; baş ve sondaki boşluklar kırpılır, en çok 120 karakter, kontrol karakteri içeremez. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Oluşturulan şube (`isMain:false`, `status:active`). |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `name` eksik, boş, 120 karakterden uzun ya da kontrol karakteri içeriyor; `reason` nedeni yazar.
- BRANCH_NAME_TAKEN (409) — Şube adı kullanımda. Ne yapmalı: Şubeye firmada kullanılmayan farklı bir ad verin. Bu uçta: Firmada bu adda başka bir şube var (pasif şubeler dahil).
- PLAN_LIMIT_REACHED (409) — Plan sınırına ulaşıldı. Ne yapmalı: Kullanılmayan kayıtları kaldırın ya da planınızı veya paketinizi yükseltip isteği yineleyin. Bu uçta: Firmanın şube kotası (`limit:branches`) dolu; gövdede `key` ve `limit` alanları döner.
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
curl -X POST "https://api-sandbox.belgeniz.com/v1/branches" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "örnek"
  }'
```

## Örnek yanıt

`HTTP 201`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "name": "örnek",
  "isMain": true,
  "status": "active"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/create/
