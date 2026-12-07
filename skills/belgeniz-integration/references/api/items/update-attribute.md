# Kalem özelliğini güncelle

`PATCH /v1/item-attributes/{id}`

- İşlem kimliği: `patchItemAttributesById`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:attribute_manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/update-attribute/

Özelliğin etiketini, seçeneklerini, varyant, belge hedefi ya da süzgeç ayarını değiştirir.

Anahtar ve değer türü değiştirilemez. Kalemlerde kullanılan bir seçenek listeden çıkarılamaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Özellik tanımının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `label` | `string` | hayır | — |
| `options` | `string[]` | hayır | — |
| `creates_variant` | `boolean` | hayır | — |
| `document_target` | `string` | hayır | Değerler: `NONE`, `DESCRIPTION`, `NOTE`, `BRAND` |
| `filterable` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel tanım. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ATTRIBUTE_NOT_FOUND (404) — Kalem özelliği bulunamadı. Ne yapmalı: Özellik kimliğini özellik listesinden alıp isteği yineleyin. Bu uçta: Özellik tanımı firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- OPTION_IN_USE (409) — Kullanımdaki seçenek kaldırılamaz. Ne yapmalı: Seçeneği kullanan kalemlerin değerini değiştirin ya da seçeneği listede bırakıp isteği yineleyin; kullanılan seçenekler yanıtta yazar.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `key` | `string` | evet | Özelliğin firmada tekil anahtarı (küçük harf, rakam, alt çizgi). |
| `label` | `string` | evet | — |
| `data_type` | `string` | evet | Değer türü; `LIST` türünde değer `options` içinden seçilir. |
| `options` | `string[]` | evet | — |
| `creates_variant` | `boolean` | evet | Bu özellik varyant ayırt eder mi. |
| `document_target` | `string` | evet | Kalem belgeye eklenince değerin yazılacağı satır alanı; `NONE` = belgeye yansımaz. |
| `filterable` | `boolean` | evet | — |
| `sort_order` | `integer` | evet | — |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/item-attributes/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "key": "örnek",
  "label": "örnek",
  "data_type": "örnek",
  "options": [
    "örnek"
  ],
  "creates_variant": true,
  "document_target": "örnek",
  "filterable": true,
  "sort_order": 1
}
```

Sayfa: https://docs.belgeniz.com/api/items/update-attribute/
