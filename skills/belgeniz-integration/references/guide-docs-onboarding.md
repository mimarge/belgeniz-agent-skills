# Test ortamına başlangıç

> Test ortamında mali mührünüzle kayıt olur, e-belge aktivasyonunu GİB'in test sistemine yapar, seri ve şablonu denetler, kontör yükler ve ilk belgenizi gönderirsiniz.

Bu sayfa test ortamında sıfırdan belge gönderebilir hâle gelmenizi anlatır: kayıt, e-belge aktivasyonu, seri ve şablon, kontör, ilk gönderim. Sonunda API anahtarınızı oluşturup [Hızlı başlangıç](guide-docs-quickstart.md) sayfasına geçersiniz.

> [!UYARI]
> **Burası TEST ortamıdır.** Test ortamında düzenlediğiniz belgelerin **hiçbir resmî değeri yoktur.** Belgeler GİB'in **test sistemine** gider; gerçek bir alıcıya ulaşmaz, vergi kaydı oluşturmaz.
> e-Belge aktivasyonu da **GİB'in test sistemine** yapılır. Gerçek e-Fatura mükellefiyeti açılmaz, gerçek GİB etiketi (posta kutusu ya da gönderici birim) tanımlanmaz.
> Test ortamında yaptığınız hiçbir işlem canlı ortama taşınmaz. Canlıya geçerken kayıt ve aktivasyonu canlı ortamda yeniden yaparsınız.

## Başlamadan önce

Şunlar hazır olsun:

- **Panel adresi.** Her bayi kendi alan adında çalışır. Test ortamının panel adresi size ayrıca paylaşılır. Bu sayfada `https://<size-paylaşılan-panel-adresi>` diye geçer.
- **Mali mühür kartınız ve PIN kodu.** Kayıt, firmanızı mali mühür sertifikanızdan tanır.
- **İmzalayıcı uygulama.** Kartı okuyan yerel uygulama bu bilgisayarda çalışmalıdır. Kurulu değilse kayıt ekranındaki indirme bağlantısından kurarsınız (1. adım). Uygulamanın panelde görünen adı bayiye göre değişebilir.
- **Bayi / davet kodu (varsa).** Sizi sisteme alan bayi bir kod verdiyse yanınızda olsun.

Ortamların farkı için [Test ve canlı ortam](guide-docs-test-and-live.md) sayfasına bakın.

## 1. Mali mührünüzle kayıt olun

Bu adımın sonunda firmanız test ortamında kayıtlıdır ve ana kullanıcınızla panele girmiş olursunuz.

1. `https://<size-paylaşılan-panel-adresi>/login` adresini açın ve **Kayıt olun** bağlantısına basın.
2. **Kart:** "Mühür kartınızla başlayın" ekranında mali mühür kartınızı seçin, PIN kodunuzu yazın ve **Kartı doğrula** düğmesine basın. PIN yalnız bu bilgisayardaki imzalayıcıya gider; sunucuya gönderilmez.
3. **Sertifika:** Kartınızdan okunan sertifikayı (unvan, veren kurum, seri no) denetleyin ve **Sertifika ile devam et** düğmesine basın. Firmanız zaten kayıtlıysa panel bunu söyler; kullanıcı adınız ve parolanızla giriş yapın.
4. **Hesap:** Ana kullanıcıyı oluşturun: ad soyad, kullanıcı adı ve şifre. Panele bu bilgilerle girersiniz. **İleri** düğmesine basın.
5. **Firma:** Vergi dairesi, adres ve iletişim bilgilerini tamamlayın. Bayinizin verdiği kodu **Bayi / davet kodu (isteğe bağlı)** alanına yazın; kodunuz yoksa boş bırakın. **Devam** düğmesine basın.
6. **Sözleşme:** Hizmet sözleşmesini inceleyin ve **Sözleşmeyi mühürle ve tamamla** düğmesine basın. Sözleşme mali mührünüzle imzalanır, kurum karşı-imzasıyla kaydınız tamamlanır ve panele girersiniz.

> [!KART] İmzalayıcıya erişilemiyor
> "Mühür kartınızla başlayın" ekranı "İmzalayıcıya erişilemiyor" diyorsa imzalayıcı uygulama bu bilgisayarda kurulu değildir ya da çalışmıyordur.
> 1. Kurulu değilse aynı ekrandaki **Windows için indir** ya da **macOS için indir** bağlantısından indirip kurun.
> 2. Kuruluysa **İmza aracını aç** düğmesine basın.
> 3. Uygulama çalışınca **Tekrar dene** düğmesine basın ve kart seçimine devam edin.

> [!NOT]
> Kayıt sayfası bu adreste kayıt alınmadığını söylüyorsa size adresi paylaşan kuruluşa başvurun.

## 2. e-Belge aktivasyonu (GİB test sistemi)

Bu adımın sonunda şubeniz göndermek istediğiniz e-belge türünü test ortamında gönderebilir.

> [!UYARI]
> Test ortamında e-belge başvurusu ve aktivasyon **GİB'in test sistemine** gider. Gerçek mükellefiyet başvurusu yapılmaz, gerçek etiket açılmaz. Başvuru adımı ortamı **TEST** rozetiyle gösterir. **CANLI** rozeti görürseniz durun ve bayinize haber verin.

1. **Ayarlar > Belgeler > e-Belge Aktivasyonları** ekranını açın. Ekran bu şubenin hangi e-belgeyi gönderebildiğini gösterir.
2. Aktive etmek istediğiniz türü seçin. Sihirbaz sırayla **Belge türü**, (e-Fatura ve e-İrsaliye için) **Etiketler** ve **Onay** adımlarını gösterir.
3. **Belge türü:** e-Fatura, e-İrsaliye, e-Arşiv Fatura, e-Serbest Meslek Makbuzu, e-Müstahsil Makbuzu ya da e-Gider Pusulası.
4. **Etiketler** (yalnız e-Fatura ve e-İrsaliye): Gönderici birim (GB) ve posta kutusu (PK) etiketlerini denetleyin. Panel varsayılan adları önerir.
5. Firmanın GİB e-Fatura başvurusu yoksa araya **GİB başvurusu** adımı girer. Kartınızı seçip PIN'inizi yazın ve **Bağlan ve başvur** düğmesine basın. Başvuru formu hazırlanır, mührünüzle imzalanır ve GİB'in test başvuru sistemine iletilir.
6. **Onay:** Özeti denetleyin ve **Aktivasyonu başlat** düğmesine basın.
7. Panel "entegratör mührü sonrası imzanız istenecek" der. Entegratör mührü hazırlanınca aynı ekranda **Devam eden işlemler** altında işlemin yanında **İmzala** düğmesi çıkar.
8. **İmzala** düğmesine basın, kartınızı seçip PIN'inizi yazın ve **İmzala ve GİB'e gönder** düğmesine basın. İşlem GİB'in test sisteminde tamamlanınca tür ekranda aktif görünür.

## 3. Seri ve şablonu denetleyin

Bu adımın sonunda belgeleriniz doğru numarayla ve doğru görünümle kesilir.

Seri:

1. **Ayarlar > Belgeler > Seriler** ekranını açın ve belge türünü seçin.
2. "Bu türde seri yok — belge kesilemez." yazıyorsa **Seri tanımla** düğmesine basın.
3. **Seri kodu** penceresinde kodu yazın (ör. `MF`) ve **Oluştur** düğmesine basın. Serinin ayrı bir adı yoktur; kod aynı zamanda addır ve sonradan değişmez.
4. Türün birden çok serisi varsa numara kullanımdaki seriden gelir. Başka bir seriyi devreye almak için satırın menüsünden **Kullanıma al** seçin.

Seri belirtmeden gönderdiğiniz belge kullanımdaki seriden numara alır.

Şablon:

1. **Ayarlar > Belgeler > Şablonlar** ekranını açın ve belge türünü seçin.
2. **Kullanımda** bölümü belgelerin şu an hangi görünümle kesildiğini gösterir. **Önizle** ile görünümü denetleyin, **Düzenle** ile tasarımı değiştirin.
3. Yeni bir görünüm için **Yeni şablon** düğmesine basın. Diğer şablonlardan birini devreye almak için satırın menüsünden **Kullanıma al** seçin.

Şablon belirtmeden gönderdiğiniz belge kullanımdaki şablonla kesilir.

API'den seri ve şablon seçme kuralları [Seri ve şablon](guide-docs-series-and-templates.md) sayfasında.

## 4. Kontör yükleyin

Bu adımın sonunda belge gönderecek kontörünüz olur. Bakiyenizi **Ayarlar > Faturalama > Kontör** ekranında görürsünüz.

Test ortamında kartla ödeme iyzico'nun **deneme (sandbox)** ortamına gider; kartınızdan gerçek para çekilmez. Gerçek kartlar deneme ortamında çalışmaz; aşağıdaki iyzico test kartlarını kullanın.

1. Ayarlar'daki kontör durum bloğunda **Kontör satın al** eylemine basın.
2. **Paketler** sekmesinde bir paket seçin. Tabloda her paketin **Havale/EFT** ve **Kartla** fiyatı görünür; kapalı yöntemin yerinde **Kapalı** yazar.
3. Açılan pencerede **Ödeme yöntemi** olarak **Kartla öde** seçin ve **Kartla öde** düğmesine basın.
4. iyzico ödeme sayfasına geçersiniz. Bir test kartı numarası, ileri tarihli bir son kullanma tarihi ve herhangi bir CVV girin.
5. Ödeme onaylanınca panele dönersiniz ve kontörünüz hemen yüklenir.

Satın almak için kullanıcınızda "Ödeme ve plan yönetimi" izni olmalıdır; kayıtta oluşturduğunuz ana kullanıcı firma yöneticisidir.

> [!NOT]
> **Kartla ödeme seçeneği görünmüyorsa** kuruluşunuzdan, yani sizi sisteme alan bayiden kontör yüklemesi talep edin. Bu üç durumda olur:
> - **Kontör satın al** girişi hiç yoktur: bağlı olduğunuz kuruluş abonelik modelinde çalışır ya da paket satışı yapmaz.
> - **Kartla** sütununda **Kapalı** yazar ya da pencere "Kartla ödeme şu an kullanılamıyor." der: kuruluşun sanal POS'u (iyzico) tanımlı değildir ya da kart satışı kapalıdır.
> - Pencere "Bu paket şu an hiçbir yöntemle satın alınamıyor." der.

### iyzico test kartları

Son kullanma tarihi ve CVV için doğru biçimde herhangi bir değer yazın; son kullanma tarihi ileri bir tarih olmalıdır. Tam liste ve güncel hâli: [iyzico test kartları](https://docs.iyzico.com/ek-bilgiler/test-kartlari).

Başarılı yanıt veren kartlar:

| Kart numarası | Banka | Kuruluş | Tip |
|---|---|---|---|
| `5890040000000016` | Akbank | Mastercard | Banka kartı |
| `5526080000000006` | Akbank | Mastercard | Ticari kredi kartı |
| `9792072000017956` | Akbank | Troy | Kredi kartı |
| `4766620000000001` | Denizbank | Visa | Banka kartı |
| `4603450000000000` | Denizbank | Visa | Kredi kartı |
| `9792023757123604` | QNB | Troy | Banka kartı |
| `4987490000000002` | QNB | Visa | Banka kartı |
| `5311570000000005` | QNB | Mastercard | Kredi kartı |
| `9792020000000001` | QNB | Troy | Banka kartı |
| `9792030000000000` | QNB | Troy | Kredi kartı |
| `5170410000000004` | Garanti BBVA | Mastercard | Banka kartı |
| `5400360000000003` | Garanti BBVA | Mastercard | Kredi kartı |
| `374427000000003` | Garanti BBVA | American Express | Kredi kartı |
| `4475050000000003` | Halkbank | Visa | Banka kartı |
| `5528790000000008` | Halkbank | Mastercard | Kredi kartı |
| `4059030000000009` | HSBC | Visa | Banka kartı |
| `5504720000000003` | HSBC | Mastercard | Kredi kartı |
| `5892830000000000` | İş Bankası | Mastercard | Banka kartı |
| `4543590000000006` | İş Bankası | Visa | Kredi kartı |
| `4910050000000006` | Vakıfbank | Visa | Banka kartı |
| `4157920000000002` | Vakıfbank | Visa | Kredi kartı |
| `6500528865390837` | Vakıfbank | Troy | Banka kartı |
| `6501700194147183` | Vakıfbank | Troy | Kredi kartı |
| `5168880000000002` | Yapı Kredi | Mastercard | Banka kartı |
| `5451030000000000` | Yapı Kredi | Mastercard | Kredi kartı |

Yabancı kartlar:

| Kart numarası | Köken | Tip |
|---|---|---|
| `5400010000000004` | Yurt dışı | Kredi kartı |
| `4054180000000007` | Yurt dışı | Banka kartı |

Hata senaryosu denemek için (açıklamalar iyzico sayfasındaki metindir; tamamı iyzico sayfasında):

| Kart numarası | Sonuç |
|---|---|
| `4111111111111129` | Not sufficient funds |
| `4129111111111111` | Do not honour |
| `4127111111111113` | Lost card |
| `4125111111111115` | Expired card |
| `4124111111111116` | Invalid cvc2 |
| `4121111111111119` | Fraud suspect |
| `4130111111111118` | General error |
| `4151111111111112` | 3dsecure initialize failed |

## 5. İlk belgenizi gönderin

Bu adımın sonunda API ile test ortamına ilk belgenizi göndermiş olursunuz.

> [!UYARI]
> Bu belge **GİB'in test sistemine** gider ve **hiçbir resmî değeri yoktur.** Gerçek bir alıcıya fatura kesmiş olmazsınız.

1. **Ayarlar > Entegrasyonlar > API anahtarları** ekranında bir anahtar oluşturun. Adımlar [Hızlı başlangıç](guide-docs-quickstart.md) sayfasında, izinler ve şube kapsamı [Kimlik doğrulama ve anahtarlar](guide-docs-authentication.md) sayfasında.
2. Test ortamının API adresini kullanın:

```bash
export BELGENIZ_API_URL="https://api-sandbox.belgeniz.com"
```

3. [Hızlı başlangıç](guide-docs-quickstart.md) sayfasındaki örnekle ilk faturanızı gönderin. `sender.taxNumber` alanına kayıt olduğunuz firmanın VKN'sini yazın ve 2. adımda aktive ettiğiniz belge türünü seçin.

### Test alıcısı

e-Fatura denemelerinde alıcı olarak test ortamında tanımlı şu firmayı kullanabilirsiniz:

| Alan | Değer |
|---|---|
| `customer.taxNumber` | `1234567803` |
| `customer.name` | `TEST KURUM - 03` |
| `receiverAlias` | `urn:mail:defaultpk_kurum3@mimsoft.com.tr` |

> [!UYARI]
> Bu alıcı **yalnız test ortamına özeldir.** Canlıda kullanmayın; canlıda gerçek alıcınızın VKN'sini ve posta kutusu etiketini yazın.

## Sonraki adımlar

- Belgeyi önce taslak olarak hazırlamak için [Taslaklarla çalışma](guide-docs-drafts.md).
- Belge durumlarını izlemek için [Webhook'lar](guide-webhooks-overview.md).
- Hata yanıtları için [Hataları ele alma](guide-docs-errors.md).
- Belgeniz altyapısını kendi markanızla sunmak için [Franchise (white-label)](guide-docs-franchise.md).
