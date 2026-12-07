# İrsaliye–fatura bağı kur

`POST /v1/documents/{id}/despatch-links`

- İşlem kimliği: `postDocumentsByIdDespatchLinks`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `document:link`
- Ortam: Test ve canlı
- Sayfa: /api/documents/link-despatch/

Faturayı bir irsaliyeye (ya da irsaliyeyi bir faturaya) elle bağlar.

Yeni bağda 201, daha önce kaldırılmış bağ diriltildiğinde 200 döner. İrsaliye başka bir faturaya da bağlıysa bağ yine kurulur ve yanıtta `warnings` döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `despatch_document_id` | `string` | hayır | — |
| `invoice_document_id` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kaldırılmış bağ diriltildi. |
| 201 | Bağ kuruldu. |

## Hatalar

- INVALID_DIRECTION (400) — Belgelerin yönü bağa uymuyor. Ne yapmalı: Bağlanacak belgeyi yön kuralına uyan belgelerden seçin. Bu uçta: İki belge aynı yönde olmalı.
- INVALID_TYPE (400) — Belge türü bağa uymuyor. Ne yapmalı: Bağlanacak belgeleri bu türlerden seçin. Bu uçta: Bir uç e-İrsaliye, öbürü fatura olmalı.
- SAME_DOCUMENT (400) — Belge kendisine bağlanamaz. Ne yapmalı: Gövdede bağlanacak öbür belgenin kimliğini verin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge yok, kimlik bozuk ya da anahtarın bu belge türünü görme izni yok.
- ALREADY_LINKED (409) — Bağ zaten var. Ne yapmalı: Yeni bağ kurmayın; mevcut bağı kullanın. Bu uçta: Gövdedeki `id` mevcut bağın kimliğidir.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: `:id` belgesinin ya da ikinci belgenin şubesi ya da isteğin etkin şubesi pasif.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `source` | `string ("MANUAL")` | evet | — |
| `revived` | `boolean` | evet | Daha önce kaldırılmış bağ diriltildiyse true (yanıt 200); yeni bağda false (201). |
| `warnings` | `object[]` | hayır | İrsaliye başka bir faturaya da bağlıysa uyarı; bağ yine kurulur. |
| `warnings.code` | `string ("DESPATCH_ALREADY_INVOICED")` | evet | — |
| `warnings.despatch_document_id` | `string` | evet | — |
| `warnings.despatch_number` | `string \| null` | evet | — |
| `warnings.message` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/despatch-links" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "source": "MANUAL",
  "revived": true,
  "warnings": [
    {
      "code": "DESPATCH_ALREADY_INVOICED",
      "despatch_document_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "despatch_number": "örnek",
      "message": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/link-despatch/
