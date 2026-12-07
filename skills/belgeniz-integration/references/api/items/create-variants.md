# Varyant üret

`POST /v1/items/{id}/variants`

- İşlem kimliği: `postItemsByIdVariants`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/create-variants/

Model kalemden verilen özellik kombinasyonları için varyant kalemleri açar.

Her kombinasyon yalnız varyant oluşturan özellikleri taşır (özellik tanımı kimliği → değer). Modelin aynı değerli varyantı varsa satır atlanır (`exists`); yeni varyantlar model kodu ve sıra ekiyle (`-01`, `-02`…) açılır. `dry_run: true` planı döner, hiçbir şey yazmaz. Tek istekte en çok 200 kombinasyon.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `combinations` | `object[]` | evet | — |
| `dry_run` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Plan (`dry_run: true`; yazım yok). |
| 201 | Varyantlar açıldı. |

## Hatalar

- TOO_MANY_COMBINATIONS (400) — Tek istekte çok fazla varyant kombinasyonu. Ne yapmalı: Kombinasyonları üst sınırı aşmayan parçalara bölüp ayrı isteklerle gönderin; sınır yanıtta yazar.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- VARIANT_COMBINATION_INVALID (400) — Varyant kombinasyonu geçersiz. Ne yapmalı: Her kombinasyonda yalnız varyant oluşturan özellikleri ve tanıma uygun değerleri verip isteği yineleyin; gerekçe yanıtta yazar. Bu uçta: Kombinasyon boş, tanımsız ya da varyant oluşturmayan bir özellik içeriyor ya da değer özelliğin türüne uymuyor; `reason` ayrıntıyı verir.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- CONFLICT (409) — Kayıt aynı anda değişti. Ne yapmalı: Kaydın güncel hâlini okuyun ve isteği gerekirse değiştirerek yineleyin. Bu uçta: Varyant kodu aynı anda başka bir istekte alındı; yeniden deneyin.
- ITEM_ARCHIVED (409) — Kalem arşivlenmiş. Ne yapmalı: Kalemi arşivden çıkarıp isteği yineleyin ya da etkin bir kalem kullanın.
- ITEM_HAS_LINKED (409) — Kaleme bağlı kalemler var. Ne yapmalı: Önce bu kaleme bağlı kalemlerin bağını kaldırın, sonra isteği yineleyin.
- ITEM_IS_LINKED (409) — Kalem başka bir kaleme bağlı. Ne yapmalı: İşlemi ana kalem üzerinde yapın ya da önce kalemin bağını kaldırın. Bu uçta: Başka bir kaleme bağlı kalem model olamaz.
- ITEM_IS_VARIANT (409) — Kalem bir varyant. Ne yapmalı: Varyantları varyantın bağlı olduğu model kalem üzerinden üretin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `dry_run` | `boolean` | evet | — |
| `model_item_id` | `string` | evet | — |
| `summary` | `object` | evet | Satır durumlarına göre sayılar (`create`, `exists`, `duplicate`). |
| `rows` | `object[]` | evet | — |
| `rows.status` | `string` | evet | `create`: açılacak (dry_run) ya da açıldı; `exists`: modelin bu değerli varyantı zaten var; `duplicate`: istekte tekrar eden kombinasyon. Değerler: `create`, `exists`, `duplicate` |
| `rows.values` | `object` | evet | Özellik tanımı kimliği → değer. |
| `rows.code` | `string` | hayır | Varyantın kodu (açılacak ya da mevcut). |
| `rows.item_id` | `string` | hayır | Mevcut varyantın kimliği (`exists`). |
| `created` | `object[]` | evet | Açılan varyantlar; dry_run'da boş. |
| `created.id` | `string` | evet | — |
| `created.code` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/variants" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "combinations": [
      {}
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "dry_run": true,
  "model_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "summary": {},
  "rows": [
    {
      "status": "create",
      "values": {},
      "code": "örnek",
      "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    }
  ],
  "created": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "code": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/create-variants/
