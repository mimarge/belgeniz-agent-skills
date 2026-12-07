# Rapor setini düzenle

`PATCH /v1/report-sets/{id}`

- İşlem kimliği: `patchReportSetsById`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/sets-update/

Bir rapor setinin adını, açıklamasını, görünürlüğünü ya da tanımını değiştirir.

Gövdede setin güncel `version` değeri ve değiştirilecek en az bir alan bulunur; başarılı düzenleme sürümü 1 artırır. Arşivlenmiş set ve ön tanımlı raporlar düzenlenemez (409). `PRIVATE` set yalnız sahibine görünür; başka kullanıcının özel seti hiçbir uçta görünmez (404). `COMPANY` set firmadaki herkese görünür; firma seti oluşturmak, bir seti firma setine çevirmek ya da başkasının firma setini düzenlemek ve silmek anahtarda ayrıca `analytics:manage` ister (403, gövdedeki `permission` eksik izni verir).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Rapor setinin kimliği (UUID). Ön tanımlı rapor anahtarı (`preset:` önekli) verilirse istek 409 ile reddedilir. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `version` | `integer` | evet | — |
| `name` | `string` | hayır | — |
| `description` | `string` | hayır | — |
| `visibility` | `string` | hayır | Değerler: `PRIVATE`, `COMPANY` |
| `definition` | `object` | hayır | — |
| `definition.sections` | `object[]` | evet | — |
| `definition.sections.key` | `string` | evet | — |
| `definition.sections.title` | `string` | hayır | — |
| `definition.sections.query` | `object` | evet | — |
| `definition.sections.query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `definition.sections.query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.sections.query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.sections.query.filters` | `object` | hayır | — |
| `definition.sections.query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `definition.sections.query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `definition.sections.query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `definition.sections.query.filters.type_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.profile` | `string[]` | hayır | — |
| `definition.sections.query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `definition.sections.query.filters.branch` | `string[]` | hayır | — |
| `definition.sections.query.filters.party` | `string[]` | hayır | — |
| `definition.sections.query.filters.party_city` | `string[]` | hayır | — |
| `definition.sections.query.filters.party_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.document_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.currency` | `string[]` | hayır | — |
| `definition.sections.query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `definition.sections.query.filters.tax_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.rate` | `string[]` | hayır | — |
| `definition.sections.query.filters.exemption_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `definition.sections.query.filters.item` | `string[]` | hayır | — |
| `definition.sections.query.filters.item_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `definition.sections.query.filters.unit` | `string[]` | hayır | — |
| `definition.sections.query.filters.vat_rate` | `string[]` | hayır | — |
| `definition.sections.query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `definition.sections.query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `definition.sections.query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `definition.sections.query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `definition.sections.query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `definition.sections.query.period` | `object` | hayır | — |
| `definition.sections.query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `definition.sections.query.period.from` | `string` | hayır | — |
| `definition.sections.query.period.to` | `string` | hayır | — |
| `definition.sections.query.scope` | `string` | hayır | Değerler: `branch`, `company` |
| `definition.sections.query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `definition.sections.query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `definition.sections.query.sort` | `object` | hayır | — |
| `definition.sections.query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.sections.query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `definition.sections.query.top` | `integer` | hayır | — |
| `definition.sections.query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `definition.sections.query.view` | `object` | hayır | — |
| `definition.sections.query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `definition.sections.query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.sections.ask` | `string[]` | hayır | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `definition.parameters` | `object[]` | hayır | — |
| `definition.parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `definition.parameters.required` | `boolean` | evet | — |
| `definition.parameters.default` | `any` | hayır | — |
| `definition.parameters.label` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Setin güncel hali. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir (tanım alanlarında yol `definition.` ile başlar).
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Seti firma görünürlüğüne çevirmek ya da başkasının firma setini düzenlemek `analytics:manage` ister; gövdedeki `permission` eksik izni verir.
- REPORT_PRESET_NOT_FOUND (404) — Ön tanımlı rapor bulunamadı. Ne yapmalı: Geçerli anahtarı rapor setleri listesindeki `presets` dizisinden alıp isteği yineleyin. Bu uçta: `preset:` önekli anahtar tanımlı ön tanımlı raporlardan hiçbirine karşılık gelmiyor.
- REPORT_SET_NOT_FOUND (404) — Rapor seti bulunamadı. Ne yapmalı: Kimliği rapor setleri listesinden alıp isteği yineleyin. Bu uçta: Set yok, kimlik UUID değil ya da set başka bir kullanıcının özel setidir (görülemez).
- REPORT_PRESET_READ_ONLY (409) — Ön tanımlı rapor değiştirilemez. Ne yapmalı: Tanımı yeni bir rapor seti olarak kaydedin (kaynağı `sourcePresetKey` alanında belirtin) ve kopyayı düzenleyin.
- REPORT_SET_ARCHIVED (409) — Rapor seti arşivlenmiş. Ne yapmalı: Gerekiyorsa aynı tanımla yeni bir rapor seti oluşturun.
- REPORT_SET_VERSION_CONFLICT (409) — Rapor seti siz düzenlerken değişti. Ne yapmalı: Seti yeniden okuyun, değişikliğinizi güncel sürüme uygulayın ve yeni `version` değeriyle isteği yineleyin. Bu uçta: Gövdedeki `version` güncel sürüm değil; seti yeniden okuyup güncel `version` ile yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Setin kimliği (UUID). |
| `name` | `string` | evet | — |
| `description` | `string \| null` | evet | — |
| `visibility` | `string` | evet | `PRIVATE`: yalnız sahibi; `COMPANY`: firmadaki herkes. Değerler: `PRIVATE`, `COMPANY` |
| `origin` | `string` | evet | Setin kaynağı: kullanıcı, otomasyon ya da ön tanımlı rapordan kopya. Değerler: `USER`, `AGENT`, `COPY_OF_PRESET` |
| `sourcePresetKey` | `string \| null` | evet | Ön tanımlı rapordan kopyalandıysa kaynağın anahtarı; değilse null. |
| `ownerUserId` | `string` | evet | Setin sahibi. |
| `version` | `integer` | evet | İyimser kilit sürümü; her düzenlemede 1 artar, düzenlemede gövdeye yazılır. |
| `definition` | `object` | evet | Setin tanımı: bölümler ve parametreler. |
| `definition.sections` | `object[]` | evet | — |
| `definition.sections.key` | `string` | evet | — |
| `definition.sections.title` | `string` | hayır | — |
| `definition.sections.query` | `object` | evet | — |
| `definition.sections.query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `definition.sections.query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.sections.query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.sections.query.filters` | `object` | hayır | — |
| `definition.sections.query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `definition.sections.query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `definition.sections.query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `definition.sections.query.filters.type_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.profile` | `string[]` | hayır | — |
| `definition.sections.query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `definition.sections.query.filters.branch` | `string[]` | hayır | — |
| `definition.sections.query.filters.party` | `string[]` | hayır | — |
| `definition.sections.query.filters.party_city` | `string[]` | hayır | — |
| `definition.sections.query.filters.party_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.document_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.currency` | `string[]` | hayır | — |
| `definition.sections.query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `definition.sections.query.filters.tax_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.rate` | `string[]` | hayır | — |
| `definition.sections.query.filters.exemption_code` | `string[]` | hayır | — |
| `definition.sections.query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `definition.sections.query.filters.item` | `string[]` | hayır | — |
| `definition.sections.query.filters.item_tag` | `string[]` | hayır | — |
| `definition.sections.query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `definition.sections.query.filters.unit` | `string[]` | hayır | — |
| `definition.sections.query.filters.vat_rate` | `string[]` | hayır | — |
| `definition.sections.query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `definition.sections.query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `definition.sections.query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `definition.sections.query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `definition.sections.query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `definition.sections.query.period` | `object` | hayır | — |
| `definition.sections.query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `definition.sections.query.period.from` | `string` | hayır | — |
| `definition.sections.query.period.to` | `string` | hayır | — |
| `definition.sections.query.scope` | `string` | hayır | Değerler: `branch`, `company` |
| `definition.sections.query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `definition.sections.query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `definition.sections.query.sort` | `object` | hayır | — |
| `definition.sections.query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.sections.query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `definition.sections.query.top` | `integer` | hayır | — |
| `definition.sections.query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `definition.sections.query.view` | `object` | hayır | — |
| `definition.sections.query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `definition.sections.query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.sections.ask` | `string[]` | hayır | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `definition.parameters` | `object[]` | hayır | — |
| `definition.parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `definition.parameters.required` | `boolean` | evet | — |
| `definition.parameters.default` | `any` | hayır | — |
| `definition.parameters.label` | `string` | hayır | — |
| `parameters` | `object[]` | evet | Tanımdan türetilen parametre alanları. |
| `createdAt` | `string` | evet | — |
| `updatedAt` | `string` | evet | — |
| `archivedAt` | `string \| null` | evet | Silinerek arşive alındıysa zamanı; değilse null. |
| `canEdit` | `boolean` | evet | Çağıran bu seti düzenleyip silebilir mi (arşivli sette her zaman false). |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/report-sets/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "version": 1
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "name": "örnek",
  "description": "örnek",
  "visibility": "PRIVATE",
  "origin": "USER",
  "sourcePresetKey": "örnek",
  "ownerUserId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "version": 1,
  "definition": {
    "sections": [
      {
        "key": "örnek",
        "title": "örnek",
        "query": {},
        "ask": []
      }
    ],
    "parameters": [
      {
        "key": "period",
        "required": true,
        "default": "örnek",
        "label": "örnek"
      }
    ]
  },
  "parameters": [
    {}
  ],
  "createdAt": "2026-12-01T09:00:00Z",
  "updatedAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/reports/sets-update/
