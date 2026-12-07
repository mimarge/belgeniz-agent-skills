# Kalemleri içe aktar

`POST /v1/items/import`

- İşlem kimliği: `postItemsImport`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:import`
- Ortam: Test ve canlı
- Sayfa: /api/items/import/

Tek istekte en çok 1000 kalem açar; satır başına sonuç döner.

Dosya istemcide ayrıştırılır, satırlar JSON olarak gönderilir. Kodu ya da adı eşleşen mevcut kalem `exists` döner ve değiştirilmez. Açılış stoklu satır varsa etkin şube gerekir. `dry_run: true` hiçbir şey yazmaz. Satır durumları: create (önizleme), created, exists, invalid, duplicate, failed. Geçersiz satır `error` koduyla döner: ad eksik ya da uzun, kod uzun; tür, birim, KDV, fiyat, açılış, tarih, tevkifat kodu, GTİP ya da birim maliyet geçersiz; hizmette açılış ya da GTİP, açılışsız birim maliyet, dosyada tekrar, satır yazılamadı. Geçici bir kayıt deposu hatasında (503) satırların bir kısmı yazılmış olabilir; aynı satırları yeniden göndermek güvenlidir: önceden açılmış kayıtlar `exists` döner, ikinci kopya açılmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `dry_run` | `boolean` | hayır | — |
| `rows` | `object[]` | evet | — |
| `rows.row` | `integer` | evet | — |
| `rows.code` | `string \| null` | hayır | — |
| `rows.name` | `string` | evet | — |
| `rows.kind` | `string \| null` | hayır | — |
| `rows.base_unit` | `string \| null` | hayır | — |
| `rows.vat_rate` | `string \| null` | hayır | — |
| `rows.sale_price` | `string \| null` | hayır | — |
| `rows.opening_quantity` | `string \| null` | hayır | — |
| `rows.opening_date` | `string \| null` | hayır | — |
| `rows.opening_unit_cost` | `string \| null` | hayır | — |
| `rows.withholding_tax_code` | `string \| null` | hayır | — |
| `rows.gtip_no` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Satır sonuçları ve özet. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Açılış stoklu satır var ve etkin şube çözülemedi.
- IMPORT_TOO_MANY_ROWS (400) — İçe aktarmada çok fazla satır. Ne yapmalı: Satırları sınırın altında parçalara bölüp ayrı isteklerle gönderin. Bu uçta: Tek istekte en çok 1000 satır; hiçbir satır işlenmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Açılış stoklu satır var ve etkin şube pasif.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `dry_run` | `boolean` | evet | — |
| `branch_id` | `string \| null` | evet | Açılış stoğunun yazıldığı şube; açılışsız istekte `null`. |
| `batch_id` | `string \| null` | evet | İçe aktarma yığını; `dry_run`da `null`. |
| `summary` | `object` | evet | Durum başına satır sayısı. |
| `results` | `object[]` | evet | — |
| `results.row` | `integer` | evet | — |
| `results.status` | `string` | evet | — |
| `results.error` | `string` | hayır | — |
| `results.reason` | `string` | hayır | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items/import" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {
        "row": 1,
        "name": "örnek"
      }
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "dry_run": true,
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "batch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "summary": {},
  "results": [
    {
      "row": 1,
      "status": "örnek",
      "reason": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/import/
