# Şube minimum stoğunu yaz

`PUT /v1/items/{id}/branches/{branchId}/min-stock`

- İşlem kimliği: `putItemsByIdBranchesByBranchIdMinStock`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:manage`
- Ortam: Test ve canlı
- Sayfa: /api/items/set-min-stock/

Kalemin bir şubedeki minimum stok miktarını (ana birimde) yazar ya da kaldırır.

`min_quantity` pozitif ondalık metin (en çok 4 ondalık); `null` tanımı kaldırır. Hizmet ve bağlı kalemde tanımlanamaz. Hedef şube pasifse yazılmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `branchId` | path | `string` | evet | Şubenin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `min_quantity` | `string \| null` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Minimum stok yazıldı. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor ya da miktar sıfır veya eksi.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube pasif; pasif şubede yalnız okuma yapılabilir.
- ITEM_IS_LINKED (409) — Kalem başka bir kaleme bağlı. Ne yapmalı: İşlemi ana kalem üzerinde yapın ya da önce kalemin bağını kaldırın. Bu uçta: Bağlı kalemin stoğu ana kalemde tutulur; minimum stok ana kalemde tanımlanır.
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
| `ok` | `boolean (true)` | evet | — |
| `branch_id` | `string` | evet | — |
| `min_quantity` | `string \| null` | evet | Ana birimde, 4 ondalık; `null` = tanım kaldırıldı. |

## Örnek istek

```bash
curl -X PUT "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/min-stock" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "min_quantity": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ok": true,
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "min_quantity": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/items/set-min-stock/
