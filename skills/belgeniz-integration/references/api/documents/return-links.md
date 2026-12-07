# İade bağları

`GET /v1/documents/{id}/return-links`

- İşlem kimliği: `getDocumentsByIdReturnLinks`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/return-links/

Belgenin iade ettiği belgeleri (`returns`) ve onu iade eden belgeleri (`returned_by`) döner.

Anahtarın göremediği türdeki karşı belge listelenmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İade bağları. |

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
| `returns` | `object[]` | evet | — |
| `returns.id` | `string` | evet | — |
| `returns.source` | `string` | evet | — |
| `returns.rejected_at` | `string \| null` | evet | — |
| `returns.created_at` | `string` | evet | — |
| `returns.state` | `string` | evet | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `returns.state_label` | `string` | evet | — |
| `returns.document` | `object` | evet | — |
| `returns.document.id` | `string` | evet | — |
| `returns.document.ettn` | `string` | evet | — |
| `returns.document.document_number` | `string \| null` | evet | — |
| `returns.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `returns.document.type` | `string` | evet | — |
| `returns.document.status` | `string` | evet | — |
| `returns.document.issue_date` | `string \| null` | evet | — |
| `returns.document.sender_vkn_tckn` | `string` | evet | — |
| `returns.document.sender_title` | `string \| null` | evet | — |
| `returns.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `returns.document.receiver_title` | `string \| null` | evet | — |
| `returns.document.total_amount` | `string \| null` | evet | — |
| `returns.document.currency` | `string \| null` | evet | — |
| `returned_by` | `object[]` | evet | — |
| `returned_by.id` | `string` | evet | — |
| `returned_by.source` | `string` | evet | — |
| `returned_by.rejected_at` | `string \| null` | evet | — |
| `returned_by.created_at` | `string` | evet | — |
| `returned_by.state` | `string` | evet | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `returned_by.state_label` | `string` | evet | — |
| `returned_by.document` | `object` | evet | — |
| `returned_by.document.id` | `string` | evet | — |
| `returned_by.document.ettn` | `string` | evet | — |
| `returned_by.document.document_number` | `string \| null` | evet | — |
| `returned_by.document.direction` | `string` | evet | Değerler: `in`, `out` |
| `returned_by.document.type` | `string` | evet | — |
| `returned_by.document.status` | `string` | evet | — |
| `returned_by.document.issue_date` | `string \| null` | evet | — |
| `returned_by.document.sender_vkn_tckn` | `string` | evet | — |
| `returned_by.document.sender_title` | `string \| null` | evet | — |
| `returned_by.document.receiver_vkn_tckn` | `string \| null` | evet | — |
| `returned_by.document.receiver_title` | `string \| null` | evet | — |
| `returned_by.document.total_amount` | `string \| null` | evet | — |
| `returned_by.document.currency` | `string \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/return-links" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "returns": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "örnek",
      "rejected_at": "2026-12-01T09:00:00Z",
      "created_at": "2026-12-01T09:00:00Z",
      "state": "RETURNED",
      "state_label": "örnek",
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
  "returned_by": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "örnek",
      "rejected_at": "2026-12-01T09:00:00Z",
      "created_at": "2026-12-01T09:00:00Z",
      "state": "RETURNED",
      "state_label": "örnek",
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
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/return-links/
