# Kalem özelliklerini sırala

`PUT /v1/item-attributes/order`

- İşlem kimliği: `putItemAttributesOrder`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:attribute_manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/order-attributes/

Özellik tanımlarının sırasını verilen kimlik sırasına göre kurar.

Listede olmayan tanımlar eski sıralarıyla sona eklenir. Aynı kimlik iki kez verilemez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Sıra kaydedildi. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ATTRIBUTE_NOT_FOUND (404) — Kalem özelliği bulunamadı. Ne yapmalı: Özellik kimliğini özellik listesinden alıp isteği yineleyin. Bu uçta: Özellik tanımı firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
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
curl -X PUT "https://api-sandbox.belgeniz.com/v1/item-attributes/order" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "örnek"
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ok": true
}
```

Sayfa: https://docs.belgeniz.com/api/items/order-attributes/
