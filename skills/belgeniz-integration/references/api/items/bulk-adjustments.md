# Toplu stok düzeltmesi

`POST /v1/item-adjustments/bulk`

- İşlem kimliği: `postItemAdjustmentsBulk`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:stock_adjust`
- Ortam: Test ve canlı
- Sayfa: /api/items/bulk-adjustments/

Tek istekte en çok 1000 stok düzeltmesi yazar; hepsi yazılır ya da hiçbiri.

Kalem `item_id`, `item_code` ya da `item_name` (tam eşleşme) ile verilir. Aynı `idempotency_key` ve aynı gövdeyle tekrar gönderilen satırlar `skipped` sayılır. `dry_run: true` hiçbir şey yazmaz; satır başına çözülen kalemi ve hataları döner. Satır hataları satır başına `error` koduyla döner: geçersiz satır, şube bulunamadı, şube izni yok, şube pasif, kalem bulunamadı, birim tanımsız, hizmet kalemi, model kalemi, arşivlenmiş kalem. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `idempotency_key` | `string` | evet | — |
| `rows` | `object[]` | evet | — |
| `rows.item_id` | `string` | hayır | — |
| `rows.item_code` | `string` | hayır | — |
| `rows.item_name` | `string` | hayır | — |
| `rows.branch_id` | `string` | hayır | — |
| `rows.occurred_on` | `string` | hayır | — |
| `rows.quantity` | `string` | evet | — |
| `rows.unit` | `string` | hayır | — |
| `rows.kind` | `string` | evet | Değerler: `OPENING`, `COUNT`, `WASTE`, `OTHER` |
| `rows.note` | `string` | hayır | — |
| `rows.unit_cost` | `string \| null` | hayır | — |
| `dry_run` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Yazım özeti ya da (`dry_run: true`) önizleme. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Bir satırda şube yok ve etkin şube çözülemedi.
- ROWS_INVALID (400) — Satırlarda hata var. Ne yapmalı: Listelenen satırları düzeltip isteğin tamamını yeniden gönderin. Bu uçta: Gövdede `rows[{row, error, reason}]` hatalı satırları verir; hiçbir satır yazılmadı.
- TOO_MANY_ROWS (400) — Satır sayısı üst sınırı aşıyor. Ne yapmalı: Satırları `max_rows` sınırını aşmayan parçalara bölüp ayrı istekler gönderin. Bu uçta: Gövdede `max_rows` üst sınırı döner.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor; gövdede `max_rows` de döner.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube pasif; pasif şubede yalnız okuma yapılabilir.
- IDEMPOTENCY_KEY_REUSED (409) — Tekrar anahtarı başka bir istekle kullanılmış. Ne yapmalı: Yeni bir istek için yeni bir tekrar anahtarı üretin; aynı isteği yinelemek için gövdeyi ilk istekle aynı gönderin. Bu uçta: Aynı `idempotency_key` farklı içerikle yeniden kullanıldı.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `created` | `integer` | hayır | Yazılan satır sayısı. |
| `skipped` | `integer` | hayır | Aynı `idempotency_key` ile daha önce yazılmış olduğu için atlanan satır sayısı. |
| `dry_run` | `boolean (true)` | hayır | — |
| `errors` | `object[]` | hayır | — |
| `errors.row` | `integer` | evet | — |
| `errors.error` | `string` | evet | — |
| `errors.reason` | `string` | hayır | — |
| `rows` | `object[]` | hayır | Satır başına çözülen kalem. |
| `rows.row` | `integer` | evet | — |
| `rows.item_id` | `string` | evet | — |
| `rows.item_code` | `string` | evet | — |
| `rows.item_name` | `string` | evet | — |
| `rows.unit` | `string` | evet | — |
| `rows.base_unit` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/item-adjustments/bulk" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "idempotency_key": "örnek",
    "rows": [
      {
        "quantity": "örnek",
        "kind": "OPENING"
      }
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "created": 1,
  "skipped": 1
}
```

Sayfa: https://docs.belgeniz.com/api/items/bulk-adjustments/
