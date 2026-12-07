# Kalem aç

`POST /v1/items`

- İşlem kimliği: `postItems`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/create/

Yeni bir stok ya da hizmet kalemi açar.

Ad ya da kod firmadaki başka bir kalemde varsa kalem açılmaz; yanıt mevcut kalemin kimliğini taşır. Kod verilmezse üretilir. Satış fiyatı KDV hariçtir ve ana birim başınadır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | evet | — |
| `kind` | `string` | hayır | Değerler: `STOCK`, `SERVICE` |
| `base_unit` | `string` | hayır | — |
| `vat_rate` | `string \| null` | hayır | — |
| `sale_price` | `string \| null` | hayır | — |
| `sale_price_currency` | `string` | hayır | — |
| `code` | `string` | hayır | — |
| `code_on_document` | `boolean` | hayır | — |
| `code_document_target` | `string \| null` | hayır | — |
| `withholding_tax_code` | `string \| null` | hayır | — |
| `gtip_no` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Açılan kalemin kimliği ve kodu. |

## Hatalar

- CODE_DOCUMENT_TARGET_REQUIRED (400) — Kodun belgede yazılacağı alan geçersiz. Ne yapmalı: Kodun yazılacağı alanı izin verilen değerlerden seçin ya da kodu belgeye yazma ayarını kapatın.
- GTIP_INVALID (400) — GTİP numarası geçersiz. Ne yapmalı: GTİP numarasını 12 rakam olarak (noktalı ya da noktasız) düzeltin ya da alanı boş bırakın.
- GTIP_ON_SERVICE (400) — Hizmet kalemine GTİP verilemez. Ne yapmalı: GTİP alanını kaldırın ya da kalemin türünü stok olarak verin. Bu uçta: Tür de değişiyorsa isteğin sonundaki türe bakılır.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- WITHHOLDING_CODE_INVALID (400) — Tevkifat kodu tanınmıyor. Ne yapmalı: Tevkifat kodunu GİB tevkifat kodları listesinden seçin ya da alanı boş bırakın.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- CONFLICT (409) — Kayıt aynı anda değişti. Ne yapmalı: Kaydın güncel hâlini okuyun ve isteği gerekirse değiştirerek yineleyin.
- ITEM_EXISTS (409) — Bu ad ya da kodla bir kalem zaten var. Ne yapmalı: Yanıttaki kalem kimliğiyle mevcut kalemi kullanın ya da farklı bir ad veya kod verin. Bu uçta: Gövdede `item_id` (mevcut kalem) ve `via` (`NAME` ya da `CODE`: çakışan alan) döner.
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
| `code` | `string` | evet | Kalem kodu (verilmediyse üretilir). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "örnek"
  }'
```

## Örnek yanıt

`HTTP 201`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "code": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/items/create/
