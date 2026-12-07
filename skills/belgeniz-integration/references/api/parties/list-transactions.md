# Cari tahsilat ve tediyelerini listele

`GET /v1/parties/{id}/transactions`

- İşlem kimliği: `getPartiesByIdTransactions`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:view_financials`
- Ortam: Test ve canlı
- Sayfa: /api/parties/list-transactions/

Carinin tahsilat ve tediyelerini işlem tarihine göre yeniden eskiye döner.

En çok 500 satır döner; sayfalama yoktur. Yalnız mali görme izniniz olan şubelerin kayıtları listelenir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İşlemler. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `transactions` | `object[]` | evet | — |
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
| `transactions.documents` | `object[]` | evet | İşlemin bağlandığı belgeler. |
| `transactions.documents.document_id` | `string` | evet | — |
| `transactions.documents.amount` | `string` | evet | Belgeye bağlanan tutar, 2 ondalık. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/transactions" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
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
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/parties/list-transactions/
