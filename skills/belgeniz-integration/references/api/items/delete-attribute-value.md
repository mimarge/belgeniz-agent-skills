# Kalem özellik değerini sil

`DELETE /v1/items/{id}/attributes/{definitionId}`

- İşlem kimliği: `deleteItemsByIdAttributesByDefinitionId`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/delete-attribute-value/

Kalemin bir özellik değerini siler.

Varyant kalemde değerin silinmesi kalemi modelin başka bir varyantıyla aynı değerlere düşürüyorsa silinmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `definitionId` | path | `string` | evet | Özellik tanımının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 204 | Silindi (gövde yok). |

## Hatalar

- ATTRIBUTE_VALUE_NOT_FOUND (404) — Kalemde bu özelliğin değeri yok. Ne yapmalı: Kalem ayrıntısındaki özellik listesinden doğru kimlikleri alıp isteği yineleyin. Bu uçta: Kalemde bu özelliğin değeri yok. Kalem ya da özellik hiç yoksa (ya da kimlik UUID değilse) de bu kod döner; `ITEM_NOT_FOUND` dönmez.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- VARIANT_EXISTS (409) — Bu değerlerle bir varyant zaten var. Ne yapmalı: Farklı bir değer verin ya da yanıttaki mevcut varyantı kullanın. Bu uçta: Değişiklik sonunda kalemin varyant oluşturan değerleri modelin başka bir varyantıyla aynı olur; gövdede o varyantın `item_id` değeri döner.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/attributes/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/items/delete-attribute-value/
