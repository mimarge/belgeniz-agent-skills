# Belgenin ödemelerini getir

`GET /v1/documents/{id}/payments`

- İşlem kimliği: `getDocumentsByIdPayments`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/parties/document-payments/

Belgenin ödenecek, ödenen ve kalan tutarını ve bağlı tahsilat/tediyeleri döner.

Özet alanları (`payable`, `paid`, `remaining`, `try_equivalent`) için belgeyi görme izni yeter. Tek tek işlemler (`transactions`) yalnız belgenin şubesinde `party:view_financials` izniniz varsa döner; yoksa yanıt yine 200 olur, `transactions` boş dizi ve `transactions_hidden` `true` gelir. `paid` ve `remaining` belgenin tüm şubelerdeki ödemelerini kapsar; `transactions` yalnız görebildiğiniz kayıtlardır, bu yüzden `linked_amount` toplamı `paid`e eşit olmayabilir. `remaining` 0'ın altına inmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belge kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Ödeme durumu. |

## Hatalar

- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, görünmüyor ya da kimlik UUID değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payable` | `string` | evet | Ödenecek tutar, belge biriminde. |
| `paid` | `string` | evet | Belgenin TÜM şubelerdeki bağlı ödemelerinin toplamı. |
| `remaining` | `string` | evet | Kalan; 0'ın altına inmez (fazla ödeme görünmez). |
| `currency` | `string` | evet | — |
| `exchange_rate` | `string \| null` | evet | — |
| `try_equivalent` | `object \| null` | evet | TRY dışı belgede TL karşılıkları; kur yoksa null. |
| `try_equivalent.payable` | `string` | hayır | — |
| `try_equivalent.paid` | `string` | hayır | — |
| `try_equivalent.remaining` | `string` | hayır | — |
| `transactions` | `object[]` | evet | Yalnız görebildiğiniz işlemler; `linked_amount` toplamı `paid`e eşit olmayabilir. Belgenin şubesinde `party:view_financials` izniniz yoksa boş dizidir (`transactions_hidden: true`). |
| `transactions.id` | `string` | evet | — |
| `transactions.party_id` | `string` | evet | — |
| `transactions.branch_id` | `string` | evet | — |
| `transactions.type` | `string` | evet | `COLLECTION` tahsilat (bakiyeyi azaltır), `PAYMENT` tediye (bakiyeyi artırır). Değerler: `COLLECTION`, `PAYMENT` |
| `transactions.method` | `string` | evet | Değerler: `CASH`, `CHECK`, `BILL` |
| `transactions.amount` | `string` | evet | Tutar, kendi biriminde, 2 ondalık. |
| `transactions.currency` | `string` | evet | — |
| `transactions.exchange_rate` | `string \| null` | evet | TRY dışı işlemde kur (en çok 6 ondalık). |
| `transactions.due_date` | `string \| null` | evet | — |
| `transactions.transaction_date` | `string` | evet | İşlem tarihi (YYYY-MM-DD). |
| `transactions.description` | `string \| null` | evet | — |
| `transactions.created_by` | `string \| null` | evet | — |
| `transactions.created_at` | `string` | evet | — |
| `transactions.documents` | `any[]` | evet | — |
| `transactions.linked_amount` | `string` | evet | — |
| `transactions_hidden` | `boolean` | evet | `true`: belgenin şubesinde `party:view_financials` izniniz olmadığı için işlem ayrıntısı gizlendi; özet alanları yine doludur. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/payments" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "payable": "örnek",
  "paid": "örnek",
  "remaining": "örnek",
  "currency": "TRY",
  "exchange_rate": "örnek",
  "try_equivalent": {
    "payable": "örnek",
    "paid": "örnek",
    "remaining": "örnek"
  },
  "transactions": [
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
  ],
  "transactions_hidden": true
}
```

Sayfa: https://docs.belgeniz.com/api/parties/document-payments/
