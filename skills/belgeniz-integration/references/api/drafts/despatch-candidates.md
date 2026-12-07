# Faturalanacak irsaliyeler

`GET /v1/despatch-candidates`

- İşlem kimliği: `getDespatchCandidates`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `despatch:view_out`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/despatch-candidates/

Fatura taslağına bağlanabilecek giden irsaliyeleri faturalanabilirlik bilgisiyle sayfalı döner.

`ids` ile en çok 100 kimlik verilebilir; UUID olmayan kimlik hata vermez, yalnız eşleşmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `counterparty_vkn` | query | `string` | hayır | — |
| `ids` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `issued_from` | query | `string` | hayır | — |
| `issued_to` | query | `string` | hayır | — |
| `invoiceable` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `offset` | query | `integer` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Aday sayfası. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.ettn` | `string` | evet | — |
| `items.document_number` | `string \| null` | evet | — |
| `items.status` | `string` | evet | — |
| `items.reply_status` | `string` | evet | — |
| `items.issue_date` | `string \| null` | evet | — |
| `items.created_at` | `string` | evet | — |
| `items.actual_despatch_date` | `string \| null` | evet | — |
| `items.age_days` | `integer \| null` | evet | — |
| `items.counterparty_vkn` | `string \| null` | evet | — |
| `items.counterparty_title` | `string \| null` | evet | — |
| `items.invoiceable` | `boolean` | evet | — |
| `items.reason` | `string \| null` | evet | Faturalanamazlık sebebi (faturalanabilirse null). |
| `items.reason_label` | `string \| null` | evet | — |
| `items.despatch_invoice` | `object \| null` | evet | — |
| `items.despatch_invoice.state` | `string` | hayır | Değerler: `INVOICED`, `IN_PROGRESS`, `DEAD` |
| `items.despatch_invoice.state_label` | `string` | hayır | — |
| `items.despatch_invoice.count` | `integer` | hayır | — |
| `has_more` | `boolean` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/despatch-candidates" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "document_number": "örnek",
      "status": "örnek",
      "reply_status": "örnek",
      "issue_date": "örnek",
      "created_at": "2026-12-01T09:00:00Z",
      "actual_despatch_date": "örnek",
      "age_days": 1,
      "counterparty_vkn": "örnek",
      "counterparty_title": "örnek",
      "invoiceable": true
    }
  ],
  "has_more": true
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/despatch-candidates/
