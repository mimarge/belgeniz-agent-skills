# Paylaşım bağlantısı oluştur

`POST /v1/share-links`

- İşlem kimliği: `postShareLinks`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: `share:send_link`
- Ortam: Test ve canlı
- Sayfa: /api/shares/link-create/

Bir ya da daha çok belge için alıcıya iletilecek paylaşım bağlantısı oluşturur.

Süre verilmezse firmanın varsayılan süresi uygulanır. Aynı `idempotencyKey` ile aynı istek yinelendiğinde yeni bağlantı açılmaz; önceki bağlantı 200 ve `duplicate: true` ile döner. API anahtarıyla oluşturulan bağlantı bir kullanıcıya ait değildir: adresini yeniden almak ya da iptal etmek için anahtarda `share:manage` izni gerekir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentIds` | `string[]` | evet | — |
| `duration` | `object` | hayır | — |
| `duration.days` | `integer` | hayır | — |
| `duration.minutes` | `integer` | hayır | — |
| `duration.none` | `boolean (true)` | hayır | — |
| `mode` | `string` | hayır | Değerler: `page`, `direct` |
| `format` | `string` | hayır | Değerler: `pdf`, `xml`, `html`, `pdf-zip`, `xml-zip` |
| `paymentView` | `string` | hayır | Değerler: `none`, `summary` |
| `idempotencyKey` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Aynı tekrar anahtarıyla önceki bağlantı (`duplicate: true`). |
| 201 | Bağlantı oluşturuldu. |

## Hatalar

- INVALID_DURATION (400) — Bağlantı süresi geçersiz. Ne yapmalı: Süreyi firmanın bağlantı süre sınırları içinde verin (`GET /v1/shares/channels` yanıtındaki `linkLimits`). Bu uçta: Süre `days`, `minutes` ya da `none` ile verilir; API anahtarı dakika cinsinden süre veremez.
- INVALID_FORMAT (400) — Bağlantı kipi ya da biçimi kullanılamaz. Ne yapmalı: Kipi ve biçimi vermeden isteği yineleyin; bağlantı alıcıya belge sayfasını açar. Bu uçta: API anahtarı doğrudan indirme kipini ve dosya biçimini seçemez.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Belgenin şubesinde `share:send_link` izni yok.
- SHARE_LINKS_DISABLED (403) — Bağlantılı paylaşım firmada kapalı. Ne yapmalı: Portalda paylaşım ayarlarından bağlantılı paylaşımı açın ve isteği yineleyin.
- SUBJECT_NOT_FOUND (404) — Paylaşım konusu bulunamadı. Ne yapmalı: Konu kimliklerini denetleyip isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (X-Branch ya da anahtarın varsayılan şubesi) pasif; hiçbir değişiklik yapılmadı.
- IDEMPOTENCY_KEY_REUSED (409) — Tekrar anahtarı başka bir istekle kullanılmış. Ne yapmalı: Yeni bir istek için yeni bir tekrar anahtarı üretin; aynı isteği yinelemek için gövdeyi ilk istekle aynı gönderin.
- LINK_DOCUMENTS_BLOCKED (409) — Belgeler bağlantıyla paylaşılamaz. Ne yapmalı: Gövdedeki `documents` listesindeki belgeleri çıkarıp isteği yineleyin. Bu uçta: Gövdedeki `blocked` dizisi engelli belgeleri ve nedenlerini listeler.
- LINK_EXPIRED (409) — Tekrar anahtarının bağlantısının süresi dolmuş. Ne yapmalı: Yeni bir bağlantı için yeni bir tekrar anahtarı kullanın.
- LINK_REVOKED (409) — Tekrar anahtarının bağlantısı iptal edilmiş. Ne yapmalı: Yeni bir bağlantı için yeni bir tekrar anahtarı kullanın.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Firma başına dakikada 30 bağlantı isteği; `Retry-After` beklenecek saniyeyi verir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.
- SHARE_LINK_NOT_CONFIGURED (503) — Bağlantılı paylaşım yapılandırılmamış. Ne yapmalı: Destek ekibiyle iletişime geçin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Bağlantılı paylaşımın kimliği. |
| `url` | `string` | evet | Alıcıya iletilecek bağlantı adresi (gizli tutun; yanıt önbelleğe alınmaz). |
| `expiresAt` | `string \| null` | evet | Bağlantının süre sonu (ISO 8601); süresiz bağlantıda null. |
| `mode` | `string` | evet | `page`: alıcıya belge sayfası; `direct`: dosyayı doğrudan indirir. Değerler: `page`, `direct` |
| `format` | `string \| null` | evet | Doğrudan kipte dosya biçimi; sayfa kipinde null. |
| `documentCount` | `integer` | evet | Bağlantıdaki belge sayısı. |
| `paymentView` | `string` | evet | Belge sayfasındaki ödeme görünümü. |
| `duplicate` | `boolean (true)` | hayır | Aynı tekrar anahtarıyla önceki bağlantı döndüyse `true` (yanıt 200). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/share-links" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "documentIds": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "url": "örnek",
  "expiresAt": "2026-12-01T09:00:00Z",
  "mode": "page",
  "format": "örnek",
  "documentCount": 1,
  "paymentView": "örnek",
  "duplicate": true
}
```

Sayfa: https://docs.belgeniz.com/api/shares/link-create/
