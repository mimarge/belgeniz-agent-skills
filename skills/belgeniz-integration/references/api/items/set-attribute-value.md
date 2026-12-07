# Kalem özellik değerini yaz

`PUT /v1/items/{id}/attributes/{definitionId}`

- İşlem kimliği: `putItemsByIdAttributesByDefinitionId`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/set-attribute-value/

Kalemin bir özellik değerini yazar ya da değiştirir.

Değer özelliğin türüne uymalıdır (`LIST` türünde seçeneklerden biri). Varyant kalemde varyant ayırt eden değer, modelin başka bir varyantının değerleriyle aynı olamaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `definitionId` | path | `string` | evet | Özellik tanımının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `value` | `any` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Değer yazıldı. |

## Hatalar

- ATTRIBUTE_VALUE_INVALID (400) — Özellik değeri tanımın türüne uymuyor. Ne yapmalı: Değeri tanımın türüne göre (metin, sayı, evet/hayır ya da listedeki bir seçenek) verip isteği yineleyin; gerekçe yanıtta yazar.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ATTRIBUTE_NOT_FOUND (404) — Kalem özelliği bulunamadı. Ne yapmalı: Özellik kimliğini özellik listesinden alıp isteği yineleyin. Bu uçta: Özellik tanımı firmada yok ya da kimlik UUID biçiminde değil.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- VARIANT_EXISTS (409) — Bu değerlerle bir varyant zaten var. Ne yapmalı: Farklı bir değer verin ya da yanıttaki mevcut varyantı kullanın. Bu uçta: Değişiklik sonunda kalemin varyant oluşturan değerleri modelin başka bir varyantıyla aynı olur; gövdede o varyantın `item_id` değeri döner.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ok` | `boolean (true)` | evet | — |

## Örnek istek

```bash
curl -X PUT "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/attributes/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "value": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ok": true
}
```

Sayfa: https://docs.belgeniz.com/api/items/set-attribute-value/
