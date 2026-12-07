# Rapor üret

`POST /v1/report-runs`

- İşlem kimliği: `postReportRuns`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/runs-create/

Bir rapor setinden, ön tanımlı rapordan ya da geçici tanımdan rapor kaydı üretir.

Gövdede `querySetId`, `presetKey` ya da `definition` alanlarından tam biri verilir; `title` yalnız `definition` ile verilebilir. Üretim eşzamansızdır: kayıt `RUNNING` olarak açılır ve arka planda üretilir. İstek en çok `waitMs` kadar (varsayılan 20000, en çok 25000 ms) bekler: üretim bu sürede biterse kayıt 201 ile döner, bitmezse 202 ile kimlik döner ve kayıt `GET /v1/report-runs/:id` ile yoklanır. Kayıt açıldıysa yanıtta her zaman `X-Report-Run-Id` başlığı bulunur. Üretim başarısız biterse kayıt yine oluşur (`FAILED`); yanıt hata kodunun durumunu taşır ve kayıt kimliği başlıktadır. Aynı `idempotencyKey` ile yinelenen istek yeni kayıt açmaz, mevcut kaydı döndürür. Firma başına eşzamanlı rapor işi sınırı doluysa istek kayıt açılmadan 429 ve `Retry-After` ile reddedilir. Kayıt yalnız onu üreten anahtara ve `analytics:manage` sahibine görünür; kaydın veri ailelerinin görme izinleri de gerekir. Görülemeyen kayıt 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `querySetId` | `string` | hayır | — |
| `presetKey` | `string` | hayır | — |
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
| `title` | `string` | hayır | — |
| `parameters` | `object` | hayır | — |
| `waitMs` | `integer` | hayır | — |
| `idempotencyKey` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Rapor üretildi; kayıt hazır. |
| 202 | Üretim sürüyor; kaydı kimliğiyle yoklayın. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamlı (`scope: branch`) istekte etkin şube yok: `X-Branch` başlığını verin.
- REPORT_FILTER_NOT_FOUND (400) — Süzgeçteki kayıt bulunamadı. Ne yapmalı: Süzgeç değerlerini süzgeç değerleri ucundan alıp isteği yineleyin. Bu uçta: Süzgeçte verilen kimliklerden biri (taraf, kalem vb.) yok ya da anahtar onu göremiyor.
- REPORT_TOO_MANY_GROUPS (400) — Kırılım çok fazla değer üretiyor. Ne yapmalı: Süzgeç ekleyin, dönemi daraltın ya da kırılımı değiştirip isteği yineleyin. Bu uçta: Kırılım çok fazla değer üretti. Rapor kaydı oluşmuştur (`FAILED`); kimliği `X-Report-Run-Id` başlığındadır.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir; aynı `idempotencyKey` başka bir rapor isteğinde kullanılmışsa da bu kod döner.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma kapsamı (`scope: company`) anahtarda ayrıca `company:manage` ister.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Tarifteki veri ailesini görme izni anahtarda yok; gövdedeki `permission` eksik izni verir.
- REPORT_PRESET_NOT_FOUND (404) — Ön tanımlı rapor bulunamadı. Ne yapmalı: Geçerli anahtarı rapor setleri listesindeki `presets` dizisinden alıp isteği yineleyin. Bu uçta: `presetKey` tanımlı ön tanımlı raporlardan hiçbirine karşılık gelmiyor.
- REPORT_SET_NOT_FOUND (404) — Rapor seti bulunamadı. Ne yapmalı: Kimliği rapor setleri listesinden alıp isteği yineleyin. Bu uçta: `querySetId` ile set yok ya da anahtar bu seti göremiyor.
- REPORT_SET_ARCHIVED (409) — Rapor seti arşivlenmiş. Ne yapmalı: Gerekiyorsa aynı tanımla yeni bir rapor seti oluşturun.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- REPORT_BUSY (429) — Rapor üretim kapasitesi dolu. Ne yapmalı: `Retry-After` başlığındaki süre kadar bekleyip isteği yineleyin. Bu uçta: Firma başına aynı anda en çok iki rapor işi (önizleme, döküm ve üretim aynı sayacı paylaşır) çalışır; yanıttaki `Retry-After` (saniye) kadar bekleyip yineleyin.
- REPORT_INTERNAL (500) — Rapor üretilemedi. Ne yapmalı: İsteği bir kez yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Üretim beklenmedik biçimde başarısız oldu. Rapor kaydı oluşmuştur (`FAILED`); kimliği `X-Report-Run-Id` başlığındadır.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.
- REPORT_INTERRUPTED (503) — Rapor üretimi yarıda kaldı. Ne yapmalı: Raporu yeniden üretin. Bu uçta: Aynı `idempotencyKey` ile yinelenen istek, yarıda kalmış eski kaydı döndürdü. Rapor kaydı oluşmuştur (`FAILED`); kimliği `X-Report-Run-Id` başlığındadır.
- REPORT_TIMEOUT (503) — Rapor süre sınırını aştı. Ne yapmalı: Dönemi ya da kapsamı daraltıp isteği yineleyin. Bu uçta: Üretim süre sınırını aştı. Rapor kaydı oluşmuştur (`FAILED`); kimliği `X-Report-Run-Id` başlığındadır.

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
curl -X POST "https://api-sandbox.belgeniz.com/v1/report-runs" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 201`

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

Sayfa: https://docs.belgeniz.com/api/reports/runs-create/
