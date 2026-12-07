# Rapor kaydını getir

`GET /v1/report-runs/{id}`

- İşlem kimliği: `getReportRunsById`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/runs-get/

Bir rapor kaydını durumu, tanımı, parametreleri ve (hazırsa) rapor görünümüyle döner.

Üretim sürerken `status: RUNNING` ve `result: null` döner; eşzamansız üretimi bu uçla yoklayın. Başarısız kayıtta `errorCode` nedeni verir. Kayıt yalnız onu üreten anahtara ve `analytics:manage` sahibine görünür; kaydın veri ailelerinin görme izinleri de gerekir. Görülemeyen kayıt 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Rapor kaydının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rapor kaydı. |

## Hatalar

- REPORT_RUN_NOT_FOUND (404) — Rapor kaydı bulunamadı. Ne yapmalı: Kimliği rapor kayıtları listesinden alıp isteği yineleyin. Bu uçta: Kayıt yok, kimlik UUID değil, süresi dolup silinmiş ya da anahtar bu kaydı göremiyor.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Rapor kaydının kimliği (UUID). |
| `title` | `string` | evet | — |
| `status` | `string` | evet | `RUNNING`: üretiliyor; `SUCCEEDED`: hazır; `FAILED`: üretilemedi (`errorCode`). Değerler: `RUNNING`, `SUCCEEDED`, `FAILED` |
| `errorCode` | `string \| null` | evet | Başarısız kaydın hata kodu; değilse null. |
| `originKind` | `string` | evet | Değerler: `USER`, `AUTOMATION`, `AGENT` |
| `isAdhoc` | `boolean` | evet | Kayıt geçici bir tariften (set ya da ön tanımlı rapor olmadan) üretildiyse true. |
| `querySetId` | `string \| null` | evet | — |
| `querySetVersion` | `integer \| null` | evet | — |
| `presetKey` | `string \| null` | evet | — |
| `branchId` | `string \| null` | evet | — |
| `requestedBy` | `string \| null` | evet | — |
| `startedAt` | `string` | evet | — |
| `finishedAt` | `string \| null` | evet | — |
| `expiresAt` | `string` | evet | Kaydın saklama süresinin dolacağı an; sonra kayıt silinir. |
| `hasXlsx` | `boolean` | evet | Excel çıktısı daha önce üretilip saklandıysa true. |
| `hasPdf` | `boolean` | evet | PDF çıktısı daha önce üretilip saklandıysa true. |
| `originRef` | `string \| null` | evet | — |
| `parameters` | `object[]` | evet | Kayıtta gösterilen parametre değerleri. |
| `parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `parameters.label` | `string` | evet | — |
| `parameters.valueLabel` | `string` | evet | — |
| `resolvedParameters` | `object[]` | evet | — |
| `definition` | `object[]` | evet | Kaydın donmuş bölüm tanımları. |
| `definition.key` | `string` | evet | — |
| `definition.title` | `string \| null` | evet | — |
| `definition.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `definition.query` | `object` | evet | — |
| `definition.query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `definition.query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.query.filters` | `object` | hayır | — |
| `definition.query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `definition.query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `definition.query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `definition.query.filters.type_code` | `string[]` | hayır | — |
| `definition.query.filters.profile` | `string[]` | hayır | — |
| `definition.query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `definition.query.filters.branch` | `string[]` | hayır | — |
| `definition.query.filters.party` | `string[]` | hayır | — |
| `definition.query.filters.party_city` | `string[]` | hayır | — |
| `definition.query.filters.party_tag` | `string[]` | hayır | — |
| `definition.query.filters.document_tag` | `string[]` | hayır | — |
| `definition.query.filters.currency` | `string[]` | hayır | — |
| `definition.query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `definition.query.filters.tax_code` | `string[]` | hayır | — |
| `definition.query.filters.rate` | `string[]` | hayır | — |
| `definition.query.filters.exemption_code` | `string[]` | hayır | — |
| `definition.query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `definition.query.filters.item` | `string[]` | hayır | — |
| `definition.query.filters.item_tag` | `string[]` | hayır | — |
| `definition.query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `definition.query.filters.unit` | `string[]` | hayır | — |
| `definition.query.filters.vat_rate` | `string[]` | hayır | — |
| `definition.query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `definition.query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `definition.query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `definition.query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `definition.query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `definition.query.period` | `object` | evet | — |
| `definition.query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `definition.query.period.from` | `string` | hayır | — |
| `definition.query.period.to` | `string` | hayır | — |
| `definition.query.scope` | `string` | evet | Değerler: `branch`, `company` |
| `definition.query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `definition.query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `definition.query.sort` | `object` | hayır | — |
| `definition.query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `definition.query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `definition.query.top` | `integer` | hayır | — |
| `definition.query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `definition.query.view` | `object` | hayır | — |
| `definition.query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `definition.query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `definition.period` | `object` | evet | — |
| `definition.period.from` | `string` | evet | — |
| `definition.period.to` | `string` | evet | — |
| `definition.comparePeriod` | `object \| null` | evet | — |
| `definition.comparePeriod.from` | `string` | hayır | — |
| `definition.comparePeriod.to` | `string` | hayır | — |
| `dataHash` | `string \| null` | evet | Rapor verisinin özeti (onaltılık); bitmemiş ya da başarısız kayıtta null. |
| `result` | `object \| null` | evet | Rapor görünümü; yalnız `SUCCEEDED` kayıtta dolu. |
| `result.title` | `string` | hayır | — |
| `result.generatedAt` | `string` | hayır | — |
| `result.timezone` | `string ("Europe/Istanbul")` | hayır | — |
| `result.scope` | `object` | hayır | — |
| `result.scope.kind` | `string` | evet | Değerler: `branch`, `company` |
| `result.scope.branchName` | `string \| null` | evet | — |
| `result.parameters` | `object[]` | hayır | — |
| `result.parameters.key` | `string` | evet | Değerler: `period`, `scope`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `reply_status`, `branch`, `party`, `party_city`, `party_tag`, `document_tag`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `has_exemption_code`, `item`, `item_tag`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind`, `balance_side`, `over_credit_limit` |
| `result.parameters.label` | `string` | evet | — |
| `result.parameters.valueLabel` | `string` | evet | — |
| `result.sections` | `object[]` | hayır | — |
| `result.sections.key` | `string` | evet | — |
| `result.sections.title` | `string` | evet | — |
| `result.sections.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `result.sections.countedSentence` | `string` | evet | — |
| `result.sections.period` | `object` | evet | — |
| `result.sections.period.from` | `string` | evet | — |
| `result.sections.period.to` | `string` | evet | — |
| `result.sections.comparePeriod` | `object \| null` | evet | — |
| `result.sections.comparePeriod.from` | `string` | hayır | — |
| `result.sections.comparePeriod.to` | `string` | hayır | — |
| `result.sections.kpis` | `object[]` | evet | — |
| `result.sections.kpis.measure` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `result.sections.kpis.label` | `string` | evet | — |
| `result.sections.kpis.format` | `string` | evet | Değerler: `money`, `quantity`, `count` |
| `result.sections.kpis.value` | `string \| null` | evet | — |
| `result.sections.kpis.currency` | `string \| null` | evet | — |
| `result.sections.kpis.unit` | `string \| null` | hayır | — |
| `result.sections.kpis.previous` | `string \| null` | hayır | — |
| `result.sections.kpis.changePct` | `string \| null` | hayır | — |
| `result.sections.table` | `object` | evet | — |
| `result.sections.table.columns` | `object[]` | evet | — |
| `result.sections.table.columns.key` | `string` | evet | — |
| `result.sections.table.columns.label` | `string` | evet | — |
| `result.sections.table.columns.kind` | `string` | evet | Değerler: `dimension`, `measure` |
| `result.sections.table.columns.role` | `string` | evet | Değerler: `label`, `key`, `attribute`, `value` |
| `result.sections.table.columns.format` | `string` | evet | Değerler: `money`, `quantity`, `percent`, `count`, `date`, `text` |
| `result.sections.table.columns.hidden` | `boolean` | hayır | — |
| `result.sections.table.columns.dimension` | `string` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `result.sections.table.columns.measure` | `string` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `result.sections.table.columns.currency` | `string` | hayır | — |
| `result.sections.table.columns.currencyColumn` | `string` | hayır | — |
| `result.sections.table.columns.unitColumn` | `string` | hayır | — |
| `result.sections.table.rows` | `object[]` | evet | — |
| `result.sections.table.otherRow` | `object \| null` | evet | — |
| `result.sections.table.otherRow.label` | `string` | hayır | — |
| `result.sections.table.otherRow.rowCount` | `integer` | hayır | — |
| `result.sections.table.otherRow.cells` | `object` | hayır | — |
| `result.sections.table.totalRow` | `object \| null` | evet | — |
| `result.sections.table.rowsOmitted` | `integer` | evet | — |
| `result.sections.chart` | `object \| null` | evet | — |
| `result.sections.chart.kind` | `string` | hayır | Değerler: `bar`, `stacked_bar`, `line` |
| `result.sections.chart.format` | `string` | hayır | Değerler: `money`, `quantity`, `count` |
| `result.sections.chart.currency` | `string \| null` | hayır | — |
| `result.sections.chart.categories` | `string[]` | hayır | — |
| `result.sections.chart.series` | `object[]` | hayır | — |
| `result.sections.chart.series.key` | `string` | evet | — |
| `result.sections.chart.series.label` | `string` | evet | — |
| `result.sections.chart.series.values` | `string \| null[]` | evet | — |
| `result.sections.chart.series.isOther` | `boolean` | hayır | — |
| `result.sections.warnings` | `object[]` | evet | — |
| `result.sections.warnings.code` | `string` | evet | Değerler: `RATE_MISSING`, `PARTIAL_VISIBILITY`, `PARTIAL_COMPANY_SCOPE`, `LINE_MISMATCH`, `CURRENCY_MISMATCH`, `TAX_DATA_MISSING`, `MIXED_UNITS`, `MULTI_VAT_LINE`, `SNAPSHOT_TRUNCATED`, `TAX_FACTS_MISSING`, `STOCK_PENDING_EXCLUDED`, `STOCK_LINES_UNCOUNTED`, `STOCK_COST_APPROXIMATE`, `PROFIT_LINES_EXCLUDED`, `PROFIT_UNINVOICED_DESPATCH` |
| `result.sections.warnings.message` | `string` | evet | — |
| `result.sections.warnings.count` | `integer` | hayır | — |
| `result.sections.notes` | `object[]` | evet | — |
| `result.sections.notes.code` | `string` | evet | Değerler: `TAX_DISCLAIMER`, `LEDGER_SIGN`, `CLOSING_BALANCE_TODAY`, `STOCK_COST_RULE` |
| `result.sections.notes.text` | `string` | evet | — |
| `result.sections.partial` | `boolean` | evet | — |
| `result.dataHash` | `string` | hayır | — |
| `result.rule` | `string` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/report-runs/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "title": "örnek",
  "status": "RUNNING",
  "errorCode": "örnek",
  "originKind": "USER",
  "isAdhoc": true,
  "querySetId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "querySetVersion": 1,
  "presetKey": "örnek",
  "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "requestedBy": "örnek",
  "startedAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/reports/runs-get/
