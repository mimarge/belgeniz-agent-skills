# Kalem etiketlerini değiştir

`POST /v1/items/{id}/tags`

- İşlem kimliği: `postItemsByIdTags`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/set-tags/

Kaleme etiket ekler ya da kalemden etiket kaldırır; güncel etiket listesini döner.

`add` ve `remove` en çok 20 etiket kimliği alır; en az biri dolu olmalıdır. Etiket firma geneli ya da etkin şubenin etiketi olmalıdır; etkin şube belirsizse (çok şubeli anahtar, `X-Branch` yok) anahtarın izinli şubelerinin etiketleri de kabul edilir. Görünmeyen etiketi kaldırmak etkisizdir. Aynı etiketi yeniden eklemek değişiklik yapmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `add` | `string[]` | hayır | — |
| `remove` | `string[]` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kalemin güncel etiketleri. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor ya da `add` ve `remove` ikisi de boş.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- TAG_NOT_FOUND (404) — Etiket bulunamadı. Ne yapmalı: Etiket kimliklerini etiket listesinden alın; şubeye özel etiket için o şubeyi `X-Branch` başlığıyla seçin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- ITEM_IS_LINKED (409) — Kalem başka bir kaleme bağlı. Ne yapmalı: İşlemi ana kalem üzerinde yapın ya da önce kalemin bağını kaldırın. Bu uçta: Bağlı (alt) kalemde yapılamaz; gövdede `master_item_id` ana kalemi verir. Kaldırma her zaman serbesttir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `item_id` | `string` | evet | — |
| `tags` | `object[]` | evet | — |
| `tags.id` | `string` | evet | — |
| `tags.name` | `string` | evet | — |
| `tags.color` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/tags" \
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
  "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "tags": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "color": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/set-tags/
