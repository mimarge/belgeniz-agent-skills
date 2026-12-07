# Stok düzeltmesi ekle

`POST /v1/items/{id}/adjustments`

- İşlem kimliği: `postItemsByIdAdjustments`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:stock_adjust`
- Ortam: Test ve canlı
- Sayfa: /api/items/add-adjustment/

Kaleme elle stok hareketi (açılış, sayım farkı, fire gibi) yazar.

Şube gövdedeki `branch_id` ile, verilmezse etkin şubeden alınır. Miktar `unit` biriminde (verilmezse ana birim) yazılır. `unit_cost` yalnız artı açılış (OPENING) hareketinde kabul edilir; tarihsiz açılış kalemin ilk hareketinden bir gün önceye yazılır. Bağlı kalemde tür denetimleri ana kalem üzerinden yapılır. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `branch_id` | `string` | hayır | — |
| `occurred_on` | `string` | hayır | — |
| `quantity` | `string` | evet | — |
| `unit` | `string` | hayır | — |
| `kind` | `string` | evet | Değerler: `OPENING`, `COUNT`, `WASTE`, `OTHER` |
| `note` | `string` | hayır | — |
| `unit_cost` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Düzeltme yazıldı. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `branch_id` verilmedi ve etkin şube çözülemedi.
- UNIT_UNDEFINED (400) — Birim kalemde tanımlı değil. Ne yapmalı: Ana birimi kullanın ya da önce kaleme bu birim için çevrim ekleyin. Bu uçta: `unit` kalemin ana birimi değil ve kalemde bu birimin çevrimi yok.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Gövdedeki `branch_id` firmada yok ya da UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube pasif; pasif şubede yalnız okuma yapılabilir.
- ITEM_ARCHIVED (409) — Kalem arşivlenmiş. Ne yapmalı: Kalemi arşivden çıkarıp isteği yineleyin ya da etkin bir kalem kullanın. Bu uçta: Arşivlenmiş kalemde stok hareketi yazılamaz.
- ITEM_IS_MODEL (409) — Kalem bir model. Ne yapmalı: Stok işlemini ilgili varyant kalem üzerinde yapın. Bu uçta: Varyantları olan model kalemde stok tutulmaz; işlemi varyantta yapın.
- ITEM_IS_SERVICE (409) — Kalem bir hizmet. Ne yapmalı: Stok işlemini stoklu bir kalem üzerinde yapın; kalem stoklu olmalıysa türünü değiştirin. Bu uçta: Hizmet kaleminin stoğu tutulmaz.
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
| `item_id` | `string` | evet | — |
| `branch_id` | `string` | evet | — |
| `occurred_on` | `string` | evet | Hareket günü (YYYY-MM-DD). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/adjustments" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "quantity": "örnek",
    "kind": "OPENING"
  }'
```

## Örnek yanıt

`HTTP 201`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "occurred_on": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/items/add-adjustment/
