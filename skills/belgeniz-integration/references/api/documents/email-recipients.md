# Belge e-posta alıcı önerileri

`GET /v1/documents/{id}/email-recipients`

- İşlem kimliği: `getDocumentsByIdEmailRecipients`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/email-recipients/

Belgeyi e-postayla göndermek için alıcı önerilerini, varsayılan konu/alıcıları ve ek seçeneklerini döner.

Öneriler belgedeki, cari kartındaki ve kişi kayıtlarındaki adreslerden derlenir. Gönderim engelliyse `blocked` dolar.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Alıcı önerileri. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok ya da anahtarın etkin şubesinde değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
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
| `document.number` | `string \| null` | evet | — |
| `document.typeLabel` | `string` | evet | — |
| `document.direction` | `string` | evet | Değerler: `OUTBOUND`, `INBOUND` |
| `document.counterparty` | `string \| null` | evet | — |
| `suggestions` | `object[]` | evet | — |
| `suggestions.address` | `string` | evet | — |
| `suggestions.source` | `string` | evet | Değerler: `document`, `party`, `contact` |
| `suggestions.label` | `string` | evet | — |
| `defaults` | `object` | evet | — |
| `defaults.to` | `string[]` | evet | — |
| `defaults.subject` | `string` | evet | — |
| `defaults.replyTo` | `string \| null` | evet | — |
| `defaults.fromName` | `string` | evet | — |
| `attachments` | `object` | evet | — |
| `attachments.pdf` | `boolean` | evet | — |
| `attachments.xml` | `boolean` | evet | — |
| `attachments.xmlRequired` | `boolean` | evet | — |
| `maxRecipients` | `integer` | evet | — |
| `canSend` | `boolean` | evet | — |
| `blocked` | `string \| null` | evet | Gönderim engelliyse sebep; değilse null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/email-recipients" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "document": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "number": "örnek",
    "typeLabel": "örnek",
    "direction": "OUTBOUND",
    "counterparty": "örnek"
  },
  "suggestions": [
    {
      "address": "örnek",
      "source": "document",
      "label": "örnek"
    }
  ],
  "defaults": {
    "to": [
      "örnek"
    ],
    "subject": "örnek",
    "replyTo": "örnek",
    "fromName": "örnek"
  },
  "attachments": {
    "pdf": true,
    "xml": true,
    "xmlRequired": true
  },
  "maxRecipients": 1,
  "canSend": true,
  "blocked": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/documents/email-recipients/
