# Güvenlik

Bu dosyayı UYGULA adımında, anahtarı, webhook sırrını ve izinleri koda bağlarken okuyun. SKILL.md'deki güvenlik
çizgileri buradaki her kuralın üstündedir.

## Anahtar saklama

- API anahtarını ve taban adresi yalnız ortam değişkeninden okuyun: `BELGENIZ_API_KEY`, `BELGENIZ_API_URL`.
  Webhook sırrı için de ayrı bir değişken kullanın: `BELGENIZ_WEBHOOK_SECRET`.
- Canlıda değerleri bir sır yöneticisinde (gizli bilgi kasası) tutun; uygulama açılışta okusun.
- Anahtarın tam değeri yalnız oluşturulduğunda bir kez gösterilir; sunucu geri vermez.
- Anahtarı kod deposuna, örnek dosyaya, hata iletisine ya da günlüğe yazmayın.
- Her entegrasyon için ayrı anahtar açın. Bir son geçerlilik tarihi verin; tarih yaklaşınca yenisine geçin.
- Sızıntıdan şüphelenilirse anahtar portaldan hemen iptal edilir.

Günlükte `Authorization` başlığını maskeleyin. Kalıp:

```text
function maskHeaders(headers):
  copy = shallowCopy(headers)
  for name in keys(copy):
    if lower(name) == "authorization":
      copy[name] = "Bearer ***"
  return copy

log.info(method, url, maskHeaders(requestHeaders))   # gövdedeki sırları da günlüğe yazmayın
```

Kaynak: [guide-docs-authentication.md](guide-docs-authentication.md),
[guide-docs-test-and-live.md](guide-docs-test-and-live.md).

## En az izin

1. Planda kullanılacak her ucu [api-index.md](api-index.md)'de bulun; "İzin" sütununu not edin.
2. "`a` ya da `b`" gösteriminde biri yeter. Entegrasyonun belge türüne uyanı seçin.
3. Çıkan listeyi geliştiriciye verin; anahtar portalda bu izinlerle oluşturulur. Ayrıntı: [permissions.md](permissions.md).

Tipik eşleme (yalnız başlangıç; uç dosyası esastır):

| İş | İzin |
| --- | --- |
| Fatura gönderme | `invoice:send` |
| Gönderilen ve gelen faturayı okuma | `invoice:view_out`, `invoice:view_in` |
| Taslak açma ve güncelleme | `invoice:draft` |
| Gelen faturaya yanıt | `invoice:reply` (ayrıca `invoice:view_in`) |
| Seri listesi | `series:view` |
| Webhook aboneliği | `webhook:manage` (anahtar bütün şubelerde geçerli olmalı) + abone olunan belge türü ve yönü için görme izni (ör. `invoice:view_out`) |

- Eksik izinde `403 FORBIDDEN` döner; gereken izin varsa gövdedeki `permission` alanında yazar. İzni ekletin;
  tahminle izin istemeyin.
- Anahtara yalnız oluşturan kullanıcıda olan izinler verilebilir; sizde olmayan bir izin seçilirse anahtar oluşturulmaz.
  Bazı izinler yalnız otomasyon robotlarına aittir ve anahtara verilemez
  ([guide-docs-authentication.md](guide-docs-authentication.md)). Anahtar portalda oluşturulduğu için bu kurallar
  geliştiricinin portaldaki seçimini etkiler; ajan anahtar oluşturmaz.
- Test ve canlı ayrı ortamlardır (taban adresleri farklıdır). Testteki kayıt, aktivasyon ve anahtarlar canlıya
  taşınmaz ([guide-docs-onboarding.md](guide-docs-onboarding.md)): test anahtarı canlıda geçmez, canlı için ayrı
  anahtar alınır. Canlı anahtarı ajan davranışından emin olduktan sonra verin; test anahtarını canlı yapılandırmasına
  koymayın.

## Anahtarla yapılamayanlar

Şu işler yalnız portalda oturum açmış kullanıcıyla yapılır; API anahtarıyla yapılamaz
([guide-docs-authentication.md](guide-docs-authentication.md)). Entegrasyon planına bunları koymayın; geliştiriciye
portaldan yapılacak iş olarak bildirin:

- API anahtarı oluşturmak ve iptal etmek;
- kullanıcı oluşturmak, başka kullanıcının parolasını belirlemek;
- rol oluşturmak, değiştirmek, silmek; kullanıcıya rol, şube ya da varsayılan şube atamak;
- e-imza isteyen GİB akışları: GİB'deki fatura iptal talepleri, GİB hesap açılışı, e-Fatura başvurusu.

Bu işleri entegrasyona koymayın; kullanıcıyı portala yönlendirin. Bazı liste süzgeçleri de kullanıcı oturumu ister
ve anahtarla `400 VALIDATION_ERROR` döner (ör. belge listesindeki `me` ve `not_me` değerleri,
[`GET /v1/documents`](api/documents/list.md)). Kaynak: [guide-docs-authentication.md](guide-docs-authentication.md),
[errors/permission.md](errors/permission.md).

## Webhook sırrı

- Abonelik [`POST /v1/webhooks`](api/webhooks/create.md) ile açılır. `whsec_` ile başlayan imza sırrı yalnız bu
  yanıtta görünür. Hemen sır yöneticisine yazın; API anahtarı gibi gizli tutun.
- `/v1/webhooks` uçları yalnız API anahtarıyla çalışır (`400 APIKEY_REQUIRED`); anahtar bütün şubelerde geçerli
  olmalıdır (`403 APIKEY_ALL_BRANCHES_REQUIRED`).

İmza doğrulama adımları:

1. Gövdeyi ayrıştırmadan önce ham baytları alın. Çatınız gövdeyi otomatik ayrıştırıyorsa bu yol için kapatın.
2. `x-webhook-signature` başlığını virgülle bölün; `t` değerini ve bütün `v1` değerlerini alın. Biri yoksa reddedin.
3. `t` ile şimdiki zaman arasındaki fark toleranstan büyükse reddedin. Tolerans sizin seçiminizdir (belgedeki örnek
   300 saniye).
4. Beklenen imza: sırla `"<t>.<ham gövde>"` dizgisinin HMAC-SHA256 değeri, onaltılık.
5. Her `v1` ile sabit zamanlı karşılaştırın (uzunluk eşitse). Biri tutarsa kabul edin.
6. İmza tutmazsa `2xx` dışında yanıt verin ve gövdeyi işlemeyin.

```text
parts  = split(header["x-webhook-signature"], ",")
t      = value of "t" in parts
sigs   = all values of "v1" in parts
if t missing or sigs empty: reject
if abs(now_seconds - t) > TOLERANCE: reject
expected = hex(hmac_sha256(secret, t + "." + rawBody))
accept if any(constantTimeEqual(expected, s) for s in sigs)
```

**Döndürme.** [`POST /v1/webhooks/{id}/rotate-secret`](api/webhooks/rotate-secret.md) yeni sırrı yalnız yanıtta
verir. Eski sır 24 saat ikinci imza olarak geçerli kalır: başlıkta önce yenisi, sonra eskisi gelir. Yeni sırrı
yerleştirin; 24 saat dolmadan geçişi bitirin.

**Sınama vektörleri.** Paketteki [webhook-signature-vectors.json](../assets/webhook-signature-vectors.json) doğrulayıcı
kodunuzu sınamak içindir. Üst alanlar: `algorithm`, `signedPayload`, `headers` (`signature`, `timestamp`), `cases`.
Her durumda `name`, `note`, `secret`, `timestamp`, `body`, `header`, `expectValid` vardır; döndürme durumlarında ek
olarak `previousSecret`. Yedi durum:

| Durum | Beklenen |
| --- | --- |
| `ascii` | geçerli |
| `turkish-utf8` | geçerli (HMAC gövdenin UTF-8 baytlarıyla) |
| `rotation-new-secret` | geçerli (birinci `v1` tutar) |
| `rotation-old-secret` | geçerli (ikinci `v1` tutar) |
| `tampered-body` | geçersiz |
| `wrong-secret` | geçersiz |
| `reserialized-json` | geçersiz (ham gövde yerine yeniden yazılmış JSON) |

Vektörlerdeki `timestamp` sabittir. Bu testlerde tolerans denetimini kapatmayın; doğrulayıcının "şimdi" değerini
vakadaki `timestamp`'e sabitleyin.
Vektör sırları sahtedir; gerçek sır test koduna girmez.

## Tekrar ayıklama

- Birincil anahtar zarftaki `id`'dir. Yeniden denemede, `redeliver` ile yeniden göndermede ve aynı olayı alan her
  abonelikte aynı kalır. İşlediğiniz `id`'leri saklayın; tekrar geleni `2xx` dönüp atlayın.
- `x-webhook-id` teslimin kimliğidir ve imzaya girmez. Aynı teslimin otomatik yeniden denemelerinde aynı kalır;
  `redeliver` ile ve her abonelikte yenidir. Yalnız aynı teslimin tekrarlarını tanımak için kullanın.
- Yalnız 5xx, 408, 429, ağ hatası ve 10 saniyelik zaman aşımı yeniden denenir. Diğer 4xx ve 3xx kalıcı hatadır;
  teslim yeniden denenmez. Buna göre yanıt verin: imza hatasında 4xx dönmek teslimi kalıcı olarak düşürür; geçici
  bir sorunda (veritabanı kapalı, kuyruk dolu) 5xx dönün ki teslim yeniden denensin.
- Ağır işi kuyruğa alıp hızlı yanıt verin; 10 saniyeyi aşan yanıt zaman aşımı sayılır.

Kaynak: [guide-webhooks-overview.md](guide-webhooks-overview.md), [events-index.md](events-index.md).

## Kullanılmayan anahtar

90 gün boyunca hiç kullanılmayan anahtar otomatik kapatılır. Hiç kullanılmamışsa süre oluşturma anından sayılır.
Webhook aboneliği gibi otomasyon için yayında olan anahtarlar bu kuraldan muaftır. Seyrek çalışan bir entegrasyonda
kapanmış anahtar `401 UNAUTHENTICATED` alır; geliştiriciye yeni anahtar gerektiğini söyleyin.

## Ajanın kendi davranışı

- Anahtarı ya da `whsec_` sırrını sohbete yazdırmayın, ekrana basmayın, komut satırı argümanına koymayın.
  Değeri geliştiriciden istemeyin; ortam değişkenine kendisinin koymasını isteyin.
- `.env` dosyasını commit'lemeyin; `.gitignore`'a ekleyin. Depoya yalnız değersiz bir örnek dosya koyun.
- Örneklerde açıkça sahte değer kullanın: `bz_test_…`, `whsec_…`.
- Canlı adrese ilk istekten ve geri alınamaz işlerden (canlıda gönderim, gelen belgeye yanıt, iptal, e-posta) önce
  geliştiriciden açık onay alın.
