# Stok düzeltmesini güncelle

`PATCH /v1/item-adjustments/{id}`

- İşlem kimliği: `patchItemAdjustmentsById`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:stock_adjust`
- Ortam: Test ve canlı
- Sayfa: /api/items/update-adjustment/

Elle yazılmış stok hareketinin gününü, miktarını, birimini, türünü, notunu ya da birim maliyetini değiştirir.

Tür açılıştan başka bir türe dönerse birim maliyet silinir. Kaydın şubesi pasifse de değişiklik reddedilir. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Düzeltme kimliği (kalem hareketlerinde düzeltme satırının kimliği). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `occurred_on` | `string` | hayır | — |
| `quantity` | `string` | hayır | — |
| `unit` | `string` | hayır | — |
| `kind` | `string` | hayır | Değerler: `OPENING`, `COUNT`, `WASTE`, `OTHER` |
| `note` | `string \| null` | hayır | — |
| `unit_cost` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncellendi. |

## Hatalar

- UNIT_UNDEFINED (400) — Birim kalemde tanımlı değil. Ne yapmalı: Ana birimi kullanın ya da önce kaleme bu birim için çevrim ekleyin. Bu uçta: `unit` kalemin ana birimi değil ve kalemde bu birimin çevrimi yok.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- ADJUSTMENT_NOT_FOUND (404) — Stok düzeltmesi bulunamadı. Ne yapmalı: Düzeltme kimliğini kalemin hareket listesinden alıp isteği yineleyin. Bu uçta: Düzeltme firmada yok ya da kimlik UUID biçiminde değil.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Kaydın şubesi pasif; pasif şubede yalnız okuma yapılabilir.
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
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/item-adjustments/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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

Sayfa: https://docs.belgeniz.com/api/items/update-adjustment/
