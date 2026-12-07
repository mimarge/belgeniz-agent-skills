# İrsaliye–fatura bağını kaldır

`DELETE /v1/documents/{id}/despatch-links/{otherId}`

- İşlem kimliği: `deleteDocumentsByIdDespatchLinksByOtherId`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `document:link`
- Ortam: Test ve canlı
- Sayfa: /api/documents/unlink-despatch/

İki belge arasındaki irsaliye–fatura bağını kaldırır.

Elle kurulan bağ silinir (`removed: "deleted"`). Otomatik eşleşen bağ silinmez, işaretlenir (`removed: "rejected"`) ve aynı bağ yeniden otomatik kurulmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `otherId` | path | `string` | evet | Bağın öbür ucundaki belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağ kaldırıldı. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bağ bulunamadı: belgelerden biri yok, kimlik bozuk, görünmüyor ya da aralarında bağ yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: `:id` belgesinin ya da ikinci belgenin şubesi ya da isteğin etkin şubesi pasif.
- OUTBOUND_LINK_IMMUTABLE (409) — Giden faturanın irsaliye bağı kaldırılamaz. Ne yapmalı: Bağı kaldırmayın. Fatura iptal olur ya da gönderilemezse bağ kendiliğinden düşer ve irsaliye yeniden faturalanabilir. Bu uçta: Giden faturada seçilerek kurulmuş (`SELECTED`) bağ kaldırılamaz.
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
| `removed` | `string` | evet | Otomatik eşleşen bağ silinmez, `rejected` olarak işaretlenir. Değerler: `deleted`, `rejected` |
| `auto_match_blocked` | `boolean` | evet | — |

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/despatch-links/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "removed": "deleted",
  "auto_match_blocked": true
}
```

Sayfa: https://docs.belgeniz.com/api/documents/unlink-despatch/
