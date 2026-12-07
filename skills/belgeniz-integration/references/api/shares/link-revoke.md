# Bağlantıyı iptal et

`POST /v1/share-links/{id}/revoke`

- İşlem kimliği: `postShareLinksByIdRevoke`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/link-revoke/

Bir paylaşım bağlantısını iptal eder; alıcı bağlantıyı artık açamaz.

Zaten iptal edilmiş bağlantıda da 200 döner. API anahtarıyla oluşturulan bağlantı bir kullanıcıya ait değildir: adresini yeniden almak ya da iptal etmek için anahtarda `share:manage` izni gerekir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Paylaşımın kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlantı iptal edildi. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- SHARE_LINK_MANAGE_DENIED (403) — Bağlantıyı yönetme izni yok. Ne yapmalı: Portalda anahtara `share:manage` iznini verin ve isteği yineleyin.
- SHARE_NOT_FOUND (404) — Paylaşım bulunamadı. Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `state` | `string ("revoked")` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/share-links/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/revoke" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "state": "revoked"
}
```

Sayfa: https://docs.belgeniz.com/api/shares/link-revoke/
