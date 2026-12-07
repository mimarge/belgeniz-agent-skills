# Belge ayrıntısı

`GET /v1/documents/{id}/detail`

- İşlem kimliği: `getDocumentsByIdDetail`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/detail/

Belge ayrıntısını, kalemlerini ve iade bağlarını döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belge ayrıntısı. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu uçta kod `error` alanında: belge yok, kimlik bozuk ya da anahtar belgeyi göremiyor.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `document` | `object` | evet | — |
| `document.id` | `string` | evet | — |
| `document.ettn` | `string` | evet | — |
| `document.document_number` | `string \| null` | evet | — |
| `document.type` | `string` | evet | efatura \| earsiv \| eirsaliye \| esmm \| emm (bilinmeyen tür küçük harfle aynen). |
| `document.profile` | `string \| null` | evet | — |
| `document.type_code` | `string \| null` | evet | — |
| `document.issue_date` | `string \| null` | evet | — |
| `document.created_at` | `string` | evet | — |
| `document.direction` | `string` | evet | Değerler: `in`, `out` |
| `document.counterparty_vkn` | `string \| null` | evet | — |
| `document.counterparty_title` | `string \| null` | evet | — |
| `document.total_amount` | `string \| null` | evet | — |
| `document.currency` | `string \| null` | evet | — |
| `document.status` | `string` | evet | — |
| `document.reply_status` | `string` | evet | — |
| `document.returnable` | `boolean` | evet | — |
| `document.reason` | `string \| null` | evet | İade edilemezlik sebebi (iade edilebilirse null). |
| `document.reason_label` | `string \| null` | evet | — |
| `document.return_link` | `object \| null` | evet | — |
| `document.return_link.return_document_id` | `string` | hayır | — |
| `document.return_link.source` | `string \| null` | hayır | — |
| `document.return_link.state` | `string` | hayır | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `document.return_link.state_label` | `string` | hayır | — |
| `document.sender_vkn_tckn` | `string` | evet | — |
| `document.sender_title` | `string \| null` | evet | — |
| `document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `document.receiver_title` | `string \| null` | evet | — |
| `document.reply_reason` | `string \| null` | evet | — |
| `document.envelope_received_at` | `string \| null` | evet | — |
| `lines` | `object[]` | evet | — |
| `lines.line_no` | `integer` | evet | — |
| `lines.line_id` | `string \| null` | evet | — |
| `lines.name` | `string` | evet | — |
| `lines.normalized_name` | `string` | evet | — |
| `lines.quantity` | `string \| null` | evet | — |
| `lines.unit` | `string \| null` | evet | — |
| `lines.unit_price` | `string \| null` | evet | — |
| `lines.line_total` | `string \| null` | evet | — |
| `lines.sellers_item_id` | `string \| null` | evet | — |
| `lines.note` | `string \| null` | evet | — |
| `lines.item_id` | `string \| null` | evet | — |
| `lines.received_qty` | `string \| null` | evet | — |
| `lines.rejected_qty` | `string \| null` | evet | — |
| `lines.short_qty` | `string \| null` | evet | — |
| `lines.oversupply_qty` | `string \| null` | evet | — |
| `doc_lines` | `any[]` | evet | UBL dönüştürücü çıktısı satırlar (aynen). |
| `doc_extras` | `object` | evet | — |
| `doc_extras.notes` | `integer` | evet | — |
| `doc_extras.references` | `integer` | evet | — |
| `doc_extras.attachments` | `integer` | evet | — |
| `doc_extras.templates` | `integer` | evet | — |
| `doc_extras.allowances` | `integer` | evet | — |
| `return_links` | `object` | evet | — |
| `return_links.returns` | `object[]` | evet | — |
| `return_links.returns.id` | `string` | evet | — |
| `return_links.returns.source` | `string` | evet | — |
| `return_links.returns.rejected_at` | `string \| null` | evet | — |
| `return_links.returns.created_at` | `string` | evet | — |
| `return_links.returns.state` | `string` | evet | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `return_links.returns.state_label` | `string` | evet | — |
| `return_links.returns.document` | `object` | evet | — |
| `return_links.returns.document.id` | `string` | evet | — |
| `return_links.returns.document.ettn` | `string` | evet | — |
| `return_links.returns.document.document_number` | `string \| null` | evet | — |
| `return_links.returns.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `return_links.returns.document.type` | `string` | evet | — |
| `return_links.returns.document.status` | `string` | evet | — |
| `return_links.returns.document.issue_date` | `string \| null` | evet | — |
| `return_links.returns.document.sender_vkn_tckn` | `string` | evet | — |
| `return_links.returns.document.sender_title` | `string \| null` | evet | — |
| `return_links.returns.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `return_links.returns.document.receiver_title` | `string \| null` | evet | — |
| `return_links.returns.document.total_amount` | `string \| null` | evet | — |
| `return_links.returns.document.currency` | `string \| null` | evet | — |
| `return_links.returned_by` | `object[]` | evet | — |
| `return_links.returned_by.id` | `string` | evet | — |
| `return_links.returned_by.source` | `string` | evet | — |
| `return_links.returned_by.rejected_at` | `string \| null` | evet | — |
| `return_links.returned_by.created_at` | `string` | evet | — |
| `return_links.returned_by.state` | `string` | evet | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `return_links.returned_by.state_label` | `string` | evet | — |
| `return_links.returned_by.document` | `object` | evet | — |
| `return_links.returned_by.document.id` | `string` | evet | — |
| `return_links.returned_by.document.ettn` | `string` | evet | — |
| `return_links.returned_by.document.document_number` | `string \| null` | evet | — |
| `return_links.returned_by.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `return_links.returned_by.document.type` | `string` | evet | — |
| `return_links.returned_by.document.status` | `string` | evet | — |
| `return_links.returned_by.document.issue_date` | `string \| null` | evet | — |
| `return_links.returned_by.document.sender_vkn_tckn` | `string` | evet | — |
| `return_links.returned_by.document.sender_title` | `string \| null` | evet | — |
| `return_links.returned_by.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `return_links.returned_by.document.receiver_title` | `string \| null` | evet | — |
| `return_links.returned_by.document.total_amount` | `string \| null` | evet | — |
| `return_links.returned_by.document.currency` | `string \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/detail" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "document": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "document_number": "örnek",
    "type": "örnek",
    "profile": "örnek",
    "type_code": "örnek",
    "issue_date": "örnek",
    "created_at": "2026-12-01T09:00:00Z",
    "direction": "in",
    "counterparty_vkn": "örnek",
    "counterparty_title": "örnek",
    "total_amount": "100.00"
  },
  "lines": [
    {
      "line_no": 1,
      "line_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "normalized_name": "örnek",
      "quantity": "örnek",
      "unit": "örnek",
      "unit_price": "örnek",
      "line_total": "örnek",
      "sellers_item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "note": "örnek",
      "item_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "received_qty": "örnek"
    }
  ],
  "doc_lines": [
    "örnek"
  ],
  "doc_extras": {
    "notes": 1,
    "references": 1,
    "attachments": 1,
    "templates": 1,
    "allowances": 1
  },
  "return_links": {
    "returns": [
      {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "source": "örnek",
        "rejected_at": "2026-12-01T09:00:00Z",
        "created_at": "2026-12-01T09:00:00Z",
        "state": "RETURNED",
        "state_label": "örnek",
        "document": {}
      }
    ],
    "returned_by": [
      {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "source": "örnek",
        "rejected_at": "2026-12-01T09:00:00Z",
        "created_at": "2026-12-01T09:00:00Z",
        "state": "RETURNED",
        "state_label": "örnek",
        "document": {}
      }
    ]
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/detail/
