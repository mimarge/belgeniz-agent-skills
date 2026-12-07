# Paylaşım oluştur

`POST /v1/shares`

- İşlem kimliği: `postShares`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: `share:send_email`, `share:send_in_app` ya da `share:record`
- Ortam: Test ve canlı
- Sayfa: /api/shares/create/

Belgeleri ya da diğer konuları e-postayla, uygulama içinde ya da kayıt olarak paylaşır.

Alıcı başına bir paylaşım kaydı açılır ve yanıt 202 ile döner; e-posta arka planda gönderilir, durumu paylaşım ayrıntısından izleyin. e-Arşiv belgesinin e-postasına imzalı XML eki kendiliğinden eklenir. Bağlantılı paylaşım bu uçtan değil, bağlantı oluşturma ucundan yapılır. Aynı `idempotencyKey` ile yinelenen istek yeni kayıt açmaz (`duplicate: true`).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `channel` | `string` | evet | Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `connectionId` | `string` | hayır | — |
| `recipients` | `object[]` | evet | — |
| `recipients.address` | `string` | hayır | — |
| `recipients.userId` | `string` | hayır | — |
| `template` | `object` | hayır | — |
| `template.key` | `string` | evet | — |
| `template.overrides` | `object` | hayır | — |
| `template.overrides.subject` | `string` | hayır | — |
| `template.overrides.html` | `string` | hayır | — |
| `attachments` | `object[]` | hayır | — |
| `attachments.kind` | `string ("report")` | hayır | — |
| `attachments.subjectId` | `string` | hayır | — |
| `attachments.from` | `string` | hayır | — |
| `attachments.to` | `string` | hayır | — |
| `attachments.format` | `string` | hayır | Değerler: `xlsx`, `pdf` |
| `subjects` | `object[]` | evet | — |
| `subjects.type` | `string` | evet | Değerler: `document`, `party`, `item`, `draft`, `report_run` |
| `subjects.id` | `string` | evet | — |
| `idempotencyKey` | `string` | hayır | — |
| `note` | `string` | hayır | — |
| `status` | `string ("sent")` | hayır | — |
| `variables` | `object` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Paylaşım kayıtları açıldı. |

## Hatalar

- INVALID_EMAIL (400) — E-posta adresi geçersiz. Ne yapmalı: Alıcının e-posta adresini düzeltip isteği yineleyin. Bu uçta: Gövdedeki `index` hatalı alıcının sırasını verir.
- INVALID_RECIPIENT (400) — Alıcı geçersiz. Ne yapmalı: Kanala uygun alıcıyı verin; uygulama içi alıcıları `GET /v1/shares/channels` yanıtından seçin. Bu uçta: Gövdedeki `index` hatalı alıcının sırasını verir.
- LINK_CHANNEL_ROUTE (400) — Bağlantı bu uçtan oluşturulmaz. Ne yapmalı: Bağlantıyı `POST /v1/share-links` ile oluşturun.
- TOO_MANY_RECIPIENTS (400) — Alıcı sayısı sınırı aşıldı. Ne yapmalı: Alıcıları en çok 10 kişilik isteklere bölün. Bu uçta: E-posta kanalında tek istekte en çok 10 alıcı.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Konunun şubesinde kanalın izni (`share:send_email`, `share:send_in_app` ya da `share:record`) yok ya da cari ekstresi eki için `party:view_financials` izni yok; gövdedeki `permission` eksik izni verir.
- SUBJECT_NOT_FOUND (404) — Paylaşım konusu bulunamadı. Ne yapmalı: Konu kimliklerini denetleyip isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (X-Branch ya da anahtarın varsayılan şubesi) pasif; hiçbir değişiklik yapılmadı.
- DOCUMENT_NOT_SIGNED (409) — Belgenin imzalı XML'i yok. Ne yapmalı: Belgenin durumunu portalda denetleyin; imzalı XML şartı olmadan indirmek için bu şartı kaldırın. Bu uçta: e-Arşiv belgesinin imzası tamamlanmadan XML eki e-postaya eklenmez.
- NO_SOURCE (409) — Belgenin saklı XML'i yok. Ne yapmalı: Belgenin durumunu denetleyin; gönderimi tamamlanmamış belgenin XML'i henüz saklanmamış olabilir. Bu uçta: Belge eki (PDF ya da XML) istendi, belgenin saklı kaynağı yok.
- SHARE_NOT_ALLOWED (409) — Konu paylaşılamaz. Ne yapmalı: Konunun durumunu denetleyin; paylaşılabilir bir konuyla isteği yineleyin. Bu uçta: İptal edilmiş belge ya da başarıyla bitmemiş rapor kaydı paylaşılamaz.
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
| `shares` | `object[]` | evet | Alıcı başına bir paylaşım kaydı. |
| `shares.id` | `string` | evet | — |
| `shares.status` | `string` | evet | Paylaşımın durumu (e-postada ilk durum `queued`). |
| `shares.recipientMasked` | `string` | evet | — |
| `duplicate` | `boolean (true)` | hayır | Aynı tekrar anahtarıyla önceki kayıtlar döndüyse `true`. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/shares" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "email",
    "recipients": [
      {}
    ],
    "subjects": [
      {
        "type": "document",
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
      }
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
      "recipientMasked": "örnek"
    }
  ],
  "duplicate": true
}
```

Sayfa: https://docs.belgeniz.com/api/shares/create/
