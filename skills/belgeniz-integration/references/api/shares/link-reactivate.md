# Bağlantıyı yeniden aktifleştir

`POST /v1/share-links/{id}/reactivate`

- İşlem kimliği: `postShareLinksByIdReactivate`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/shares/link-reactivate/

İptal edilmiş ya da süresi dolmuş bir paylaşım bağlantısını yeniden açar.

Süre (`duration`) verilmezse eski bitiş korunur. Zaten etkin bağlantıda değişiklik yapılmaz ve güncel durum 200 ile döner. Kimlik ve gövde ayrı denetlenir: var olmayan bağlantıda gövde hatalı olsa da 404 döner. Erişimi yeniden açmak için ayrıca `share:send_link` izni ve bağlantıdaki her belgeyi görme yetkisi gerekir (ör. tek şubeye bağlı anahtar çok şubeli bağlantıyı yeniden açamaz) ve bağlantılı paylaşım firma ayarlarında açık olmalıdır. Anahtarda `share:manage` izni varsa anahtar, görebildiği bütün bağlantıları (kullanıcıların açtıkları dahil) yönetir; anahtarın açtığı bağlantıda `requestedBy` null döner. Anahtarın göremediği bağlantı 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Paylaşımın kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `duration` | `object` | hayır | — |
| `duration.days` | `integer` | hayır | — |
| `duration.minutes` | `integer` | hayır | — |
| `duration.none` | `boolean (true)` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlantının güncel durumu. |

## Hatalar

- INVALID_DURATION (400) — Bağlantı süresi geçersiz. Ne yapmalı: Süreyi firmanın bağlantı süre sınırları içinde verin (`GET /v1/shares/channels` yanıtındaki `linkLimits`).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- SHARE_LINK_MANAGE_DENIED (403) — Bağlantıyı yönetme izni yok. Ne yapmalı: Portalda anahtara `share:manage` iznini verin ve isteği yineleyin.
- SHARE_LINK_REVEAL_DENIED (403) — Bağlantı adresini görme izni yok. Ne yapmalı: Portalda anahtara `share:send_link` iznini verin ve isteği yineleyin.
- SHARE_LINKS_DISABLED (403) — Bağlantılı paylaşım firmada kapalı. Ne yapmalı: Portalda paylaşım ayarlarından bağlantılı paylaşımı açın ve isteği yineleyin.
- SHARE_NOT_FOUND (404) — Paylaşım bulunamadı. Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (X-Branch ya da anahtarın varsayılan şubesi) pasif; hiçbir değişiklik yapılmadı.
- LINK_EXPIRED_NEEDS_DURATION (409) — Bağlantı yeni bir süreyle açılmalı. Ne yapmalı: İsteği gövdede `duration` (gün, dakika ya da süresiz) vererek yineleyin. Bu uçta: Süresi dolmuş bağlantıda ya da eski bitiş firmanın güncel süre kuralına uymuyorsa `duration` zorunludur.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Bağlantılı paylaşımın kimliği. |
| `state` | `string` | evet | Bağlantının güncel durumu. Değerler: `active`, `expired`, `revoked` |
| `expiresAt` | `string \| null` | evet | Süre sonu (ISO 8601); süresiz bağlantıda null. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/share-links/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/reactivate" \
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
  "state": "active",
  "expiresAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/shares/link-reactivate/
