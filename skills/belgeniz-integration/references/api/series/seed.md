# Kaldığınız numarayı beyan et

`POST /v1/series/{id}/seed`

- İşlem kimliği: `postSeriesByIdSeed`
- Alan: Seriler ve şablonlar
- Kademe: İleri
- Gereken izin: `series:manage`
- Ortam: Test ve canlı
- Sayfa: /api/series/seed/

Başka bir sistemde kullandığınız serinin her varyantı için sıradaki numarayı ve son belge tarihini beyan eder.

`nextSequence` sıradaki verilecek numaradır (son kullanılan + 1); `lastIssuedDate` geri tarihli belgenin hangi zincire gideceğini belirler. Liste tek işlemde yazılır: bir satır reddedilirse hiçbiri kaydedilmez. Henüz numara vermemiş bir varyantın beyanı yenilenebilir (`entries[].replaced`). Şube bağlamı: gövdede ya da sorguda `branchId`, yoksa `X-Branch` başlığı, o da yoksa anahtarın varsayılan ya da tek şubesi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Seri kimliği (listede `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `seed` | `object[]` | evet | — |
| `seed.chain` | `string` | evet | — |
| `seed.year` | `integer` | evet | — |
| `seed.nextSequence` | `integer` | evet | — |
| `seed.lastIssuedDate` | `string` | evet | — |
| `branchId` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Beyan kaydedildi. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- SEED_INVALID (400) — Kaldığınız numara listesinde hatalı satır var. Ne yapmalı: Gövdedeki ayrıntıda sırasıyla verilen satırları düzeltip listeyi yeniden gönderin. Bu uçta: `details.entries[]` her sorunlu satırı sırası (`index`), varyantı, yılı ve sorunuyla (`problem`) verir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir seri yok ya da seri başka bir firmaya ait.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) ya da açıkça verilen `branchId` pasif bir şube; pasif şubede yalnız okuma yapılabilir.
- CHAIN_ALREADY_USED (409) — Varyant numara vermiş. Ne yapmalı: Gövdedeki aday satırları listeden çıkarıp kalanları yeniden gönderin. Bu uçta: `details.candidates[]` listede defterde zaten bulunan girdileri (sıra, varyant, yıl) verir; tek aday varsa sorunlu satır odur.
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
| `seeded` | `integer` | evet | Yazılan girdi sayısı. |
| `entries` | `object[]` | evet | Gönderilen sırayla beyan edilen girdiler. |
| `entries.chain` | `string` | evet | — |
| `entries.year` | `integer` | evet | — |
| `entries.nextSequence` | `integer` | evet | — |
| `entries.replaced` | `boolean` | evet | Bu varyant için önceki bir beyanın üzerine yazıldı mı. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/series/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/seed" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "seed": [
      {
        "chain": "örnek",
        "year": 2000,
        "nextSequence": 1,
        "lastIssuedDate": "2026-12-01"
      }
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "seeded": 1,
  "entries": [
    {
      "chain": "örnek",
      "year": 1,
      "nextSequence": 1,
      "replaced": true
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/series/seed/
