# Bağlantı adresini getir

`GET /v1/share-links/{id}/url`

- İşlem kimliği: `getShareLinksByIdUrl`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/link-url/

Bir paylaşım bağlantısının adresini ve durumunu yeniden döner.

Adresi görmek için ayrıca `share:send_link` izni gerekir. API anahtarıyla oluşturulan bağlantı bir kullanıcıya ait değildir: adresini yeniden almak ya da iptal etmek için anahtarda `share:manage` izni gerekir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Paylaşımın kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Adres ve durum. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- SHARE_LINK_MANAGE_DENIED (403) — Bağlantıyı yönetme izni yok. Ne yapmalı: Portalda anahtara `share:manage` iznini verin ve isteği yineleyin. Bu uçta: API anahtarıyla oluşturulan bağlantılar da bu kapsamdadır.
- SHARE_LINK_REVEAL_DENIED (403) — Bağlantı adresini görme izni yok. Ne yapmalı: Portalda anahtara `share:send_link` iznini verin ve isteği yineleyin.
- SHARE_NOT_FOUND (404) — Paylaşım bulunamadı. Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.
- SHARE_LINK_NOT_CONFIGURED (503) — Bağlantılı paylaşım yapılandırılmamış. Ne yapmalı: Destek ekibiyle iletişime geçin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `url` | `string` | evet | Bağlantı adresi. |
| `state` | `string` | evet | Bağlantının durumu. Değerler: `active`, `expired`, `revoked` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/share-links/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/url" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "url": "örnek",
  "state": "active"
}
```

Sayfa: https://docs.belgeniz.com/api/shares/link-url/
