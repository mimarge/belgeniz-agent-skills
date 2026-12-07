# GİB iptal taleplerini listele

`GET /v1/documents/{id}/gib-cancellation`

- İşlem kimliği: `getDocumentsByIdGibCancellation`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/gib-cancellations/

Belgenin GİB iptal taleplerini (yeniden eskiye) döner; talep yoksa boş dizi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İptal talepleri. |

## Hatalar

- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın şubelerinin dışında.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge anahtarın şubesinde, ancak anahtarın bu belge türünü görme izni yok.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | evet | — |
| `requests` | `object[]` | evet | — |
| `requests.id` | `string` | evet | — |
| `requests.state` | `string` | evet | OPEN \| APPROVED \| REJECTED \| EXPIRED \| UNKNOWN |
| `requests.gib_state_text` | `string \| null` | evet | GİB'in ham Türkçe metni. |
| `requests.role` | `string` | evet | — |
| `requests.invoice_number` | `string` | evet | — |
| `requests.payable_amount` | `string` | evet | GİB'e gönderilen tutar metni (iki ondalık). |
| `requests.ettn` | `string \| null` | evet | — |
| `requests.requested_at` | `string` | evet | — |
| `requests.resolved_at` | `string \| null` | evet | — |
| `requests.last_checked_at` | `string \| null` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/gib-cancellation" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "documentId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "requests": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "state": "örnek",
      "gib_state_text": "örnek",
      "role": "örnek",
      "invoice_number": "örnek",
      "payable_amount": "100.00",
      "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "requested_at": "2026-12-01T09:00:00Z",
      "resolved_at": "2026-12-01T09:00:00Z",
      "last_checked_at": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/gib-cancellations/
