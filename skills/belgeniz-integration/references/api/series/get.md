# Seriyi getir

`GET /v1/series/{id}`

- İşlem kimliği: `getSeriesById`
- Alan: Seriler ve şablonlar
- Kademe: İleri
- Gereken izin: `series:view`, `series:manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/series/get/

Serinin tanımını, rotasyon kapasitesini ve yıllık zincirlerinin durumunu (sıradaki numara, son belge tarihi, boşluk) döner.

Görünürlük etkin şubeye göredir. Şube bağlamı: gövdede ya da sorguda `branchId`, yoksa `X-Branch` başlığı, o da yoksa anahtarın varsayılan ya da tek şubesi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Seri kimliği (listede `id`). |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Seri ve zincirleri. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir seri yok ya da seri başka bir firmaya ait.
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
| `chains` | `object[]` | evet | — |
| `chains.chain` | `string` | evet | Varyant (önekin tamamlayıcısı); 3 haneli önekte boş. |
| `chains.year` | `integer` | evet | — |
| `chains.nextSequence` | `integer` | evet | Sıradaki verilecek sıra numarası. |
| `chains.lastIssuedDate` | `string \| null` | evet | Zincirden verilen son belgenin tarihi (YYYY-AA-GG); yoksa null. |
| `chains.gaps` | `integer` | evet | Zincirdeki boşluk sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/series/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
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
  "chains": [
    {
      "chain": "örnek",
      "year": 1,
      "nextSequence": 1,
      "lastIssuedDate": "örnek",
      "gaps": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/series/get/
