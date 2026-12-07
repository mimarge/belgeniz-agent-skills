# Rapor setlerini listele

`GET /v1/report-sets`

- İşlem kimliği: `getReportSets`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/sets-list/

Ön tanımlı raporları ve görülebilen rapor setlerini döner.

Arşivlenmiş setler listede yer almaz. `PRIVATE` set yalnız sahibine görünür; başka kullanıcının özel seti hiçbir uçta görünmez (404). `COMPANY` set firmadaki herkese görünür; firma seti oluşturmak, bir seti firma setine çevirmek ya da başkasının firma setini düzenlemek ve silmek anahtarda ayrıca `analytics:manage` ister (403, gövdedeki `permission` eksik izni verir).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Ön tanımlı raporlar ve setler. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `presets` | `object[]` | evet | Ön tanımlı raporlar (salt okunur). |
| `presets.key` | `string` | evet | Ön tanımlı raporun anahtarı (`preset:` önekli). |
| `presets.name` | `string` | evet | — |
| `presets.description` | `string` | evet | — |
| `presets.definition` | `object` | evet | Raporun tanımı: bölümler ve parametreler. |
| `presets.definition.sections` | `object[]` | evet | — |
| `presets.definition.sections.key` | `string` | evet | — |
| `presets.definition.sections.title` | `string` | hayır | — |
| `presets.definition.sections.query` | `object` | evet | — |
| `presets.definition.sections.query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `presets.definition.sections.query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `presets.definition.sections.query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `presets.definition.sections.query.filters` | `object` | hayır | — |
| `presets.definition.sections.query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `presets.definition.sections.query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `presets.definition.sections.query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `presets.definition.sections.query.filters.type_code` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.profile` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `presets.definition.sections.query.filters.branch` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.party` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.party_city` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.party_tag` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.document_tag` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.currency` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `presets.definition.sections.query.filters.tax_code` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.rate` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.exemption_code` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `presets.definition.sections.query.filters.item` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.item_tag` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `presets.definition.sections.query.filters.unit` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.vat_rate` | `string[]` | hayır | — |
| `presets.definition.sections.query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `presets.definition.sections.query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `presets.definition.sections.query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `presets.definition.sections.query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `presets.definition.sections.query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `presets.definition.sections.query.period` | `object` | hayır | — |
| `presets.definition.sections.query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `presets.definition.sections.query.period.from` | `string` | hayır | — |
| `presets.definition.sections.query.period.to` | `string` | hayır | — |
| `presets.definition.sections.query.scope` | `string` | hayır | Değerler: `branch`, `company` |
| `presets.definition.sections.query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `presets.definition.sections.query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `presets.definition.sections.query.sort` | `object` | hayır | — |
| `presets.definition.sections.query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `presets.definition.sections.query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `presets.definition.sections.query.top` | `integer` | hayır | — |
| `presets.definition.sections.query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `presets.definition.sections.query.view` | `object` | hayır | — |
| `presets.definition.sections.query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `presets.definition.sections.query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `presets.definition.sections.ask` | `string[]` | hayır | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `presets.definition.parameters` | `object[]` | hayır | — |
| `presets.definition.parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `presets.definition.parameters.required` | `boolean` | evet | — |
| `presets.definition.parameters.default` | `any` | hayır | — |
| `presets.definition.parameters.label` | `string` | hayır | — |
| `presets.parameters` | `object[]` | evet | Tanımdan türetilen parametre alanları. |
| `presets.readOnly` | `boolean (true)` | evet | Ön tanımlı raporlar her zaman salt okunurdur. |
| `items` | `object[]` | evet | Görülebilen, arşivlenmemiş setler; son güncellenen önce, en çok 500. |
| `items.id` | `string` | evet | Setin kimliği (UUID). |
| `items.name` | `string` | evet | — |
| `items.description` | `string \| null` | evet | — |
| `items.visibility` | `string` | evet | `PRIVATE`: yalnız sahibi; `COMPANY`: firmadaki herkes. Değerler: `PRIVATE`, `COMPANY` |
| `items.origin` | `string` | evet | Setin kaynağı: kullanıcı, otomasyon ya da ön tanımlı rapordan kopya. Değerler: `USER`, `AGENT`, `COPY_OF_PRESET` |
| `items.sourcePresetKey` | `string \| null` | evet | Ön tanımlı rapordan kopyalandıysa kaynağın anahtarı; değilse null. |
| `items.ownerUserId` | `string` | evet | Setin sahibi. |
| `items.version` | `integer` | evet | İyimser kilit sürümü; her düzenlemede 1 artar, düzenlemede gövdeye yazılır. |
| `items.definition` | `object` | evet | Setin tanımı: bölümler ve parametreler. |
| `items.definition.sections` | `object[]` | evet | — |
| `items.definition.sections.key` | `string` | evet | — |
| `items.definition.sections.title` | `string` | hayır | — |
| `items.definition.sections.query` | `object` | evet | — |
| `items.definition.sections.query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `items.definition.sections.query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `items.definition.sections.query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `items.definition.sections.query.filters` | `object` | hayır | — |
| `items.definition.sections.query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `items.definition.sections.query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `items.definition.sections.query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `items.definition.sections.query.filters.type_code` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.profile` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `items.definition.sections.query.filters.branch` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.party` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.party_city` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.party_tag` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.document_tag` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.currency` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `items.definition.sections.query.filters.tax_code` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.rate` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.exemption_code` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `items.definition.sections.query.filters.item` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.item_tag` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `items.definition.sections.query.filters.unit` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.vat_rate` | `string[]` | hayır | — |
| `items.definition.sections.query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `items.definition.sections.query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `items.definition.sections.query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `items.definition.sections.query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `items.definition.sections.query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `items.definition.sections.query.period` | `object` | hayır | — |
| `items.definition.sections.query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `items.definition.sections.query.period.from` | `string` | hayır | — |
| `items.definition.sections.query.period.to` | `string` | hayır | — |
| `items.definition.sections.query.scope` | `string` | hayır | Değerler: `branch`, `company` |
| `items.definition.sections.query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `items.definition.sections.query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `items.definition.sections.query.sort` | `object` | hayır | — |
| `items.definition.sections.query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `items.definition.sections.query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `items.definition.sections.query.top` | `integer` | hayır | — |
| `items.definition.sections.query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `items.definition.sections.query.view` | `object` | hayır | — |
| `items.definition.sections.query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `items.definition.sections.query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `items.definition.sections.ask` | `string[]` | hayır | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `items.definition.parameters` | `object[]` | hayır | — |
| `items.definition.parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `items.definition.parameters.required` | `boolean` | evet | — |
| `items.definition.parameters.default` | `any` | hayır | — |
| `items.definition.parameters.label` | `string` | hayır | — |
| `items.parameters` | `object[]` | evet | Tanımdan türetilen parametre alanları. |
| `items.createdAt` | `string` | evet | — |
| `items.updatedAt` | `string` | evet | — |
| `items.archivedAt` | `string \| null` | evet | Silinerek arşive alındıysa zamanı; değilse null. |
| `items.canEdit` | `boolean` | evet | Çağıran bu seti düzenleyip silebilir mi (arşivli sette her zaman false). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/report-sets" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "presets": [
    {
      "key": "örnek",
      "name": "örnek",
      "description": "örnek",
      "definition": {
        "sections": [],
        "parameters": []
      },
      "parameters": [
        {}
      ],
      "readOnly": true
    }
  ],
  "items": [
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
        "sections": [],
        "parameters": []
      },
      "parameters": [
        {}
      ],
      "createdAt": "2026-12-01T09:00:00Z",
      "updatedAt": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/reports/sets-list/
