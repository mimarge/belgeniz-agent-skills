# Belgenin zarf etiketleri

`GET /v1/documents/{id}/envelope-aliases`

- İşlem kimliği: `getDocumentsByIdEnvelopeAliases`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/envelope-aliases/

Belgenin ve yanıt zarfının gönderici/alıcı etiketlerini (posta kutusu) döner.

Her etiketin nereden geldiği `source` alanında döner. Zarf bilgisi yoksa ilgili alan null döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `branch_scope` | query | `string` | hayır | `all`: belge anahtarın etkin şubesinde olmasa da okunur (görme izni yine gerekir). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Zarf etiketleri. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok ya da anahtarın etkin şubesinde değil; başka şubedeki belge için `branch_scope=all` verin.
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
| `envelope` | `object \| null` | evet | — |
| `envelope.envelope_id` | `string \| null` | hayır | — |
| `envelope.sender_alias` | `string \| null` | hayır | — |
| `envelope.receiver_alias` | `string \| null` | hayır | — |
| `envelope.source` | `string \| null` | hayır | — |
| `reply_envelope` | `object \| null` | evet | — |
| `reply_envelope.envelope_id` | `string \| null` | hayır | — |
| `reply_envelope.sender_alias` | `string \| null` | hayır | — |
| `reply_envelope.receiver_alias` | `string \| null` | hayır | — |
| `reply_envelope.source` | `string \| null` | hayır | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/envelope-aliases" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "envelope": {
    "envelope_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sender_alias": "örnek",
    "receiver_alias": "örnek",
    "source": "record"
  },
  "reply_envelope": {
    "envelope_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "sender_alias": "örnek",
    "receiver_alias": "örnek",
    "source": "record"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/envelope-aliases/
