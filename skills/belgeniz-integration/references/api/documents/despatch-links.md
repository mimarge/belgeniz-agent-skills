# İrsaliye–fatura bağları

`GET /v1/documents/{id}/despatch-links`

- İşlem kimliği: `getDocumentsByIdDespatchLinks`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/despatch-links/

Faturanın bağlı irsaliyelerini ya da irsaliyenin bağlı faturalarını, eşleşme önerileriyle birlikte döner.

Kaldırılmış (`rejected_at` dolu) otomatik bağlar da listelenir. Anahtarın göremediği türdeki karşı belge listelenmez; görünmeyen öneri irsaliyesinin numarası `unmatched_numbers` içinde döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlar ve öneriler. |

## Hatalar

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
| `invoices` | `object[]` | evet | — |
| `invoices.id` | `string` | evet | — |
| `invoices.source` | `string` | evet | Değerler: `SELECTED`, `AUTO_MATCHED`, `MANUAL` |
| `invoices.rejected_at` | `string \| null` | evet | Otomatik eşleşen bağ kaldırıldıysa işaret zamanı; bağ yine listelenir. |
| `invoices.created_at` | `string` | evet | — |
| `invoices.state` | `string` | evet | Değerler: `INVOICED`, `IN_PROGRESS`, `DEAD` |
| `invoices.state_label` | `string` | evet | — |
| `invoices.date_matched` | `boolean \| null` | evet | — |
| `invoices.document` | `object` | evet | — |
| `invoices.document.id` | `string` | evet | — |
| `invoices.document.ettn` | `string` | evet | — |
| `invoices.document.document_number` | `string \| null` | evet | — |
| `invoices.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `invoices.document.type` | `string` | evet | — |
| `invoices.document.status` | `string` | evet | — |
| `invoices.document.issue_date` | `string \| null` | evet | — |
| `invoices.document.sender_vkn_tckn` | `string` | evet | — |
| `invoices.document.sender_title` | `string \| null` | evet | — |
| `invoices.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `invoices.document.receiver_title` | `string \| null` | evet | — |
| `invoices.document.total_amount` | `string \| null` | evet | — |
| `invoices.document.currency` | `string \| null` | evet | — |
| `despatches` | `object[]` | evet | — |
| `despatches.id` | `string` | evet | — |
| `despatches.source` | `string` | evet | Değerler: `SELECTED`, `AUTO_MATCHED`, `MANUAL` |
| `despatches.rejected_at` | `string \| null` | evet | Otomatik eşleşen bağ kaldırıldıysa işaret zamanı; bağ yine listelenir. |
| `despatches.created_at` | `string` | evet | — |
| `despatches.state` | `string` | evet | Değerler: `INVOICED`, `IN_PROGRESS`, `DEAD` |
| `despatches.state_label` | `string` | evet | — |
| `despatches.date_matched` | `boolean \| null` | evet | — |
| `despatches.document` | `object` | evet | — |
| `despatches.document.id` | `string` | evet | — |
| `despatches.document.ettn` | `string` | evet | — |
| `despatches.document.document_number` | `string \| null` | evet | — |
| `despatches.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `despatches.document.type` | `string` | evet | — |
| `despatches.document.status` | `string` | evet | — |
| `despatches.document.issue_date` | `string \| null` | evet | — |
| `despatches.document.sender_vkn_tckn` | `string` | evet | — |
| `despatches.document.sender_title` | `string \| null` | evet | — |
| `despatches.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `despatches.document.receiver_title` | `string \| null` | evet | — |
| `despatches.document.total_amount` | `string \| null` | evet | — |
| `despatches.document.currency` | `string \| null` | evet | — |
| `suggestions` | `object[]` | evet | — |
| `suggestions.reference` | `string` | evet | — |
| `suggestions.reference_date` | `string \| null` | evet | — |
| `suggestions.document` | `object` | evet | — |
| `suggestions.document.id` | `string` | evet | — |
| `suggestions.document.ettn` | `string` | evet | — |
| `suggestions.document.document_number` | `string \| null` | evet | — |
| `suggestions.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `suggestions.document.type` | `string` | evet | — |
| `suggestions.document.status` | `string` | evet | — |
| `suggestions.document.issue_date` | `string \| null` | evet | — |
| `suggestions.document.sender_vkn_tckn` | `string` | evet | — |
| `suggestions.document.sender_title` | `string \| null` | evet | — |
| `suggestions.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `suggestions.document.receiver_title` | `string \| null` | evet | — |
| `suggestions.document.total_amount` | `string \| null` | evet | — |
| `suggestions.document.currency` | `string \| null` | evet | — |
| `unmatched_numbers` | `string[]` | evet | Faturada anılan, ancak eşleşen (ya da anahtarın görebildiği) irsaliyesi bulunmayan numaralar. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/despatch-links" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "invoices": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "SELECTED",
      "rejected_at": "2026-12-01T09:00:00Z",
      "created_at": "2026-12-01T09:00:00Z",
      "state": "INVOICED",
      "state_label": "örnek",
      "date_matched": true,
      "document": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "document_number": "örnek",
        "direction": "in",
        "type": "örnek",
        "status": "örnek",
        "issue_date": "örnek",
        "sender_vkn_tckn": "örnek",
        "sender_title": "örnek",
        "receiver_vkn_tckn": "örnek",
        "receiver_title": "örnek",
        "total_amount": "100.00"
      }
    }
  ],
  "despatches": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "SELECTED",
      "rejected_at": "2026-12-01T09:00:00Z",
      "created_at": "2026-12-01T09:00:00Z",
      "state": "INVOICED",
      "state_label": "örnek",
      "date_matched": true,
      "document": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "document_number": "örnek",
        "direction": "in",
        "type": "örnek",
        "status": "örnek",
        "issue_date": "örnek",
        "sender_vkn_tckn": "örnek",
        "sender_title": "örnek",
        "receiver_vkn_tckn": "örnek",
        "receiver_title": "örnek",
        "total_amount": "100.00"
      }
    }
  ],
  "suggestions": [
    {
      "reference": "örnek",
      "reference_date": "örnek",
      "document": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "document_number": "örnek",
        "direction": "in",
        "type": "örnek",
        "status": "örnek",
        "issue_date": "örnek",
        "sender_vkn_tckn": "örnek",
        "sender_title": "örnek",
        "receiver_vkn_tckn": "örnek",
        "receiver_title": "örnek",
        "total_amount": "100.00"
      }
    }
  ],
  "unmatched_numbers": [
    "örnek"
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/despatch-links/
