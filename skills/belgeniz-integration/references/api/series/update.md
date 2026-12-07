# Seriyi etkinleştir ya da durdur

`PATCH /v1/series/{id}`

- İşlem kimliği: `patchSeriesById`
- Alan: Seriler ve şablonlar
- Kademe: İleri
- Gereken izin: `series:manage`
- Ortam: Test ve canlı
- Sayfa: /api/series/update/

Serinin etkinliğini değiştirir: pasif seri yeni numara vermez, verdiği numaralar ve geçmişi olduğu gibi kalır.

Seriler yeniden adlandırılmaz; `name` alanı eski istemciler için kabul edilir ama yok sayılır. Şube bağlamı: gövdede ya da sorguda `branchId`, yoksa `X-Branch` başlığı, o da yoksa anahtarın varsayılan ya da tek şubesi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Seri kimliği (listede `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | — |
| `active` | `boolean` | evet | — |
| `branchId` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncellenen seri. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir seri yok ya da seri başka bir firmaya ait.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) ya da açıkça verilen `branchId` pasif bir şube; pasif şubede yalnız okuma yapılabilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Seri yönetimi bu kurulumda tanımlı değilse bağlam denetiminden önce döner; yeni seri tanımlarken yanıt alınamadıysa yinelemeden önce listeyi yenileyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Seri kimliği. |
| `prefix` | `string` | evet | Seri öneki (1–3 karakter, `A-Z0-9`); gönderimde `seriesPrefix` olarak verilir. |
| `prefixLength` | `integer` | evet | — |
| `docType` | `string` | evet | Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `RECEIPTADVICE`, `ESMM`, `EMM` |
| `name` | `string` | evet | Seri adı; seri kodu (önek) ile aynıdır. |
| `scopeId` | `string \| null` | evet | Serinin kapsamı (şube); firma geneli seride null. |
| `active` | `boolean` | evet | Pasif seri yeni numara vermez; geçmiş numaraları durur. |
| `rotation` | `object` | evet | Önek uzunluğundan doğan rotasyon kapasitesi. |
| `rotation.alphabet` | `string` | evet | Varyant harflerinin alfabesi. |
| `rotation.chainLength` | `integer` | evet | Varyant (zincir) uzunluğu: 3 haneli önekte 0, 2 hanelide 1, 1 hanelide 2. |
| `rotation.capacity` | `integer` | evet | Bir yılda açılabilecek en çok zincir sayısı. |
| `createdBy` | `object` | evet | Seriyi tanımlayan uygulama. |
| `createdBy.application` | `string` | evet | — |
| `createdAt` | `string` | evet | Tanımlanma anı (ISO 8601). |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/series/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "active": true
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "prefix": "örnek",
  "prefixLength": 1,
  "docType": "EFATURA",
  "name": "örnek",
  "scopeId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "active": true,
  "rotation": {
    "alphabet": "örnek",
    "chainLength": 1,
    "capacity": 1
  },
  "createdBy": {
    "application": "örnek"
  },
  "createdAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/series/update/
