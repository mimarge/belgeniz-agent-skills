# Kalemi güncelle

`PATCH /v1/items/{id}`

- İşlem kimliği: `patchItemsById`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/update/

Kalemin adını, türünü, ana birimini, KDV oranını, satış fiyatını, vergi alanlarını ya da arşiv durumunu değiştirir.

Yalnız gönderilen alanlar değişir; `null` alanı kaldırır. Model kalemin adı değişince varyantların adı da değişir. Ana birim değişiminde mevcut miktarlar yeni birime çevrilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). Biçimi bozuk kimlik bulunamayan kalem gibi yanıtlanır. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | — |
| `kind` | `string` | hayır | Değerler: `STOCK`, `SERVICE` |
| `base_unit` | `string` | hayır | — |
| `base_unit_factor` | `string` | hayır | — |
| `vat_rate` | `string \| null` | hayır | — |
| `sale_price` | `string \| null` | hayır | — |
| `sale_price_currency` | `string` | hayır | — |
| `archived` | `boolean` | hayır | — |
| `code_on_document` | `boolean` | hayır | — |
| `code_document_target` | `string \| null` | hayır | — |
| `withholding_tax_code` | `string \| null` | hayır | — |
| `gtip_no` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncellendi. |

## Hatalar

- CODE_DOCUMENT_TARGET_REQUIRED (400) — Kodun belgede yazılacağı alan geçersiz. Ne yapmalı: Kodun yazılacağı alanı izin verilen değerlerden seçin ya da kodu belgeye yazma ayarını kapatın.
- GTIP_INVALID (400) — GTİP numarası geçersiz. Ne yapmalı: GTİP numarasını 12 rakam olarak (noktalı ya da noktasız) düzeltin ya da alanı boş bırakın.
- GTIP_ON_SERVICE (400) — Hizmet kalemine GTİP verilemez. Ne yapmalı: GTİP alanını kaldırın ya da kalemin türünü stok olarak verin. Bu uçta: Tür de değişiyorsa isteğin sonundaki türe bakılır.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- WITHHOLDING_CODE_INVALID (400) — Tevkifat kodu tanınmıyor. Ne yapmalı: Tevkifat kodunu GİB tevkifat kodları listesinden seçin ya da alanı boş bırakın.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kimlik firmada yok ya da UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- ITEM_HIERARCHY (409) — Kalem bağı tek seviyeli olmalı. Ne yapmalı: Bağı ya da varyantı en üstteki kalem üzerinden kurun.
- UNIT_CONVERSION_REQUIRED (409) — Ana birim değişimi için çevrim çarpanı gerekli. Ne yapmalı: Yeni birimin eski ana birim karşılığını çarpan alanıyla birlikte gönderin. Bu uçta: `base_unit` değişiyor, kalemde yeni birimin çevrimi yok ve `base_unit_factor` verilmedi.
- VARIANT_NAME_FROM_MODEL (409) — Varyantın adı değiştirilemez. Ne yapmalı: Adı model kalemde değiştirin; varyantların adı onunla birlikte güncellenir. Bu uçta: Varyant kalemde `name` değiştirilemez.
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
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "ok": true
}
```

Sayfa: https://docs.belgeniz.com/api/items/update/
