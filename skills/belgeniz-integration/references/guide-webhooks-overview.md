# Webhook'lar

> Olayları anında kendi sunucunuza alın; imzayı doğrulayın, teslimleri izleyin.

Bu sayfa, belgeniz olaylarını (ör. gelen belge, teslim, yanıt) webhook ile kendi sunucunuza nasıl alacağınızı anlatır. Sorgulama yapmadan, olay olur olmaz haber alırsınız. Örneklerdeki `$BELGENIZ_API_URL` ortamın taban adresidir; değeri için bkz. [Test ve canlı ortam](guide-docs-test-and-live.md).

Durum değişikliklerini almanın ana yolu webhook'tur. Ek olarak yoklama yapacaksanız aynı belgeyi en sık 15 dakikada bir sorgulayın; liste ucuyla toplu uzlaştırmayı da 15 dakikadan sık çalıştırmayın. Belge durumları ve geçişleri [JSON ile belge gönderme](guide-docs-json-documents.md#gonderimden-sonra-belge-durumu) sayfasındadır.

## Abonelik oluşturun

```bash
curl -X POST "$BELGENIZ_API_URL/v1/webhooks" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://ornek.com/belgeniz/webhook",
    "events": ["document.received", "document.reply_changed"],
    "description": "ERP bağlantısı"
  }'
```

Yanıt `201` döner ve iki alan taşır: `subscription` (abonelik görünümü) ve `signingSecret` (`whsec_` ile başlar). İmza sırrını **yalnız bu yanıtta** görürsünüz; hemen güvenli bir yere kaydedin.

Kurallar:

- Anahtarınızda `webhook:manage` izni olmalı. Olayların teslim edilmesi için anahtar olayın konusunu da görebilmeli; aşağıdaki "Görme izni" bölümü.
- Anahtar **bütün şubelerde** geçerli olmalı; değilse `403 APIKEY_ALL_BRANCHES_REQUIRED` alırsınız.
- `/v1/webhooks` uçları yalnız API anahtarıyla çalışır. Başka kimlikle `400 APIKEY_REQUIRED` döner.
- Adres `https` olmalı, port 443 ya da 8443 olabilir. İç ağ adresine çözülen adresler `422 WEBHOOK_TARGET_BLOCKED` ile reddedilir.
- Bir abonelikte en çok 100 olay, açıklamada en çok 200 karakter olur.

Diğer uçlar:

| Uç | Ne yapar |
|---|---|
| `GET /v1/webhooks` | Abonelikleri listeler |
| `GET /v1/webhooks/events` | Abone olunabilen olayları ve `data` şemalarını verir |
| `GET /v1/webhooks/{id}` | Tek aboneliği getirir |
| `POST /v1/webhooks/{id}/enable` · `/disable` | Aboneliği açar ya da kapatır |
| `DELETE /v1/webhooks/{id}` | Aboneliği siler (`204`) |
| `POST /v1/webhooks/{id}/test` | Test olayı gönderir |
| `POST /v1/webhooks/{id}/rotate-secret` | Yeni imza sırrı üretir |
| `GET /v1/webhooks/{id}/deliveries` | Teslim günlüğünü verir (`cursor`, `limit` en çok 100) |
| `POST /v1/webhooks/{id}/deliveries/{runId}/redeliver` | Bir teslimi yeniden gönderir |

Yönetim uçlarında anahtar başına dakikada 30 yazma ve 120 okuma hakkınız var. Aşarsanız `429 RATE_LIMITED` ve `Retry-After` alırsınız.

### Görme izni

Olay, yalnız anahtarınızın görebildiği kayıtlar için teslim edilir. `webhook:manage` tek başına aboneliği yönetir; belge olaylarını almak için anahtarın o belge türünü ve yönünü görme izni de olmalıdır:

| Belge türü | Giden belge olayları | Gelen belge olayları |
|---|---|---|
| e-Fatura | `invoice:view_out` | `invoice:view_in` |
| e-Arşiv | `invoice:view_out` | `invoice:view_out` |
| e-İrsaliye | `despatch:view_out` | `despatch:view_in` |
| e-SMM | `smm:view` | `smm:view` |
| e-MM | `mm:view` | `mm:view` |

- Anahtar, abone olduğunuz bir belge olayı için bu izinlerin **hiçbirini** taşımıyorsa abonelik oluşturulmaz: `422 WEBHOOK_EVENT_NOT_VISIBLE`. Yanıtın `events` alanı her olay için `type` ve gereken izinleri (`anyOf`; biri yeter) listeler.
- İzinlerden yalnız bazılarını taşıyorsanız abonelik oluşur, ama olay yalnız görebildiğiniz tür ve yön için gelir. Örneğin yalnız `invoice:view_out` taşıyan anahtar gelen e-Fatura olaylarını almaz.
- Belge dışı olaylar (cari, taslak, paylaşım ve diğerleri) kendi okuma iznini ister; eksikse abonelik `403 PUBLISHER_LACKS` ile reddedilir.
- İzinler aboneliğin oluşturulduğu anda değerlendirilir. Anahtara sonradan izin eklerseniz mevcut abonelik bunu görmez; `enable`/`disable` da izinleri yenilemez. Aboneliği silip yeniden oluşturun.

## Olay zarfı

Abone olabileceğiniz bütün olaylar, `data` alanları ve örnek yükleriyle [Webhook olayları](events-index.md) sayfasında listelenir.

Her istek `POST`, `Content-Type: application/json` ve `User-Agent: Webhook/1.0` ile gelir. Gövde şu zarftır:

```json
{
  "id": "evt_6a1f2c3d-…",
  "type": "document.received",
  "version": 1,
  "createdAt": "2026-12-03T09:15:42.120Z",
  "data": { "documentId": "…" }
}
```

- `id`: Olayın kimliği. Yeniden denemede ve yeniden göndermede aynı kalır. Yinelenen olayları bununla ayıklayın.
- `type`: Olay türü. Örnekler: `document.received`, `document.delivered`, `document.send_failed`, `document.reply_changed`, `share.bounced`. Tam liste için `GET /v1/webhooks/events` çağırın.
- `version`: Zarf biçiminin sürümü; bugün `1`.
- `createdAt`: Olayın oluştuğu an (ISO 8601, UTC).
- `data`: Olayın yükü; şeması olay listesinde.

### Teslim sırası

Sıra garanti değildir; olaydaki zaman alanına göre değerlendirin. Olayın oluştuğu an `createdAt` alanındadır ve yeniden denemede ya da yeniden göndermede değişmez. Aynı belge için işlediğiniz son olaydan daha eski `createdAt` taşıyan bir olay gelirse onu eski sayın. `version` zarf biçiminin sürümüdür; sıralama için kullanmayın. Durum olaylarında (`document.status_changed`) `from` ve `to` alanları geçişi verir; emin olmak istediğinizde belgenin güncel durumunu API'den okuyun.

## İmzayı doğrulayın

Her istekte üç başlık gelir:

```text
x-webhook-signature: t=1764753342,v1=5f2b…
x-webhook-timestamp: 1764753342
x-webhook-id: 9c4e…
```

`v1`, imza sırrınızla `"<t>.<ham gövde>"` dizgisinin HMAC-SHA256 değeridir (onaltılık). Sırrı döndürdükten sonra 24 saat boyunca başlıkta iki `v1` gelir: önce yenisi, sonra eskisi. Biri tutarsa kabul edin.

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

const TOLERANCE_SEC = 300; // kendi seçiminiz

export function verifyWebhook(rawBody, signatureHeader, secret) {
  const parts = signatureHeader.split(',').map((p) => p.split('='));
  const t = parts.find(([k]) => k === 't')?.[1];
  const sigs = parts.filter(([k]) => k === 'v1').map(([, v]) => v);
  if (!t || sigs.length === 0) return false;
  if (Math.abs(Date.now() / 1000 - Number(t)) > TOLERANCE_SEC) return false;

  const expected = createHmac('sha256', secret).update(`${t}.${rawBody}`).digest('hex');
  const a = Buffer.from(expected, 'hex');
  return sigs.some((s) => {
    const b = Buffer.from(s, 'hex');
    return b.length === a.length && timingSafeEqual(a, b);
  });
}
```

> [!UYARI]
> İmzayı **ham gövde** üzerinde hesaplayın. JSON'u ayrıştırıp yeniden yazarsanız imza tutmaz.

### `x-webhook-id` başlığı

`x-webhook-id`, teslimin kimliğidir: 64 karakterlik onaltılık bir değer (SHA-256 özeti). İmzaya girmez.

- Aynı teslimin otomatik yeniden denemelerinde aynı kalır.
- `redeliver` ile yeniden gönderilen teslimde yenidir.
- Aynı olay iki aboneliğe teslim edilirse her abonelikte farklıdır.
- Test olayında da gelir; her test isteğinde yenidir.

Yinelenen olayları zarftaki `id` ile ayıklayın. `id`, yeniden göndermede ve aynı olayı alan her abonelikte aynı kalır; `x-webhook-id` değişir. `x-webhook-id`'yi yalnız aynı teslimin tekrarlarını tanımak için kullanın.

## Yeniden deneme

Sunucunuz 2xx dönerse teslim başarılıdır. Yanıt gövdesi okunmaz.

- 5xx, 408, 429, ağ hatası ve 10 saniyelik zaman aşımı yeniden denenir.
- Diğer 4xx ve 3xx kalıcı hatadır. Yönlendirme izlenmez.
- En çok 10 deneme yapılır. Bekleme 5 saniyeden başlar, her denemede ikiye katlanır, en çok 1 saattir.
- Firma başına dakikada en çok 60 teslim gönderilir. Fazlası sırada bekler.

## Sağlık durumu

Art arda 10 başarısız deneme aboneliği `unhealthy` (panelde "Sorunlu") yapar. Teslim **durmaz**; bu yalnız erken uyarıdır. İlk başarılı teslim durumu yeniden `active` yapar.

## Test ve yeniden gönderme

```bash
curl -X POST "$BELGENIZ_API_URL/v1/webhooks/$ABONELIK_ID/test" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Test, `webhook.test` türünde bir olay gönderir. Kimliği `evt_test_` ile başlar, `data` alanında `subscriptionId` vardır. Yanıt `{ ok, httpStatus, durationMs, errorCode }` biçimindedir. Kapalı abonelikte de çalışır.

Kaçırdığınız bir teslimi `deliveries` listesinden bulun ve `redeliver` ile yeniden gönderin. Alıcı aynı `id`, `createdAt` ve `data` alanlarını görür; yalnız imza zamanı yenidir. Yanıt `202 { runId }` döner.

Test, yeniden gönderme ve sır döndürme için firma başına dakikada 10 hak vardır.
