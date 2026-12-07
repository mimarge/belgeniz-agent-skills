# Test ortamında doğrulama

Entegrasyon kodu yazıldıktan sonra, canlıya hazırlıktan önce bu dosyayı oku. Burada test ortamında basamak basamak
koşulacak doğrulama merdiveni var. Merdiven bitmeden [go-live-checklist.md](go-live-checklist.md)'ye geçme.

## Ajan kuralları

- Her basamağın sonucunu geliştiriciye kısa bir tabloyla raporla (aşağıdaki "Rapor tablosu").
- Bir basamak başarısızsa dur. Sonraki basamağa geçme; hata kodunu ve önerilen düzeltmeyi geliştiriciye göster.
- Her isteği göndermeden önce geliştiriciye göster: yöntem, yol, gövde. Testte de bu kural geçerli.
- Anahtarı sohbete, koda ve günlüğe yazma. `Authorization` başlığını günlükte maskele.
- Uç ayrıntısını (alan, gövde, yanıt) bu dosyadan değil, bağ verilen `api/...` dosyasından al.

## Ön koşullar

Bunlar hazır değilse merdivene başlama; eksik olanı geliştiriciye sor.

| Gereken | Nereden | Kaynak |
| --- | --- | --- |
| Test ortamında kayıtlı firma, aktif e-belge türü, seri, kontör | Portal (geliştirici yapar) | [Test ortamına başlangıç](guide-docs-onboarding.md) |
| Test ortamı API anahtarı | Portal, Ayarlar > Entegrasyonlar > API anahtarları | [Hızlı başlangıç](guide-docs-quickstart.md) |
| Taban adres | Test: `https://api-sandbox.belgeniz.com` | [Test ve canlı ortam](guide-docs-test-and-live.md) |

- Anahtarı `BELGENIZ_API_KEY`, taban adresi `BELGENIZ_API_URL` ortam değişkeninden oku. Adresi koda gömme.
- Anahtarın izinlerini planla karşılaştır: [permissions.md](permissions.md). Uçların istediği izin
  [api-index.md](api-index.md)'nin "İzin" sütunundadır.
- Webhook basamakları için anahtar "Bütün şubeler" kapsamlı olmalı ve `webhook:manage` iznini taşımalı. Gerçek belge
  olaylarını almak için abone olunan belge türünü ve yönünü görme izni de gerekir (ör. `invoice:view_out`); test olayı
  (7. basamak) yalnız `webhook:manage` ile çalışır.
- Test ortamındaki belgelerin resmî değeri yoktur; belgeler GİB'in test sistemine gider.

## Doğrulama merdiveni

### 1. Kimlik

- **Amaç:** Anahtar geçerli mi, hangi izinler ve şubelerle çalışıyor, istek doğru ortama mı gidiyor.
- **Uç:** [GET /v1/auth/whoami](api/identity/whoami.md). İzin gerekmez.
- **Beklenen:** `200`. Yanıttaki `permissions` plandaki izinleri kapsar. `allowedBranches` ya da `allBranches` beklenen
  şube kapsamını gösterir. İstek `BELGENIZ_API_URL` üzerinden test adresine gitmiştir.
- **Başarısızlıkta:** `UNAUTHENTICATED` (401): anahtar yanlış kopyalanmış, iptal edilmiş ya da süresi dolmuş. Şube
  hataları ve sırası: [errors-index.md](errors-index.md) "Ortak hatalar".

### 2. Seri ve şablon

- **Amaç:** Belgenin numara alacağı seri ve görünüm şablonu tanımlı mı.
- **Uçlar:** [GET /v1/series](api/series/list.md) ve [GET /v1/view-templates/choices](api/templates/choices.md).
- **Beklenen:** `200`. Gönderilecek belge türü için kullanımda bir seri ve şablon var.
- **Başarısızlıkta:** `BRANCH_REQUIRED`, `CONTEXT_NOT_FOUND` (şube çözümü), `FORBIDDEN` (izin). Seri yoksa geliştiriciye
  portalda seri tanımlamasını söyle; seçim kuralları [Seri ve şablon](guide-docs-series-and-templates.md).

### 3. Sicil sorgusu ve kanal

- **Amaç:** Test alıcısının e-Fatura mükellefi mi olduğunu, yani belgenin e-Fatura mı e-Arşiv mi olacağını görmek.
- **Uç:** [GET /v1/gib/registry/{identifier}](api/registry/lookup.md).
- **Beklenen:** `200`. `suggestedInvoiceChannel` değeri EFATURA ya da EARSIV. Planlanan profil bu kanalla uyumlu.
  Kanal gönderimde de sicilden çözülür; yanıttaki `resolved` alanı bunu gösterir
  ([JSON ile belge gönderme](guide-docs-json-documents.md)).
- **Başarısızlıkta:** `INVALID_VKN` (kimlik biçimi), `GIB_USERLIST_UNAVAILABLE` (503, `Retry-After` kadar bekle).
- e-Fatura denemelerinde alıcı olarak test ortamında tanımlı test alıcısını kullan: `customer.taxNumber` 1234567803,
  `customer.name` TEST KURUM - 03, `receiverAlias` urn:mail:defaultpk_kurum3@mimsoft.com.tr. Kaynak:
  [Test ortamına başlangıç](guide-docs-onboarding.md) "Test alıcısı".
- Bu alıcı **yalnız test ortamına özeldir.** Canlıda kullanma; canlıda gerçek alıcının VKN'sini ve posta kutusu
  etiketini yaz. Gerçek kişi ya da firma verisini sohbete yazma.

### 4. İlk belge

- **Amaç:** En küçük geçerli belgenin kabul edilmesi.
- **Uç:** [POST /v1/documents](api/documents/send.md). Gövdenin alanları o dosyada ve şemada:
  [efatura](../assets/schemas/efatura.schema.json), [eirsaliye](../assets/schemas/eirsaliye.schema.json),
  [esmm](../assets/schemas/esmm.schema.json), [emm](../assets/schemas/emm.schema.json). Gövdeyi buraya kopyalama.
- **Sıra:**
  1. ETTN'i (`uuid`) istemcide üret ve göndermeden ÖNCE kalıcı olarak kaydet.
  2. İstersen önce [POST /v1/document-tools/json/validate](api/tools/json-validate.md) ile doğrula (`document:tools`
     izni gerekir).
  3. Gövdeyi geliştiriciye göster, sonra gönder.
- **Beklenen:** `202` ve `ettn`. `202` belgenin alındığını söyler; numaralandırma ve GİB'e iletim arka planda sürer.
- **Başarısızlıkta:** `DOCUMENT_INVALID` (400, `issues[]` alanları gösterir), `NO_DEFAULT_SERIES` (409), `FORBIDDEN`
  (403; bu uçta gövdede `permission` yok: gövdedeki `branchId` ya da `alias` ile çözülen şube anahtarın şubesi değil).
  Tam liste send.md "Hatalar" bölümünde.

### 5. Durum

- **Amaç:** Belgenin arka plandaki ilerleyişini izlemek.
- **Uç:** [GET /v1/documents/{ettn}](api/documents/get.md). Yanıttaki `status` alanına bak.
- **Beklenen:** `200`; `status` değeri zamanla değişir ve bir son duruma ulaşır. Durumlar ve geçişler:
  [JSON ile belge gönderme](guide-docs-json-documents.md#gonderimden-sonra-belge-durumu).
- **Başarısızlıkta:** `NOT_FOUND` (404): belge çözülen şubede değil ya da anahtarın o türü görme izni yok.
- Son durumlar REPORTED, FAILED ve CANCELLED'dır; DELIVERED pratikte sondur. Tanımadığın değeri son durum sayma.
- Durumu almanın ana yolu webhook'tur (7. basamak). Ek yoklamada aynı belgeyi en sık 15 dakikada bir sorgula; liste
  ucuyla toplu uzlaştırmayı da 15 dakikadan sık çalıştırma.

### 6. Bilerek tetiklenen hata yolları

Her denemeyi geliştiriciye göster. Beklenen kod gelmezse dur ve raporla.

| Deneme | Nasıl | Beklenen | Kaynak |
| --- | --- | --- | --- |
| Geçersiz gövde | Zorunlu bir alanı çıkar | 400 `DOCUMENT_INVALID`, `issues[]` | [send.md](api/documents/send.md) |
| Yetkisiz anahtar | Bozuk anahtarla whoami | 401 `UNAUTHENTICATED` | [errors/auth.md](errors/auth.md) |
| Eksik izin | İzni olmayan bir uca istek | 403 `FORBIDDEN`; gövdede `permission` alanı varsa eksik izni adlandırır | [errors/permission.md](errors/permission.md) |
| Aynı ETTN, aynı gövde | 4. basamaktaki isteği aynen yinele | 202, `replayed: true` | [send.md](api/documents/send.md) |
| Aynı ETTN, farklı gövde | ETTN'i koru, bir alanı değiştir | 409 `DUPLICATE_UUID` | [errors/duplicate.md](errors/duplicate.md) |

- Eksik izin denemesi için ayrı bir anahtar gerekir. Anahtarı yalnız geliştirici portalda oluşturabilir.
- İstemcinin bu kodları doğru sınıflandırdığını da doğrula (yeniden dene / düzelt / vazgeç):
  [errors-index.md](errors-index.md) "Yeniden deneme sınıfları".

### 7. Webhook test olayı

- **Amaç:** Alıcı uç olayı alıyor ve imzayı doğru doğruluyor mu.
- **Uçlar:**
  1. Abonelik: [POST /v1/webhooks](api/webhooks/create.md). Yanıttaki `signingSecret` (`whsec_` ile başlar) yalnız bir
     kez gelir. Sırrı `BELGENIZ_WEBHOOK_SECRET` olarak gizli değer gibi sakla; sohbete yazma.
  2. Test olayı: [POST /v1/webhooks/{id}/test](api/webhooks/test.md). Tür webhook.test, kimlik `evt_test_` ile başlar.
- **İmza doğrulama:** ham gövde, zaman toleransı, sabit zamanlı karşılaştırma, başlıktaki iki `v1` desteği. Kural ve
  örnek: [Webhook'lar](guide-webhooks-overview.md) "İmzayı doğrulayın".
- **Vektörler:** [../assets/webhook-signature-vectors.json](../assets/webhook-signature-vectors.json). Doğrulayıcıyı her
  vakayla birim testinde koş; sonuç `expectValid` ile aynı olmalı. Vektör zamanları sabittir; testte "şimdi" değerini
  vakadaki `timestamp` yap.
- **Beklenen:** Test ucu `ok: true` ve alıcının 2xx `httpStatus` değerini döner. Alıcı imzayı kabul eder.
- **Başarısızlıkta:** `APIKEY_ALL_BRANCHES_REQUIRED` (403), `APIKEY_REQUIRED` (400), `WEBHOOK_TARGET_BLOCKED` (422,
  iç ağ adresi), `WEBHOOK_SUBSCRIPTION_NOT_FOUND` (404), `RATE_LIMITED` (429). `ok: false` ise yanıttaki `errorCode`
  ve `httpStatus` alanlarına bak. Tüm kodlar: [errors/webhook.md](errors/webhook.md).
- Hedef adres `https` olmalı ve iç ağa çözülmemeli. Geliştiricinin yerel makinesine nasıl ulaşılacağı belgede yok;
  geliştiriciye herkese açık bir test adresi olup olmadığını sor.

### 8. Yeniden gönderme ve tekrar ayıklama

- **Amaç:** Kaçırılan teslim yeniden alınabiliyor ve aynı olay iki kez işlenmiyor.
- **Uçlar:** [GET /v1/webhooks/{id}/deliveries](api/webhooks/deliveries.md) ile teslimi bul,
  [POST /v1/webhooks/{id}/deliveries/{runId}/redeliver](api/webhooks/redeliver.md) ile yeniden gönder.
- **Beklenen:** `202` ve `runId`. Alıcı aynı zarf `id` değerini ikinci kez görür ve işi yinelemez. `x-webhook-id`
  yeniden göndermede yenidir; ayıklamayı ona değil zarftaki `id`'ye dayandır.
- **Başarısızlıkta:** `WEBHOOK_DELIVERY_NOT_FOUND` (404), `WEBHOOK_DELIVERY_IN_PROGRESS` (409),
  `WEBHOOK_DELIVERY_NOT_REDELIVERABLE` (409, yalnız tamamlanmış olay teslimleri), `WEBHOOK_SUBSCRIPTION_DISABLED` (409).
- Test olayı teslim günlüğüne yazılmaz; yeniden göndermeyi bir olay teslimiyle dene (ör. 4. basamaktaki belgenin
  `document.status_changed` teslimi, abonelik o olayı kapsıyorsa).

## Test ortamına özgü davranış

Kaynak: [Test ve canlı ortam](guide-docs-test-and-live.md), [Test ortamına başlangıç](guide-docs-onboarding.md).

- Uçlar, parametreler, yanıt şemaları ve hata kodları iki ortamda aynıdır. Yalnız sunucu adresi ve ortam durumu
  (`x-environment-status`) farklıdır.
- Test ortamındaki belgeler GİB'in test sistemine gider; resmî değeri yoktur, gerçek alıcıya ulaşmaz.
- Test ortamında size fatura gönderen hazır bir tedarikçi yoktur. Gelen fatura akışını (liste, kabul, ret,
  `document.received`) denemek için aynı test ortamında kayıtlı ikinci bir test firmasından kendi firmanıza e-Fatura
  gönderin. İkinci firma da kendi mali mührüyle kaydolur ve e-belge aktivasyonunu yapar. Bu bir geliştirici işidir;
  ajan ikinci firmayı kurmaz.
- Testteki kayıt, aktivasyon ve anahtarlar canlıya taşınmaz. Canlıda kayıt ve aktivasyon yeniden yapılır.
- Testte kontör iyzico'nun deneme ortamından yüklenir; bu iş portalda geliştiricinindir, ajan yapmaz.

## Rapor tablosu

Her basamaktan sonra geliştiriciye şu tabloyu güncelleyerek göster:

| Basamak | Uç | Sonuç | Not |
| --- | --- | --- | --- |
| 1. Kimlik | `GET /v1/auth/whoami` | geçti / kaldı | izinler, şube kapsamı |
| 2. Seri ve şablon | `GET /v1/series` | … | … |
| … | … | … | … |

"Kaldı" satırında hata kodunu, HTTP durumunu ve önerilen düzeltmeyi yaz. Anahtar ve sır değerlerini tabloya koyma.
