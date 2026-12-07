# Belgenin yanıtlarını listele

`GET /v1/documents/{id}/replies`

- İşlem kimliği: `getDocumentsByIdReplies`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/replies/

Belgeye verilen ve belgeye gelen yanıt belgelerini (ticari yanıt, e-İrsaliye yanıtı) GİB zarf durumlarıyla döner; yanıt yoksa boş dizi.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Yanıt belgeleri. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Bu uçta kod `error` alanında: yol parametresi belge kimliği (UUID) değil.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Bu uçta kod `error` alanında. Belge yok, anahtarın şubelerinin dışında ya da etkin şubede (`X-Branch`, yoksa varsayılan, o da yoksa tek şube) değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge anahtarın şubesinde, ancak anahtarın bu belge türünü görme izni yok.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.uuid` | `string` | evet | Yanıt belgesinin UUID'si. |
| `items.kind` | `string` | evet | REPLY ticari yanıt, RECEIPT_REPLY e-İrsaliye yanıtı. Değerler: `REPLY`, `RECEIPT_REPLY` |
| `items.label` | `string` | evet | Görünen ad (ör. "Fatura Yanıtı"). |
| `items.direction` | `string` | evet | out: bizim verdiğimiz yanıt; in: karşı taraftan gelen yanıt. Değerler: `out`, `in` |
| `items.accepted` | `boolean` | evet | Gelen yanıt kabul edilmediyse false; diğerlerinde true. |
| `items.attempt` | `integer \| null` | evet | Giden yanıtın en son zarfının deneme sırası; gelen yanıtta null. |
| `items.envelope_status` | `string \| null` | evet | Giden yanıtın en son zarf durumu; gelen yanıtta null. |
| `items.envelope_status_label` | `string \| null` | evet | — |
| `items.gib_code` | `integer \| null` | evet | — |
| `items.gib_desc` | `string \| null` | evet | — |
| `items.sent_at` | `string \| null` | evet | — |
| `items.created_at` | `string` | evet | — |
| `items.formats` | `string[]` | evet | Görüntülenebilir biçimler. Değerler: `xml`, `html`, `pdf` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/replies" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "uuid": "örnek",
      "kind": "REPLY",
      "label": "örnek",
      "direction": "out",
      "accepted": true,
      "attempt": 1,
      "envelope_status": "örnek",
      "envelope_status_label": "örnek",
      "gib_code": 1,
      "gib_desc": "örnek",
      "sent_at": "2026-12-01T09:00:00Z",
      "created_at": "2026-12-01T09:00:00Z"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/replies/
