# Paylaşımları yeniden gönder

`POST /v1/shares/resend`

- İşlem kimliği: `postSharesResend`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: `share:send_email` ya da `share:send_in_app`
- Ortam: Test ve canlı
- Sayfa: /api/shares/resend/

Geri dönen, belirsiz ya da başarısız e-posta ve uygulama içi paylaşımları yeniden gönderir.

Her asıl paylaşım için aynı alıcı ve eklerle yeni bir kayıt açılır (`resendOf`) ve yanıt 202 ile döner; e-posta arka planda gönderilir. Kimliklerden biri reddedilirse hiçbiri gönderilmez. Aynı asıl paylaşım yalnız bir kez yeniden gönderilir; tekrar istek yeni kayıt açmaz, önceki kayıtla `duplicate: true` döner — yeniden göndermek için yeni kaydı gönderin.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Yeniden gönderim kayıtları açıldı. |

## Hatalar

- INVALID_RECIPIENT (400) — Alıcı geçersiz. Ne yapmalı: Kanala uygun alıcıyı verin; uygulama içi alıcıları `GET /v1/shares/channels` yanıtından seçin. Bu uçta: Uygulama içi alıcı bulunamadı ya da konuyu artık göremiyor; gövdedeki `ids` paylaşımı verir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Paylaşımın kanalı için gönderim izni (`share:send_email` ya da `share:send_in_app`) yok; gövdedeki `permission` eksik izni verir.
- SHARE_NOT_FOUND (404) — Paylaşım bulunamadı. Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin. Bu uçta: Gövdedeki `ids` bulunamayan ya da görülemeyen paylaşımları listeler.
- SUBJECT_NOT_FOUND (404) — Paylaşım konusu bulunamadı. Ne yapmalı: Konu kimliklerini denetleyip isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (X-Branch ya da anahtarın varsayılan şubesi) pasif; hiçbir değişiklik yapılmadı.
- NOT_RESENDABLE (409) — Yeniden gönderilemez. Ne yapmalı: Belgenin durumunu denetleyin; yanıtta yeni bir yanıt oluşturun. Bu uçta: Yalnız `bounced`, `uncertain` ya da `failed` durumundaki e-posta ve uygulama içi paylaşımlar; gövdedeki `ids` uymayanları listeler.
- RECIPIENT_UNAVAILABLE (409) — Alıcı adresi yeniden gönderime uygun değil. Ne yapmalı: Alıcıya yeni bir paylaşım oluşturarak gönderin; gövdedeki `ids` etkilenen paylaşımları listeler.
- SHARE_NOT_ALLOWED (409) — Konu paylaşılamaz. Ne yapmalı: Konunun durumunu denetleyin; paylaşılabilir bir konuyla isteği yineleyin. Bu uçta: Paylaşımın konusu artık paylaşılamaz (ör. iptal edilmiş belge).
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Elle paylaşım ve yeniden gönderim firma başına dakikada 30 isteklik ortak kovayı paylaşır; `Retry-After` beklenecek saniyeyi verir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.
- SHARE_KEYS_UNAVAILABLE (503) — Paylaşım bu ortamda kullanılamıyor. Ne yapmalı: Destek ekibiyle iletişime geçin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shares` | `object[]` | evet | Asıl paylaşım başına bir yeni kayıt. |
| `shares.id` | `string` | evet | Yeni paylaşım kaydının kimliği. |
| `shares.status` | `string` | evet | — |
| `shares.recipientMasked` | `string` | evet | — |
| `shares.resendOf` | `string` | evet | Yeniden gönderilen asıl paylaşımın kimliği. |
| `duplicate` | `boolean (true)` | hayır | Asıl paylaşım daha önce yeniden gönderilmişse `true`; önceki kayıt döner. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/shares/resend" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ]
  }'
```

## Örnek yanıt

`HTTP 202`

```json
{
  "shares": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "status": "örnek",
      "recipientMasked": "örnek",
      "resendOf": "örnek"
    }
  ],
  "duplicate": true
}
```

Sayfa: https://docs.belgeniz.com/api/shares/resend/
