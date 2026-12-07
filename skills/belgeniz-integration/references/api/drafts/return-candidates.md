# İade edilebilecek belgeler

`GET /v1/return-candidates`

- İşlem kimliği: `getReturnCandidates`
- Alan: Taslaklar
- Kademe: İleri
- Gereken izin: `invoice:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/return-candidates/

İade faturası taslağında kaynak seçmek için iade edilebilecek belgeleri sayfalı döner (varsayılan 20, en çok 100).

Varsayılan tarih penceresi yoktur. Etkin şube varsa yalnız o şubenin belgeleri döner. Adayın iade bağı anahtarın göremediği bir belgeyle ise `return_link` null döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `type` | query | `string` | hayır | — |
| `counterparty_vkn` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `issued_from` | query | `string` | hayır | — |
| `issued_to` | query | `string` | hayır | — |
| `returnable` | query | `string` | hayır | — |
| `direction` | query | `string` | hayır | — |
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
| `items.type` | `string` | evet | efatura \| earsiv \| eirsaliye \| esmm \| emm (bilinmeyen tür küçük harfle aynen). |
| `items.profile` | `string \| null` | evet | — |
| `items.type_code` | `string \| null` | evet | — |
| `items.issue_date` | `string \| null` | evet | — |
| `items.created_at` | `string` | evet | — |
| `items.direction` | `string` | evet | Değerler: `in`, `out` |
| `items.counterparty_vkn` | `string \| null` | evet | — |
| `items.counterparty_title` | `string \| null` | evet | — |
| `items.total_amount` | `string \| null` | evet | — |
| `items.currency` | `string \| null` | evet | — |
| `items.status` | `string` | evet | — |
| `items.reply_status` | `string` | evet | — |
| `items.returnable` | `boolean` | evet | — |
| `items.reason` | `string \| null` | evet | İade edilemezlik sebebi (iade edilebilirse null). |
| `items.reason_label` | `string \| null` | evet | — |
| `items.return_link` | `object \| null` | evet | — |
| `items.return_link.return_document_id` | `string` | hayır | — |
| `items.return_link.source` | `string \| null` | hayır | — |
| `items.return_link.state` | `string` | hayır | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `items.return_link.state_label` | `string` | hayır | — |
| `has_more` | `boolean` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/return-candidates" \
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
      "type": "örnek",
      "profile": "örnek",
      "type_code": "örnek",
      "issue_date": "örnek",
      "created_at": "2026-12-01T09:00:00Z",
      "direction": "in",
      "counterparty_vkn": "örnek",
      "counterparty_title": "örnek",
      "total_amount": "100.00"
    }
  ],
  "has_more": true
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/return-candidates/
