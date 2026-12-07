# Tahsilat ya da tediyeyi getir

`GET /v1/party-transactions/{id}`

- İşlem kimliği: `getPartyTransactionsById`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view_financials`
- Ortam: Test ve canlı
- Sayfa: /api/parties/get-transaction/

Tek bir tahsilat ya da tediye kaydını belge bağlarıyla döner.

İzin kaydın şubesinde de aranır. Kaydın carisi size görünmüyorsa (cari ayrımı şube bazlıysa) kayıt yokmuş gibi 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Tahsilat/tediye kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kayıt. |

## Hatalar

- TRANSACTION_NOT_FOUND (404) — Tahsilat ya da tediye bulunamadı. Ne yapmalı: Kimliği carinin işlem listesinden alın ve anahtarın kaydın şubesine yetkili olduğunu denetleyin. Bu uçta: Kayıt yok, görünmüyor, carisi size görünmüyor ya da kimlik UUID değil (hepsinde aynı gövde).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `party_id` | `string` | evet | — |
| `branch_id` | `string` | evet | — |
| `type` | `string` | evet | `COLLECTION` tahsilat (bakiyeyi azaltır), `PAYMENT` tediye (bakiyeyi artırır). Değerler: `COLLECTION`, `PAYMENT` |
| `method` | `string` | evet | Değerler: `CASH`, `CHECK`, `BILL` |
| `amount` | `string` | evet | Tutar, kendi biriminde, 2 ondalık. |
| `currency` | `string` | evet | — |
| `exchange_rate` | `string \| null` | evet | TRY dışı işlemde kur (en çok 6 ondalık). |
| `due_date` | `string \| null` | evet | — |
| `transaction_date` | `string` | evet | İşlem tarihi (YYYY-MM-DD). |
| `description` | `string \| null` | evet | — |
| `created_by` | `string \| null` | evet | — |
| `created_at` | `string` | evet | — |
| `documents` | `object[]` | evet | İşlemin bağlandığı belgeler. |
| `documents.document_id` | `string` | evet | — |
| `documents.amount` | `string` | evet | Belgeye bağlanan tutar, 2 ondalık. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/party-transactions/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "type": "COLLECTION",
  "method": "CASH",
  "amount": "100.00",
  "currency": "TRY",
  "exchange_rate": "örnek",
  "due_date": "örnek",
  "transaction_date": "örnek",
  "description": "örnek",
  "created_by": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/parties/get-transaction/
