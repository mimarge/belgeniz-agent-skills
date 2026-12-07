# Rapor satırlarını dök

`POST /v1/reports/rows`

- İşlem kimliği: `postReportsRows`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/rows/

Bir tarifin ya da rapor kaydındaki bir bölümün satırlarını sayfa sayfa döker.

Gövdede ya `query` (geçici tarif) ya da `runId` ile `sectionKey` (kaydın bölümü) verilir. Veri her istekte canlı okunur ve çağıranın izinleriyle süzülür. Sayfa en çok 200 satırdır; sonraki sayfa için `nextCursor` `cursor` alanına yazılır. Firma başına eşzamanlı rapor işi sınırına dahildir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `runId` | `string` | hayır | — |
| `sectionKey` | `string` | hayır | — |
| `query` | `object` | hayır | — |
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
| `cursor` | `string` | hayır | — |
| `limit` | `integer` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Satır sayfası. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamlı (`scope: branch`) istekte etkin şube yok: `X-Branch` başlığını verin.
- REPORT_CURSOR_INVALID (400) — Sayfa imleci geçersiz. Ne yapmalı: İmleci göndermeden ilk sayfayı yeniden isteyin ve sonraki sayfalar için yanıttaki imleci kullanın. Bu uçta: İmleç bozuk ya da başka bir isteğe ait (tarif, dönem ya da etkin şube değişti); dökümü baştan başlatın.
- REPORT_FILTER_NOT_FOUND (400) — Süzgeçteki kayıt bulunamadı. Ne yapmalı: Süzgeç değerlerini süzgeç değerleri ucundan alıp isteği yineleyin. Bu uçta: Süzgeçte verilen kimliklerden biri (taraf, kalem vb.) yok ya da anahtar onu göremiyor.
- REPORT_ROWS_TOO_MANY (400) — Satır dökümü sınırı aşıyor. Ne yapmalı: Süzgeç ekleyerek ya da dönemi daraltarak raporu yeniden üretin.
- REPORT_TOO_MANY_GROUPS (400) — Kırılım çok fazla değer üretiyor. Ne yapmalı: Süzgeç ekleyin, dönemi daraltın ya da kırılımı değiştirip isteği yineleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövdedeki `issues` dizisi hatalı alanların yolunu ve nedenini verir (tarif alanlarında yol `query.` ile başlar; kayıttan dökümde `sectionKey` kayıtta yoksa yol `sectionKey`).
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma kapsamı (`scope: company`) anahtarda ayrıca `company:manage` ister.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Tarifteki veri ailesini görme izni anahtarda yok; gövdedeki `permission` eksik izni verir.
- REPORT_RUN_NOT_FOUND (404) — Rapor kaydı bulunamadı. Ne yapmalı: Kimliği rapor kayıtları listesinden alıp isteği yineleyin. Bu uçta: Kayıt yok, kimlik UUID değil, süresi dolup silinmiş ya da anahtar bu kaydı göremiyor.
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
| `columns` | `object[]` | evet | — |
| `columns.key` | `string` | evet | — |
| `columns.label` | `string` | evet | — |
| `columns.format` | `string` | evet | — |
| `rows` | `object[]` | evet | — |
| `nextCursor` | `string \| null` | evet | Sonraki sayfanın imleci; son sayfada null. |
| `totals` | `object \| null` | evet | Toplamlar yalnız ilk sayfada; sonraki sayfalarda null. |
| `totals.rowCount` | `integer` | hayır | — |
| `totals.measures` | `object` | hayır | — |
| `totals.currency` | `string \| null` | hayır | Para toplamlarının birimi; karışık birimde null. |
| `totals.quantityUnit` | `string \| null` | hayır | Miktar toplamının birimi; karışık birimde ya da miktar yoksa null. |
| `partial` | `boolean` | evet | İstenen veri ailelerinden biri anahtara gizli olduğu için satırlara girmediyse true. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/reports/rows" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

```json
{
  "columns": [
    {
      "key": "örnek",
      "label": "örnek",
      "format": "örnek"
    }
  ],
  "rows": [
    {}
  ],
  "nextCursor": "örnek",
  "totals": {
    "rowCount": 1,
    "measures": {},
    "currency": "TRY",
    "quantityUnit": "örnek"
  },
  "partial": true
}
```

Sayfa: https://docs.belgeniz.com/api/reports/rows/
