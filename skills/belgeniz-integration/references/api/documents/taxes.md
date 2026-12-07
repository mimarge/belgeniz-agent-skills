# Belgenin vergi dökümü

`GET /v1/documents/{id}/taxes`

- İşlem kimliği: `getDocumentsByIdTaxes`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/taxes/

Belgenin vergi, tevkifat ve muafiyet dökümünü, belge toplamlarını ve istenirse kalem bazında vergileri döner.

Döküm belgeden çıkarılmış vergi olgularından okunur; olgular henüz çıkarılmadıysa ya da eskiyse `warnings` içinde belirtilir. Kalem dökümü `lines=1` ile sayfalı döner (varsayılan 50, en çok 200).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `lines` | query | `string` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Vergi dökümü. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge yok, kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `document_id` | `string` | evet | — |
| `document_type` | `string` | evet | — |
| `currency` | `string \| null` | evet | — |
| `exchange_rate` | `string \| null` | evet | — |
| `type_code` | `string \| null` | evet | — |
| `facts_version` | `integer \| null` | evet | — |
| `facts_status` | `string \| null` | evet | — |
| `taxes` | `object[]` | evet | — |
| `taxes.tax_code` | `string` | evet | — |
| `taxes.name` | `string` | evet | — |
| `taxes.percent` | `string \| null` | evet | — |
| `taxes.taxable` | `string \| null` | evet | — |
| `taxes.amount` | `string \| null` | evet | — |
| `taxes.taxable_try` | `string \| null` | evet | — |
| `taxes.amount_try` | `string \| null` | evet | — |
| `withholdings` | `object[]` | evet | — |
| `withholdings.tax_code` | `string` | evet | — |
| `withholdings.name` | `string` | evet | — |
| `withholdings.percent` | `string \| null` | evet | — |
| `withholdings.taxable` | `string \| null` | evet | — |
| `withholdings.amount` | `string \| null` | evet | — |
| `withholdings.taxable_try` | `string \| null` | evet | — |
| `withholdings.amount_try` | `string \| null` | evet | — |
| `exemptions` | `object[]` | evet | — |
| `exemptions.exemption_code` | `string` | evet | — |
| `exemptions.name` | `string` | evet | — |
| `exemptions.taxable` | `string \| null` | evet | — |
| `exemptions.taxable_try` | `string \| null` | evet | — |
| `exemptions.reasons` | `object[]` | evet | — |
| `exemptions.reasons.text` | `string` | evet | — |
| `exemptions.reasons.label` | `string` | evet | — |
| `totals` | `object` | evet | — |
| `totals.line_extension` | `string \| null` | evet | — |
| `totals.allowance_total` | `string \| null` | evet | — |
| `totals.charge_total` | `string \| null` | evet | — |
| `totals.tax_exclusive` | `string \| null` | evet | — |
| `totals.tax_inclusive` | `string \| null` | evet | — |
| `totals.tax_total` | `string \| null` | evet | — |
| `totals.vat_total` | `string \| null` | evet | — |
| `totals.withholding_total` | `string \| null` | evet | — |
| `totals.payable` | `string \| null` | evet | — |
| `totals_try` | `object \| null` | evet | Belge TL dışındaysa TL karşılıkları; kur yoksa ya da belge TL ise null. |
| `totals_try.line_extension` | `string \| null` | hayır | — |
| `totals_try.allowance_total` | `string \| null` | hayır | — |
| `totals_try.charge_total` | `string \| null` | hayır | — |
| `totals_try.tax_exclusive` | `string \| null` | hayır | — |
| `totals_try.tax_inclusive` | `string \| null` | hayır | — |
| `totals_try.tax_total` | `string \| null` | hayır | — |
| `totals_try.vat_total` | `string \| null` | hayır | — |
| `totals_try.withholding_total` | `string \| null` | hayır | — |
| `totals_try.payable` | `string \| null` | hayır | — |
| `warnings` | `object[]` | evet | — |
| `warnings.code` | `string` | evet | Değerler: `TAX_FACTS_PENDING`, `TAX_FACTS_STALE`, `PARSE_ERROR`, `NO_TAX_DATA`, `LINE_MISMATCH`, `CURRENCY_MISMATCH`, `MULTI_VAT_LINE`, `DUPLICATE_LINE_NO`, `SECONDARY_CURRENCY_BLOCKS`, `RATE_MISSING` |
| `warnings.message` | `string` | evet | — |
| `warnings.count` | `integer` | hayır | — |
| `lines` | `object \| null` | evet | Yalnız `lines=1` ile dolar. |
| `lines.total` | `integer` | hayır | — |
| `lines.offset` | `integer` | hayır | — |
| `lines.limit` | `integer` | hayır | — |
| `lines.items` | `object[]` | hayır | — |
| `lines.items.line_no` | `integer` | evet | — |
| `lines.items.line_id` | `string \| null` | evet | — |
| `lines.items.name` | `string` | evet | — |
| `lines.items.quantity` | `string \| null` | evet | — |
| `lines.items.unit` | `string \| null` | evet | — |
| `lines.items.unit_price` | `string \| null` | evet | — |
| `lines.items.net_amount` | `string \| null` | evet | — |
| `lines.items.allowance_amount` | `string \| null` | evet | — |
| `lines.items.vat_rate` | `string \| null` | evet | Kalemde birden çok KDV alt toplamı varsa null. |
| `lines.items.taxes` | `object[]` | evet | — |
| `lines.items.taxes.tax_code` | `string` | evet | — |
| `lines.items.taxes.name` | `string` | evet | — |
| `lines.items.taxes.percent` | `string \| null` | evet | — |
| `lines.items.taxes.taxable` | `string \| null` | evet | — |
| `lines.items.taxes.amount` | `string \| null` | evet | — |
| `lines.items.taxes.taxable_try` | `string \| null` | evet | — |
| `lines.items.taxes.amount_try` | `string \| null` | evet | — |
| `lines.items.withholdings` | `object[]` | evet | — |
| `lines.items.withholdings.tax_code` | `string` | evet | — |
| `lines.items.withholdings.name` | `string` | evet | — |
| `lines.items.withholdings.percent` | `string \| null` | evet | — |
| `lines.items.withholdings.taxable` | `string \| null` | evet | — |
| `lines.items.withholdings.amount` | `string \| null` | evet | — |
| `lines.items.withholdings.taxable_try` | `string \| null` | evet | — |
| `lines.items.withholdings.amount_try` | `string \| null` | evet | — |
| `lines.items.exemptions` | `object[]` | evet | — |
| `lines.items.exemptions.exemption_code` | `string` | evet | — |
| `lines.items.exemptions.name` | `string` | evet | — |
| `lines.items.exemptions.taxable` | `string \| null` | evet | — |
| `lines.items.exemptions.taxable_try` | `string \| null` | evet | — |
| `lines.items.exemptions.reasons` | `object[]` | evet | — |
| `lines.items.exemptions.reasons.text` | `string` | evet | — |
| `lines.items.exemptions.reasons.label` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/taxes" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "document_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "document_type": "örnek",
  "currency": "TRY",
  "exchange_rate": "örnek",
  "type_code": "örnek",
  "facts_version": 1,
  "facts_status": "örnek",
  "taxes": [
    {
      "tax_code": "örnek",
      "name": "örnek",
      "percent": "örnek",
      "taxable": "örnek",
      "amount": "100.00",
      "taxable_try": "örnek",
      "amount_try": "örnek"
    }
  ],
  "withholdings": [
    {
      "tax_code": "örnek",
      "name": "örnek",
      "percent": "örnek",
      "taxable": "örnek",
      "amount": "100.00",
      "taxable_try": "örnek",
      "amount_try": "örnek"
    }
  ],
  "exemptions": [
    {
      "exemption_code": "örnek",
      "name": "örnek",
      "taxable": "örnek",
      "taxable_try": "örnek",
      "reasons": [
        {}
      ]
    }
  ],
  "totals": {
    "line_extension": "örnek",
    "allowance_total": "örnek",
    "charge_total": "örnek",
    "tax_exclusive": "örnek",
    "tax_inclusive": "örnek",
    "tax_total": "örnek",
    "vat_total": "örnek",
    "withholding_total": "örnek",
    "payable": "örnek"
  },
  "totals_try": {
    "line_extension": "örnek",
    "allowance_total": "örnek",
    "charge_total": "örnek",
    "tax_exclusive": "örnek",
    "tax_inclusive": "örnek",
    "tax_total": "örnek",
    "vat_total": "örnek",
    "withholding_total": "örnek",
    "payable": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/taxes/
