# Rapor kataloğunu getir

`GET /v1/reports/catalog`

- İşlem kimliği: `getReportsCatalog`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/catalog/

Rapor tariflerinde kullanılabilen veri kümelerini, ölçüleri, kırılımları, süzgeçleri ve ön tanımlı raporları döner.

Katalog anahtarın izinlerine göre süzülür: görme izni olmayan veri kümesi `available: false` ile gelir. Kod listeleri süzgeç değerlerini (belge tipi, vergi kodu, para birimi vb.) adlarıyla verir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rapor kataloğu. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `datasets` | `object[]` | evet | — |
| `measures` | `object[]` | evet | — |
| `dimensions` | `object[]` | evet | — |
| `filters` | `object[]` | evet | — |
| `rules` | `object[]` | evet | — |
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
| `codeLists` | `object` | evet | Süzgeçlerde kullanılan kod listeleri. |
| `permissions` | `object` | evet | Çağıranın rapor izinleri (`analytics:view`, `analytics:manage`). |
| `permissions.view` | `boolean` | evet | — |
| `permissions.manage` | `boolean` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/reports/catalog" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "datasets": [
    {}
  ],
  "measures": [
    {}
  ],
  "dimensions": [
    {}
  ],
  "filters": [
    {}
  ],
  "rules": [
    {}
  ],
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
  "codeLists": {},
  "permissions": {
    "view": true,
    "manage": true
  }
}
```

Sayfa: https://docs.belgeniz.com/api/reports/catalog/
