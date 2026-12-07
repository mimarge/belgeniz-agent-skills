# Kurgu keşfi ve plan

Bu dosyayı iş akışının 1. ve 2. adımında okuyun: projeyi tararken, geliştiriciye soru sorarken ve entegrasyon planını
yazarken. Burada uç ayrıntısı yoktur; her karar ilgili başvuruya bağlanır. Plan geliştirici onaylamadan kod yazılmaz.

## 1. Proje tarama listesi

Soru sormadan önce projeyi okuyun. Cevabı koddan çıkan bir şeyi geliştiriciye sormayın.

| Ne | Nereye bakılır | Hangi kararı etkiler |
| --- | --- | --- |
| Dil ve çatı | Paket ve derleme dosyaları, giriş noktası | İstemcinin yazılacağı dil; webhook işleyicisinde ham gövdenin nasıl alınacağı |
| HTTP istemcisi | Mevcut dış servis çağrıları | Yeni bağımlılık yerine mevcut istemciyi kullanma; zaman aşımı ve yeniden deneme yeri |
| Fatura ya da sipariş modeli | Veri modeli, tablolar, servis katmanı | Veri eşlemesi; ETTN ve belge durumunun nerede saklanacağı |
| Kuyruk, outbox, zamanlanmış iş | İş kuyruğu, cron, arka plan işçileri | Outbox ve yeniden deneme kalıbı; yoklama işinin yeri |
| Yapılandırma ve sır yönetimi | Ortam değişkenleri, sır kasası, yapılandırma dosyaları | `BELGENIZ_API_URL`, `BELGENIZ_API_KEY`, `BELGENIZ_WEBHOOK_SECRET` nereden okunur |
| Günlükleme | Günlük kütüphanesi, istek günlüğü ara katmanı | `Authorization` maskelemesinin nereye konacağı |
| Dışarıya açık HTTP uç noktası | Web sunucusu, ters vekil, alan adı | Webhook alıcısının kurulup kurulamayacağı |

Tarama sırasında bulduğunuz bir sırrı (anahtar, parola) sohbete ya da plana kopyalamayın; yalnız yerini söyleyin.
Kurallar: [security.md](security.md).

## 2. Geliştiriciye sorulacak sorular

Taramadan sonra yalnız cevabı koddan çıkmayan soruları sorun. En çok 12 soru; her biri bir kararı belirler.

| # | Soru | Belirlediği karar |
| --- | --- | --- |
| 1 | Hangi belgeleri keseceksiniz: fatura, e-İrsaliye, e-SMM, e-MM? | Belge türü, gönderim izinleri, JSON şeması |
| 2 | Alıcılarınız kim: e-Fatura mükellefi firmalar, son kullanıcılar, ikisi de? | Kanal karışık mı; gönderim öncesi sicil sorgusu gerekli mi |
| 3 | Belge verisi tek seferde mi hazır, yoksa adım adım ya da portalda kullanıcılarla birlikte mi düzenleniyor? | Gönderim yolu: doğrudan gönderim ya da taslak |
| 4 | Sisteminiz bugün UBL-TR XML üretiyor mu? | Gönderim yolu: JSON ya da UBL |
| 5 | Belge numarasını sizin sisteminiz mi veriyor, yoksa belgeniz mi versin? | Seri ve şablon kullanımı; numara çakışması hatası |
| 6 | Firmanın kaç şubesi var; her şube ayrı mı belge keser? | Şube modeli, anahtarın şube kapsamı |
| 7 | Gönderilen belgenin sonucunu ne kadar hızlı bilmeniz gerekiyor? | Webhook ana yoldur; yoklama en sık 15 dakikada bir olduğundan daha hızlı sonuç webhook ister (3.4) |
| 8 | İnternetten erişilebilen bir HTTPS adresiniz var mı ya da açılabilir mi? | Webhook kurulabilir mi |
| 9 | Size gelen faturaları da işleyecek misiniz (kabul ya da ret)? | Gelen belge kalıbı, yanıt izni |
| 10 | İptal, e-posta paylaşımı gibi işler entegrasyonda olacak mı? | Ek izinler; onay adımları |
| 11 | Günde yaklaşık kaç belge gönderilecek; yoğun saatler var mı? | Kuyruk, hız sınırı, sayfalama |
| 12 | Test ortamında hesap, e-belge aktivasyonu ve kontör hazır mı; anahtarı kim oluşturacak? | Doğrulama adımına geçiş; anahtar ve izin teslimi |

Soru 12 için: anahtar yalnız portalda, oturum açmış kullanıcı tarafından oluşturulur; ajan oluşturamaz
([security.md](security.md), "Anahtarla yapılamayanlar"). Test hesabının hazırlığı
[guide-docs-onboarding.md](guide-docs-onboarding.md)'de anlatılır.

## 3. Karar ağacı

Kararları bu sırayla verin. Her dalın sonucu plana yazılır.

### 3.1 Belge türü

- Fatura → `FATURA`; e-İrsaliye → `IRSALIYE`; e-SMM → `SMM`; e-MM → `MM`. Tür `documentType` alanıdır; verilmezse
  profilden çözülür.
- Her tür için gönderici ve alıcı alanları farklıdır. Alan listesi için JSON şemasına
  (`assets/schemas/*.schema.json`) ve uç dosyasına bakın.
- Kaynak: [guide-docs-json-documents.md](guide-docs-json-documents.md) ("Belge türü ve kanal").

### 3.2 Kanal

- İrsaliye e-İrsaliye'den, SMM e-SMM'den, MM e-MM'den gider. Kanal seçimi yoktur.
- Faturada kanalı siz seçmezsiniz. Sunucu gönderim anında alıcıyı GİB e-Fatura sicilinde belge tarihiyle sorgular:
  - Alıcı sicilde kayıtlı ve hesabı açıksa fatura e-Fatura'dan gider.
  - Değilse e-Arşiv'den gider ve profil `EARSIVFATURA` olur.
- Sunucunun kararı yanıttaki `resolved` nesnesindedir. Planda bu alanın saklanmasını öngörün.
- Göndermeden önce alıcının kanalını görmek gerekiyorsa (ör. kullanıcıya göstermek için):
  [`GET /v1/gib/registry/{identifier}`](api/registry/lookup.md).
- Seri ve şablon kanala bağlıdır: e-Fatura serisi e-Arşiv'de kullanılmaz. Numarasız gönderilen belgede numara,
  çözülen kanalın kullanımdaki serisinden alınır; o kanalda seri yoksa `NO_DEFAULT_SERIES` döner. İki kanala da
  numarasız belge kesilecekse iki kanal için de seri gerekir
  ([guide-docs-series-and-templates.md](guide-docs-series-and-templates.md)).
- e-Arşiv'e düşen faturada fatura tipi `EARSIVFATURA` profilinde geçerli olmalıdır; değilse
  `INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE` döner.
- Kaynak: [guide-docs-json-documents.md](guide-docs-json-documents.md) ("Kanal"),
  [guide-docs-series-and-templates.md](guide-docs-series-and-templates.md).

### 3.3 Gönderim yolu

| Durum | Yol | Başvuru |
| --- | --- | --- |
| Belge verisi sizde hazır, UBL üretmiyorsunuz | JSON gönderim (`document`) | [`POST /v1/documents`](api/documents/send.md), [guide-docs-json-documents.md](guide-docs-json-documents.md) |
| Sisteminiz UBL-TR XML üretiyor | UBL gönderim (`payloadBase64`) | [`POST /v1/documents`](api/documents/send.md) |
| Belge adım adım ya da kullanıcılarla birlikte dolduruluyor | Taslak → gönder | [`POST /v1/edocuments/drafts`](api/drafts/create.md), [guide-docs-drafts.md](guide-docs-drafts.md) |

- Hangi yol seçilirse seçilsin ETTN istemcide üretilir ve gönderimden önce kaydedilir; taslakta da belgenin `uuid` alanı
  taslak açılırken siz verirsiniz: [integration-patterns.md](integration-patterns.md) (kalıp 1; taslak için kalıp 3).
- İki biçim aynı istekte verilmez. Gönderim öncesi doğrulama gerekiyorsa belge araçları uçlarını
  [api-index.md](api-index.md)'de "Belge araçları" başlığı altında bulun.

### 3.4 Takip yolu

| Durum | Yol | Başvuru |
| --- | --- | --- |
| Dışarıya açık HTTPS adresi var | Webhook (birincil) + uzlaştırma yoklaması (ikincil) | [integration-patterns.md](integration-patterns.md) (kalıp 2), [guide-webhooks-overview.md](guide-webhooks-overview.md) |
| HTTPS adresi yok | Yalnız yoklama | [`GET /v1/documents/{ettn}`](api/documents/get.md), [`GET /v1/documents`](api/documents/list.md) |

- Webhook adresi `https` olmalıdır; iç ağ adresine çözülen adres reddedilir (`WEBHOOK_TARGET_BLOCKED`).
- Webhook aboneliği için anahtar bütün şubelerde geçerli olmalıdır (`APIKEY_ALL_BRANCHES_REQUIRED`) ve
  `webhook:manage` izni gerekir. Belge olaylarının teslimi için anahtar olayın belge türünü ve yönünü de görebilmelidir
  (ör. gelen e-Fatura için `invoice:view_in`); hiçbir görme izni yoksa abonelik `422 WEBHOOK_EVENT_NOT_VISIBLE` alır.
  Tablo: [guide-webhooks-overview.md](guide-webhooks-overview.md) "Görme izni".
- Hangi olaylara abone olunacağı: [events-index.md](events-index.md). Belge olayları:
  [events/konu-belgeler.md](events/konu-belgeler.md).
- Durum değişikliklerini almanın ana yolu webhook'tur. Ek olarak yoklama yapılacaksa aynı belge en sık 15 dakikada
  bir sorgulanır; liste ucuyla toplu uzlaştırma da 15 dakikadan sık çalıştırılmaz. Kaynak:
  [guide-webhooks-overview.md](guide-webhooks-overview.md). Bu sıklığı plana yazın; geliştiriciye sormayın.
- "Yalnız yoklama" dalında da aynı belge en sık 15 dakikada bir sorgulanır; bunu planda geliştiriciye açıkça gösterin.
- Durumlar, geçişler ve son durumlar:
  [guide-docs-json-documents.md](guide-docs-json-documents.md#gonderimden-sonra-belge-durumu). Olay teslim sırası
  garanti değildir; sıralama zarftaki `createdAt` iledir ([integration-patterns.md](integration-patterns.md), kalıp 2).

### 3.5 Şube modeli

| Durum | Karar | Başvuru |
| --- | --- | --- |
| Tek şube | Anahtarın tek şubesi kullanılır; başlık gerekmez | [guide-docs-authentication.md](guide-docs-authentication.md) |
| Çok şube | Her istekte şube açıkça seçilir (`X-Branch` ya da gövdedeki şube alanı) | [integration-patterns.md](integration-patterns.md) (kalıp 5) |

- Anahtarın şubelerini [`GET /v1/auth/whoami`](api/identity/whoami.md) ile öğrenin.
- ETTN ile şubeyi birlikte saklayın; yeniden denemede şubeyi değiştirmeyin.
- Webhook kullanılacaksa (3.4) anahtar bütün şubelerde geçerli olmalıdır. Şube kapsamlı bir gönderim anahtarı ile
  ayrı bir webhook anahtarı gerekip gerekmediğini planda geliştiriciyle kararlaştırın.

### 3.6 Gereken izinler

1. Plandaki her ucu [api-index.md](api-index.md)'de bulun ve "İzin" sütununu yazın.
2. "`a` ya da `b`" gösteriminde biri yeter; belge türüne uyanı seçin.
3. Listeyi tekilleştirip geliştiriciye verin. Anahtar portalda bu izinlerle oluşturulur.

Kaynak: [permissions.md](permissions.md), [security.md](security.md) ("En az izin").

## 4. Plan şablonu

Planı geliştiriciye bu biçimde sunun ve açık onay isteyin. Onaydan sonra değişen her madde yeniden onaylatılır.

```text
# belgeniz entegrasyon planı

## Kapsam
- Belge türleri: …          - Kanal: (fatura için) e-Fatura / e-Arşiv sicilden çözülür
- Gönderim yolu: JSON / UBL / taslak
- Takip yolu: webhook + yoklama / yalnız yoklama
- Gelen belge: var / yok     - Şube modeli: tek / çok (şubeler: …)

## Uçlar
| Amaç | Yöntem ve yol | Kademe | Başvuru dosyası |

## İzin listesi
- <izin> — hangi uç için

## Veri eşlemesi
| Bizim alan | belgeniz alanı (uç dosyasından) | Dönüşüm / not |
- ETTN ve şube nerede saklanır: …

## Hata ve yeniden deneme
- Outbox: tablo/kuyruk adı, durumlar
- Yeniden deneme sınıfları: yes → bekle ve yinele; after-fix → durdur ve bildir; no → durdur
- Geri alınamaz işlerde onay adımı: …

## Webhook
- Adres, abone olunan olaylar, imza doğrulama, tekrar ayıklama, sırrın saklandığı yer

## Test planı (testing-sandbox.md basamakları)
1. Kimlik  2. Seri ve şablon  3. Sicil sorgusu ve kanal  4. İlk belge  5. Durum
6. Hata yolları  7. Webhook test olayı  8. Yeniden gönderme ve tekrar ayıklama

## Açık sorular
- "Belgede yok" çıkan her konu burada soru olarak
```

- Uçlar tablosunda her satır [api-index.md](api-index.md)'deki dosyaya bağlanır. Alan listesini plana kopyalamayın.
- Veri eşlemesinde belgeniz tarafındaki alan adları yalnız uç dosyasından ve JSON şemasından alınır.
- Test planının ayrıntısı: [testing-sandbox.md](testing-sandbox.md). Canlıya geçiş ayrı bir onaydır:
  [go-live-checklist.md](go-live-checklist.md).
