# Kalem özelliği tanımla

`POST /v1/item-attributes`

- İşlem kimliği: `postItemAttributes`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:attribute_manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/create-attribute/

Yeni bir kalem özelliği tanımlar; tanım listenin sonuna eklenir.

`LIST` türünde en az bir seçenek gerekir ve seçenekler tekrarlanamaz; diğer türlerde seçenek verilmez. Varyant ayırt eden özellik `creates_variant: true` ile tanımlanır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `key` | `string` | evet | — |
| `label` | `string` | evet | — |
| `data_type` | `string` | evet | Değerler: `TEXT`, `NUMBER`, `LIST`, `DATE`, `BOOL` |
| `options` | `string[]` | hayır | — |
| `creates_variant` | `boolean` | hayır | — |
| `document_target` | `string` | hayır | Değerler: `NONE`, `DESCRIPTION`, `NOTE`, `BRAND` |
| `filterable` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Özellik tanımlandı. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ATTRIBUTE_KEY_TAKEN (409) — Bu anahtarla bir kalem özelliği zaten var. Ne yapmalı: Farklı bir anahtar seçin ya da mevcut tanımı güncelleyin.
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
curl -X POST "https://api-sandbox.belgeniz.com/v1/item-attributes" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "key": "örnek",
    "label": "örnek",
    "data_type": "TEXT"
  }'
```

## Örnek yanıt

`HTTP 201`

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

Sayfa: https://docs.belgeniz.com/api/items/create-attribute/
