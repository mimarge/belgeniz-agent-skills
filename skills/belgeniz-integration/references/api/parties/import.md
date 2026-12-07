# Carileri içe aktar

`POST /v1/parties/import`

- İşlem kimliği: `postPartiesImport`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:import`
- Ortam: Test ve canlı
- Sayfa: /api/parties/import/

Tek istekte en çok 5000 cari açar; satır başına sonuç döner. Büyük dosya aynı `batch_id` ile parçalanabilir.

Mevcut cari güncellenmez: görünen `exists`, başka şubede kayıtlı olan `link` (önizleme) / `linked` döner. Parçalı gönderimde bütün parçalar aynı `batch_id` (UUID) taşır, yalnız sonuncusu `final: true`; `batch_id` verilmezse tek istek tamamlanmış sayılır. `scope` (varsayılan şube) carilerin yazılacağı kapsamı seçer. Satır durumları: create, link, exists, created, linked, invalid, duplicate, failed. Geçersiz satır `error` koduyla döner: kimlik geçersiz, ad eksik, dosyada tekrar, satır yazılamadı. Geçici bir kayıt deposu hatasında (503) satırların bir kısmı yazılmış olabilir; aynı satırları yeniden göndermek güvenlidir: önceden açılmış kayıtlar `exists` döner, ikinci kopya açılmaz. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `dry_run` | `boolean` | hayır | — |
| `rows` | `object[]` | evet | — |
| `rows.row` | `integer` | evet | — |
| `rows.identity` | `string` | evet | — |
| `rows.name` | `string` | evet | — |
| `rows.tax_office` | `string \| null` | hayır | — |
| `rows.email` | `string \| null` | hayır | — |
| `rows.phone` | `string \| null` | hayır | — |
| `rows.address` | `object \| null` | hayır | — |
| `rows.address.street_name` | `string \| null` | hayır | — |
| `rows.address.building_name` | `string \| null` | hayır | — |
| `rows.address.building_number` | `string \| null` | hayır | — |
| `rows.address.room` | `string \| null` | hayır | — |
| `rows.address.city_subdivision` | `string \| null` | hayır | — |
| `rows.address.city` | `string \| null` | hayır | — |
| `rows.address.postal_zone` | `string \| null` | hayır | — |
| `rows.address.country` | `string \| null` | hayır | — |
| `rows.note` | `string \| null` | hayır | — |
| `batch_id` | `string` | hayır | — |
| `final` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Satır sonuçları ve özet. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube çözülemedi (anahtarın birden çok şubesi var, varsayılanı yok, `X-Branch` verilmedi).
- IMPORT_BATCH_ID_REQUIRED (400) — İçe aktarma yığın kimliği gerekli. Ne yapmalı: Bütün parçalara aynı `batch_id` (UUID) değerini ekleyin ya da tek istekte gönderin (`final` vermeyin). Bu uçta: `final: false` yalnız `batch_id` ile gönderilebilir.
- IMPORT_TOO_MANY_ROWS (400) — İçe aktarmada çok fazla satır. Ne yapmalı: Satırları sınırın altında parçalara bölüp ayrı isteklerle gönderin. Bu uçta: Tek istekte en çok 5000 satır; hiçbir satır işlenmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` için anahtarda `party:manage` izni gerekir.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- IMPORT_BATCH_COMPLETED (409) — İçe aktarma yığını tamamlanmış. Ne yapmalı: Yeni bir içe aktarma için yeni bir `batch_id` üretin. Yanıtta `results` varsa o satırlar yazılmıştır; tekrar göndermeyin. Bu uçta: Yığın daha önce tamamlandı. Eşzamanlı son parçayla yarışta gövdede yazılmış satırların `results` listesi de döner.
- IMPORT_BATCH_CONFLICT (409) — İçe aktarma yığını başka bir içe aktarmaya ait. Ne yapmalı: Her içe aktarma için yeni ve benzersiz bir `batch_id` (UUID) üretin.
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
| `target` | `object` | evet | Carilerin yazıldığı kapsam (şube ya da firma geneli). |
| `summary` | `object` | evet | — |
| `results` | `object[]` | evet | — |
| `results.row` | `integer` | evet | — |
| `results.status` | `string` | evet | — |
| `results.error` | `string` | hayır | — |
| `results.reason` | `string` | hayır | — |
| `batch_id` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/parties/import" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {
        "row": 1,
        "identity": "örnek",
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
  "target": {},
  "summary": {},
  "results": [
    {
      "row": 1,
      "status": "örnek",
      "reason": "örnek"
    }
  ],
  "batch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
}
```

Sayfa: https://docs.belgeniz.com/api/parties/import/
