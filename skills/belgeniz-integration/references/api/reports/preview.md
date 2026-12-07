# Rapor önizlemesi al

`POST /v1/reports/preview`

- İşlem kimliği: `postReportsPreview`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/preview/

Bir rapor tarifini kayıt açmadan çalıştırır ve tek bölümlük önizleme döner.

Önizleme en çok 50 satır döner (`limit`) ve rapor kaydı oluşturmaz. Firma başına eşzamanlı rapor işi sınırına dahildir; sınır doluysa istek 429 ve `Retry-After` ile reddedilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `query` | `object` | evet | — |
| `query.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `query.measures` | `string[]` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `query.groupBy` | `string[]` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `query.filters` | `object` | hayır | — |
| `query.filters.direction` | `string[]` | hayır | Değerler: `OUTBOUND`, `INBOUND` |
| `query.filters.document_type` | `string[]` | hayır | Değerler: `EFATURA`, `EARSIV`, `ESMM`, `EMM`, `EIRSALIYE` |
| `query.filters.economic_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return` |
| `query.filters.type_code` | `string[]` | hayır | — |
| `query.filters.profile` | `string[]` | hayır | — |
| `query.filters.reply_status` | `string[]` | hayır | Değerler: `accepted`, `rejected`, `returned`, `awaiting`, `none` |
| `query.filters.branch` | `string[]` | hayır | — |
| `query.filters.party` | `string[]` | hayır | — |
| `query.filters.party_city` | `string[]` | hayır | — |
| `query.filters.party_tag` | `string[]` | hayır | — |
| `query.filters.document_tag` | `string[]` | hayır | — |
| `query.filters.currency` | `string[]` | hayır | — |
| `query.filters.tax_kind` | `string[]` | hayır | Değerler: `TAX`, `WITHHOLDING` |
| `query.filters.tax_code` | `string[]` | hayır | — |
| `query.filters.rate` | `string[]` | hayır | — |
| `query.filters.exemption_code` | `string[]` | hayır | — |
| `query.filters.has_exemption_code` | `boolean (true)` | hayır | — |
| `query.filters.item` | `string[]` | hayır | — |
| `query.filters.item_tag` | `string[]` | hayır | — |
| `query.filters.item_kind` | `string[]` | hayır | Değerler: `stock`, `service`, `unlinked` |
| `query.filters.unit` | `string[]` | hayır | — |
| `query.filters.vat_rate` | `string[]` | hayır | — |
| `query.filters.entry_kind` | `string[]` | hayır | Değerler: `debit_doc`, `credit_doc`, `collection`, `payment` |
| `query.filters.payment_method` | `string[]` | hayır | Değerler: `CASH`, `CHECK`, `BILL` |
| `query.filters.movement_kind` | `string[]` | hayır | Değerler: `sale`, `purchase`, `sale_return`, `purchase_return`, `despatch_out`, `despatch_in`, `adjustment` |
| `query.filters.balance_side` | `string[]` | hayır | Değerler: `debtors`, `creditors`, `nonzero` |
| `query.filters.over_credit_limit` | `boolean (true)` | hayır | — |
| `query.period` | `object` | evet | — |
| `query.period.preset` | `string` | hayır | Değerler: `today`, `yesterday`, `this_week`, `last_week`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year`, `last_year`, `last_7_days`, `last_30_days` |
| `query.period.from` | `string` | hayır | — |
| `query.period.to` | `string` | hayır | — |
| `query.scope` | `string` | evet | Değerler: `branch`, `company` |
| `query.standing` | `string` | hayır | Değerler: `standing`, `cancelled`, `all` |
| `query.finality` | `string` | hayır | Değerler: `all`, `confirmed`, `unconfirmed` |
| `query.sort` | `object` | hayır | — |
| `query.sort.by` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit`, `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `query.sort.dir` | `string` | evet | Değerler: `asc`, `desc` |
| `query.top` | `integer` | hayır | — |
| `query.compare` | `string` | hayır | Değerler: `previous_period`, `previous_year` |
| `query.view` | `object` | hayır | — |
| `query.view.chart` | `string` | evet | Değerler: `none`, `bar`, `stacked_bar`, `line` |
| `query.view.kpis` | `string[]` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `limit` | `integer` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Önizleme. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamlı (`scope: branch`) istekte etkin şube yok: `X-Branch` başlığını verin.
- REPORT_FILTER_NOT_FOUND (400) — Süzgeçteki kayıt bulunamadı. Ne yapmalı: Süzgeç değerlerini süzgeç değerleri ucundan alıp isteği yineleyin. Bu uçta: Süzgeçte verilen kimliklerden biri (taraf, kalem vb.) yok ya da anahtar onu göremiyor.
- REPORT_TOO_MANY_GROUPS (400) — Kırılım çok fazla değer üretiyor. Ne yapmalı: Süzgeç ekleyin, dönemi daraltın ya da kırılımı değiştirip isteği yineleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir (tarif alanlarında yol `query.` ile başlar).
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma kapsamı (`scope: company`) anahtarda ayrıca `company:manage` ister.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Tarifteki veri ailesini görme izni anahtarda yok; gövdedeki `permission` eksik izni verir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- REPORT_BUSY (429) — Rapor üretim kapasitesi dolu. Ne yapmalı: `Retry-After` başlığındaki süre kadar bekleyip isteği yineleyin. Bu uçta: Firma başına aynı anda en çok iki rapor işi (önizleme, döküm ve üretim aynı sayacı paylaşır) çalışır; yanıttaki `Retry-After` (saniye) kadar bekleyip yineleyin.
- REPORT_INTERNAL (500) — Rapor üretilemedi. Ne yapmalı: İsteği bir kez yineleyin; sorun sürerse destekle iletişime geçin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.
- REPORT_TIMEOUT (503) — Rapor süre sınırını aştı. Ne yapmalı: Dönemi ya da kapsamı daraltıp isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `generatedAt` | `string` | evet | — |
| `section` | `object` | evet | Önizleme bölümü (tablo, grafik, göstergeler). |
| `section.key` | `string` | evet | — |
| `section.title` | `string` | evet | — |
| `section.dataset` | `string` | evet | Değerler: `documents`, `document_taxes`, `lines`, `party_ledger`, `stock_movements` |
| `section.countedSentence` | `string` | evet | — |
| `section.period` | `object` | evet | — |
| `section.period.from` | `string` | evet | — |
| `section.period.to` | `string` | evet | — |
| `section.comparePeriod` | `object \| null` | evet | — |
| `section.comparePeriod.from` | `string` | hayır | — |
| `section.comparePeriod.to` | `string` | hayır | — |
| `section.kpis` | `object[]` | evet | — |
| `section.kpis.measure` | `string` | evet | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `section.kpis.label` | `string` | evet | — |
| `section.kpis.format` | `string` | evet | Değerler: `money`, `quantity`, `count` |
| `section.kpis.value` | `string \| null` | evet | — |
| `section.kpis.currency` | `string \| null` | evet | — |
| `section.kpis.unit` | `string \| null` | hayır | — |
| `section.kpis.previous` | `string \| null` | hayır | — |
| `section.kpis.changePct` | `string \| null` | hayır | — |
| `section.table` | `object` | evet | — |
| `section.table.columns` | `object[]` | evet | — |
| `section.table.columns.key` | `string` | evet | — |
| `section.table.columns.label` | `string` | evet | — |
| `section.table.columns.kind` | `string` | evet | Değerler: `dimension`, `measure` |
| `section.table.columns.role` | `string` | evet | Değerler: `label`, `key`, `attribute`, `value` |
| `section.table.columns.format` | `string` | evet | Değerler: `money`, `quantity`, `percent`, `count`, `date`, `text` |
| `section.table.columns.hidden` | `boolean` | hayır | — |
| `section.table.columns.dimension` | `string` | hayır | Değerler: `period:day`, `period:week`, `period:month`, `period:quarter`, `period:year`, `direction`, `document_type`, `economic_kind`, `type_code`, `profile`, `finality`, `reply_status`, `branch`, `party`, `party_city`, `currency`, `tax_kind`, `tax_code`, `rate`, `exemption_code`, `item`, `item_kind`, `unit`, `vat_rate`, `entry_kind`, `payment_method`, `movement_kind` |
| `section.table.columns.measure` | `string` | hayır | Değerler: `count`, `line_extension`, `allowance_total`, `charge_total`, `tax_exclusive`, `tax_total`, `tax_inclusive`, `withholding_total`, `payable`, `taxable`, `tax_amount`, `document_count`, `quantity`, `net_amount`, `allowance`, `line_tax`, `line_count`, `debit`, `credit`, `net`, `closing_balance`, `provision`, `in_qty`, `out_qty`, `net_qty`, `value`, `opening_qty`, `closing_qty`, `opening_value`, `closing_value`, `revenue`, `cogs`, `gross_profit` |
| `section.table.columns.currency` | `string` | hayır | — |
| `section.table.columns.currencyColumn` | `string` | hayır | — |
| `section.table.columns.unitColumn` | `string` | hayır | — |
| `section.table.rows` | `object[]` | evet | — |
| `section.table.otherRow` | `object \| null` | evet | — |
| `section.table.otherRow.label` | `string` | hayır | — |
| `section.table.otherRow.rowCount` | `integer` | hayır | — |
| `section.table.otherRow.cells` | `object` | hayır | — |
| `section.table.totalRow` | `object \| null` | evet | — |
| `section.table.rowsOmitted` | `integer` | evet | — |
| `section.chart` | `object \| null` | evet | — |
| `section.chart.kind` | `string` | hayır | Değerler: `bar`, `stacked_bar`, `line` |
| `section.chart.format` | `string` | hayır | Değerler: `money`, `quantity`, `count` |
| `section.chart.currency` | `string \| null` | hayır | — |
| `section.chart.categories` | `string[]` | hayır | — |
| `section.chart.series` | `object[]` | hayır | — |
| `section.chart.series.key` | `string` | evet | — |
| `section.chart.series.label` | `string` | evet | — |
| `section.chart.series.values` | `string \| null[]` | evet | — |
| `section.chart.series.isOther` | `boolean` | hayır | — |
| `section.warnings` | `object[]` | evet | — |
| `section.warnings.code` | `string` | evet | Değerler: `RATE_MISSING`, `PARTIAL_VISIBILITY`, `PARTIAL_COMPANY_SCOPE`, `LINE_MISMATCH`, `CURRENCY_MISMATCH`, `TAX_DATA_MISSING`, `MIXED_UNITS`, `MULTI_VAT_LINE`, `SNAPSHOT_TRUNCATED`, `TAX_FACTS_MISSING`, `STOCK_PENDING_EXCLUDED`, `STOCK_LINES_UNCOUNTED`, `STOCK_COST_APPROXIMATE`, `PROFIT_LINES_EXCLUDED`, `PROFIT_UNINVOICED_DESPATCH` |
| `section.warnings.message` | `string` | evet | — |
| `section.warnings.count` | `integer` | hayır | — |
| `section.notes` | `object[]` | evet | — |
| `section.notes.code` | `string` | evet | Değerler: `TAX_DISCLAIMER`, `LEDGER_SIGN`, `CLOSING_BALANCE_TODAY`, `STOCK_COST_RULE` |
| `section.notes.text` | `string` | evet | — |
| `section.partial` | `boolean` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/reports/preview" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "dataset": "documents",
      "measures": [
        "count"
      ],
      "period": {
        "preset": "today"
      },
      "scope": "branch"
    }
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "generatedAt": "2026-12-01T09:00:00Z",
  "section": {
    "key": "örnek",
    "title": "örnek",
    "dataset": "documents",
    "countedSentence": "örnek",
    "period": {
      "from": "2026-12-01",
      "to": "2026-12-01"
    },
    "comparePeriod": {
      "from": "2026-12-01",
      "to": "2026-12-01"
    },
    "kpis": [
      {
        "measure": "count",
        "label": "örnek",
        "format": "money",
        "value": "örnek",
        "currency": "TRY",
        "unit": "örnek",
        "previous": "örnek",
        "changePct": "örnek"
      }
    ],
    "table": {
      "columns": [
        {}
      ],
      "rows": [
        {}
      ],
      "otherRow": {
        "label": "örnek",
        "rowCount": 1,
        "cells": {}
      },
      "totalRow": {},
      "rowsOmitted": 1
    },
    "chart": {
      "kind": "bar",
      "format": "money",
      "currency": "TRY",
      "categories": [
        "örnek"
      ],
      "series": [
        {}
      ]
    },
    "warnings": [
      {
        "code": "RATE_MISSING",
        "message": "örnek",
        "count": 1
      }
    ],
    "notes": [
      {
        "code": "TAX_DISCLAIMER",
        "text": "örnek"
      }
    ],
    "partial": true
  }
}
```

Sayfa: https://docs.belgeniz.com/api/reports/preview/
