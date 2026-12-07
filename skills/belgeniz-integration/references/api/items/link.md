# Kalemi başka kaleme bağla

`POST /v1/items/{id}/link`

- İşlem kimliği: `postItemsByIdLink`
- Alan: Kalemler
- Kademe: İleri
- Gereken izin: `item:merge`
- Ortam: Test ve canlı
- Sayfa: /api/items/link/

Kalemi (ve bağlılarını) hedef kaleme bağlar; stok ve hareketler ana kalemde toplanır.

Hedef başka bir kaleme bağlıysa bağ onun ana kalemine yönlendirilir (tek seviye). Ana birimler farklıysa `conversions` ile çevrim verilmelidir. `dry_run: true` bağlamayı aynı kurallarla dener, hiçbir şey yazmadan ana kalemin önce/sonra bakiyesini döner; `scope` yalnız önizlemede kullanılır. Portal kullanıcılarında izin hedef şubede de aranır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Kalemin kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `target_item_id` | `string` | evet | — |
| `conversions` | `object[]` | hayır | — |
| `conversions.unit` | `string` | evet | — |
| `conversions.factor` | `string` | evet | — |
| `dry_run` | `boolean` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlandı ya da (`dry_run: true`) önizleme. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Yalnız `dry_run: true` önizlemesinde: `scope=branch` istendi ve şube çözülemedi. `scope` verilmezse belirsiz şubede erişilebilir şubeler kullanılır.
- LINK_SELF (400) — Kalem kendisine bağlanamaz. Ne yapmalı: Hedef olarak başka bir kalem seçin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Yalnız `dry_run: true` önizlemesinde: `scope=company` için firma yönetimi izni gerekir.
- ITEM_NOT_FOUND (404) — Kalem bulunamadı. Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin. Bu uçta: Kalem firmada yok ya da kimlik UUID biçiminde değil.
- TARGET_NOT_FOUND (404) — Hedef kalem bulunamadı. Ne yapmalı: Hedef kalem kimliğini kalem listesinden alıp isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube pasif; pasif şubede yalnız okuma yapılabilir.
- ITEM_HIERARCHY (409) — Kalem bağı tek seviyeli olmalı. Ne yapmalı: Bağı ya da varyantı en üstteki kalem üzerinden kurun.
- ITEM_IS_MODEL (409) — Kalem bir model. Ne yapmalı: Stok işlemini ilgili varyant kalem üzerinde yapın. Bu uçta: Varyantları olan model kalem başka kaleme bağlanamaz.
- TARGET_ARCHIVED (409) — Hedef kalem arşivlenmiş. Ne yapmalı: Arşivlenmemiş bir hedef kalem seçin ya da hedefi önce arşivden çıkarın.
- TARGET_IS_MODEL (409) — Hedef kalem bir model. Ne yapmalı: Kalemi modele bağlamak yerine modelin varyantı olarak ekleyin ya da bir varyantı hedef seçin.
- UNIT_CONVERSION_REQUIRED (409) — Ana birim değişimi için çevrim çarpanı gerekli. Ne yapmalı: Yeni birimin eski ana birim karşılığını çarpan alanıyla birlikte gönderin. Bu uçta: Ana birimler farklı ve ana kalemde çevrim yok; gövdede `base_unit` ve `units` döner, `conversions` ile yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `master_item_id` | `string` | hayır | Bağın ana kalemi (hedef bağlıysa onun ana kalemi). |
| `redirected` | `boolean` | hayır | Hedef başka bir kaleme bağlı olduğu için bağ onun ana kalemine yönlendirildi. |
| `moved_item_ids` | `string[]` | hayır | Ana kaleme taşınan kalemler (kalem ve önceki bağlıları). |
| `dry_run` | `boolean (true)` | hayır | — |
| `ledger_scope` | `object` | hayır | Önizlemenin kapsamı: şube, firma geneli ya da (`scope` verilmedi ve etkin şube belirsiz) anahtarın erişebildiği şubeler. |
| `ledger_scope.kind` | `string` | evet | Değerler: `branch`, `company`, `accessible` |
| `ledger_scope.branch_id` | `string \| null` | evet | — |
| `ledger_scope.sole_branch_id` | `string \| null` | evet | — |
| `before` | `object \| null` | hayır | Ana kalemin bağlamadan önceki bakiyesi. |
| `source_before` | `object \| null` | hayır | Bağlanan kalemin bağlamadan önceki bakiyesi. |
| `after` | `object` | hayır | Ana kalemin bağlamadan sonraki bakiyesi. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/items/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/link" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "target_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "master_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "redirected": true,
  "moved_item_ids": [
    "örnek"
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/items/link/
