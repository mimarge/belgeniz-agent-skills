# Hatalar — İstek

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### ALIAS_CONFLICT

- Başlık: Posta kutusu etiketi iki yerde farklı verildi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekteki etiket alanı ile belge gövdesindeki aynı tarafın etiketi birbirinden farklı; hangisinin kullanılacağı belirlenemedi.
- Ne yapmalı: Etiketi yalnız bir yerde verin ya da iki yerde aynı yazın; hatalı alan gövdedeki `field` alanında yazar.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### ALIAS_NOT_APPLICABLE

- Başlık: Bu kanalda posta kutusu etiketi kullanılmaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge alıcının sicil kaydına göre e-Arşiv ya da posta kutusu kullanmayan bir kanala çözüldü; verilen etiket bu kanalda anlamsız.
- Ne yapmalı: Gövdedeki `field` alanında yazan etiket alanını istekten kaldırın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ASSET_EMPTY

- Başlık: Dosya boş
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gönderilen dosya çözüldükten sonra hiç bayt içermiyor; kaydedilmedi.
- Ne yapmalı: Dosyanın tamamını base64 olarak gönderip isteği yineleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### ASSET_ENCODING_INVALID

- Başlık: Dosyanın base64 kodlaması geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dosya alanı geçerli bir base64 metni değil; dosya bozulmuş ya da eksik gönderilmiş olabilir.
- Ne yapmalı: Dosyayı standart base64 alfabesi ve doğru dolguyla yeniden kodlayıp gönderin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### ASSET_TOO_LARGE

- Başlık: Dosya boyut sınırını aşıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dosya bu yükleme için izin verilen en büyük boyuttan büyük; kaydedilmedi.
- Ne yapmalı: Dosyayı küçültün (kırpın ya da daha düşük çözünürlükle kaydedin) ve yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### ASSET_TYPE_MISMATCH

- Başlık: Beyan edilen tür dosyanın içeriğiyle uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekte bildirilen içerik türü dosyanın baytlarından belirlenen türden farklı.
- Ne yapmalı: Tür beyanını dosyanın gerçek türüne göre düzeltin ya da beyanı göndermeyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### ASSET_TYPE_UNSUPPORTED

- Başlık: Dosya türü desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dosyanın içeriği kabul edilen türlerden biri değil; tür dosya adından değil içerikten belirlenir.
- Ne yapmalı: Dosyayı desteklenen bir türe (PNG, SVG ya da WEBP) dönüştürüp yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### ATTRIBUTE_VALUE_INVALID

- Başlık: Özellik değeri tanımın türüne uymuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen değer özelliğin veri türüne ya da seçenek listesine uymadı; değer yazılmadı.
- Ne yapmalı: Değeri tanımın türüne göre (metin, sayı, evet/hayır ya da listedeki bir seçenek) verip isteği yineleyin; gerekçe yanıtta yazar.
- Dönen uçlar: [PUT /v1/items/{id}/attributes/{definitionId}](../api/items/set-attribute-value.md)

### AUDIT_FILTER_UNSUPPORTED

- Başlık: Süzgeç eski kayıtlarda kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kişiler, otomasyon ya da müşavir kökeni, büro, metin araması ve şube süzgeçleri yalnız son 90 günün kayıtlarında çalışır; daha eski kayıtların sorgusu bu süzgeçleri desteklemez.
- Ne yapmalı: Süzgeci kaldırıp isteği yineleyin ya da aramayı son 90 günle sınırlayıp `GET /v1/audit-events` ile yapın.
- Dönen uçlar: [GET /v1/audit-events/older](../api/audit/older.md)

### BAD_REQUEST

- Başlık: İstek parametresi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Zorunlu bir sorgu parametresi eksik ya da izinli değerlerden biri değil; gerekçe gövdedeki `reason` alanında yazar.
- Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin.
- Dönen uçlar: 28 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### CODE_DOCUMENT_TARGET_REQUIRED

- Başlık: Kodun belgede yazılacağı alan geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kalem kodunun belgeye yazılması açık, ancak yazılacağı alan seçilmedi ya da seçilen alan tanınmıyor.
- Ne yapmalı: Kodun yazılacağı alanı izin verilen değerlerden seçin ya da kodu belgeye yazma ayarını kapatın.
- Dönen uçlar: [POST /v1/items](../api/items/create.md), [PATCH /v1/items/{id}](../api/items/update.md)

### CURSOR_INVALID

- Başlık: Sayfalama imleci geçersiz
- HTTP: 400
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgudaki imleç değeri çözülemedi.
- Ne yapmalı: İmleci önceki sayfanın yanıtından aynen alın ya da ilk sayfadan başlayın.
- Dönen uçlar: [GET /v1/documents](../api/documents/list.md)

### DOCUMENT_INVALID

- Başlık: JSON belge kurulamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: JSON belgeden UBL kurulamadı; sorunlu alanlar yollarıyla gövdedeki `issues` dizisinde yazar.
- Ne yapmalı: Listelenen alanları düzeltip isteği yeniden gönderin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md)

### DOCUMENT_TYPE_CONFLICT

- Başlık: Belge türü profille uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekte verilen belge türü ile belgenin profili birbirine uymuyor; tür sessizce değiştirilmedi.
- Ne yapmalı: Belge türünü profile uygun verin ya da `documentType` alanını çıkarıp türü profilden belirletin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md)

### DOCUMENT_TYPE_INVALID

- Başlık: Belge türü geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `documentType` desteklenen belge türlerinden biri değil.
- Ne yapmalı: Belge türünü uç belgesindeki değerlerden biriyle gönderin ya da alanı çıkarın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md)

### DOCUMENT_TYPE_UNDETERMINED

- Başlık: Belge türü belirlenemedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge türü verilmedi ve profilden ya da belge gövdesinden tek bir türe karar verilemedi.
- Ne yapmalı: Belge türünü `documentType` alanında açıkça verin ya da gövdede türü belirleyen taraf alanlarından yalnız birini doldurun.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### EMPTY_PAYLOAD

- Başlık: Belge içeriği boş
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdede ne dolu bir `payloadBase64` ne de `document` alanı var.
- Ne yapmalı: Belgenin UBL XML içeriğini Base64 olarak `payloadBase64` alanına ya da belge JSON'unu `document` alanına koyun.
- Dönen uçlar: [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### ENVELOPE_TOO_LARGE

- Başlık: Belge zarfı çok büyük
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgenin sıkıştırılmış hâli kabul edilen zarf boyutu sınırını aşıyor.
- Ne yapmalı: Belgeyi küçültün; ekleri ve gömülü içerikleri azaltın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EXCHANGE_RATE_NOT_ALLOWED

- Başlık: TRY işlemde kur verilemez
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem birimi TRY olduğu hâlde `exchange_rate` gönderildi.
- Ne yapmalı: `exchange_rate` alanını kaldırıp isteği yineleyin.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### EXCHANGE_RATE_REQUIRED

- Başlık: Döviz işlemde kur zorunlu
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem birimi TRY dışında, ancak `exchange_rate` gönderilmedi.
- Ne yapmalı: İşlem tarihindeki kuru `exchange_rate` alanında gönderin.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### EXPORT_TOO_MANY

- Başlık: Tek istekte çok fazla belge istendi
- HTTP: 400
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: PDF biçimli toplu dışa aktarmada tek istekte en çok 50 belge işlenir.
- Ne yapmalı: Belge listesini en çok 50 belgelik parçalara bölüp her parçayı ayrı istekle gönderin.
- Dönen uçlar: [POST /v1/documents/export](../api/documents/bulk-export.md)

### FOLDER_CYCLE

- Başlık: Klasör kendi altına taşınamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Klasörün yeni üstü klasörün kendisi ya da alt klasörlerinden biri; taşıma klasör ağacında döngü yaratırdı.
- Ne yapmalı: Klasörün kendi alt ağacında olmayan bir üst klasör seçin ya da klasörü köke taşıyın.
- Dönen uçlar: [PATCH /v1/folders/{id}](../api/folders/update.md)

### FOLDER_SCOPE_MISMATCH

- Başlık: Firma ve şube klasörü iç içe olamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Alt klasör üstüyle aynı düzeyde olmalı: firma geneli klasörün altına şube klasörü ya da şube klasörünün altına firma klasörü konamaz.
- Ne yapmalı: Üst klasörle aynı düzeyde bir klasör açın ya da düzeyi uyan başka bir üst klasör seçin.
- Dönen uçlar: [POST /v1/folders](../api/folders/create.md), [PATCH /v1/folders/{id}](../api/folders/update.md), [POST /v1/folders/ensure](../api/folders/ensure.md)

### FOLDER_TOO_DEEP

- Başlık: Klasör derinlik sınırı aşıldı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Klasör ağacı en çok üç düzey olabilir; istenen yer (taşınan alt ağaçla birlikte) bu sınırı aşıyor.
- Ne yapmalı: Daha üst düzeyde bir klasör seçin ya da ağacı sadeleştirip isteği yineleyin.
- Dönen uçlar: [POST /v1/folders](../api/folders/create.md), [PATCH /v1/folders/{id}](../api/folders/update.md), [POST /v1/folders/ensure](../api/folders/ensure.md)

### GTIP_INVALID

- Başlık: GTİP numarası geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kaleme verilen GTİP numarası 12 haneli geçerli bir gümrük tarife numarası değil.
- Ne yapmalı: GTİP numarasını 12 rakam olarak (noktalı ya da noktasız) düzeltin ya da alanı boş bırakın.
- Dönen uçlar: [POST /v1/items](../api/items/create.md), [PATCH /v1/items/{id}](../api/items/update.md)

### GTIP_ON_SERVICE

- Başlık: Hizmet kalemine GTİP verilemez
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: GTİP numarası yalnız stok kalemlerine yazılır; istekteki kalem hizmet türünde.
- Ne yapmalı: GTİP alanını kaldırın ya da kalemin türünü stok olarak verin.
- Dönen uçlar: [POST /v1/items](../api/items/create.md), [PATCH /v1/items/{id}](../api/items/update.md)

### HKS_CHARGE_INVALID

- Başlık: Komisyoncu masraf zinciri tutarsız
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: HKS komisyoncu faturasındaki masraf bloğu ödenecek tutarla tutarlı değil; belge GİB'e yanlış net tutar bildirirdi.
- Ne yapmalı: Masraf satırlarını ve ödenecek tutarı gövdedeki `reason` alanına göre düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### HKS_CHARGE_TOTAL_MISSING

- Başlık: Komisyoncu masraf toplamı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: HKS komisyoncu faturasında masraf zincirini kurmak için gereken toplam bilgisi yok.
- Ne yapmalı: Belgeye eksik toplam bilgisini gövdedeki `reason` alanına göre ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### IHRACKAYITLI_702_MIXED

- Başlık: İhraç kayıtlı vergi özeti satırlarla çelişiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İhraç kayıtlı faturada vergi özetindeki istisna kodları satırlardaki istisna kodlarıyla uyuşmuyor.
- Ne yapmalı: Vergi özetini satırlardaki istisna kodlarına göre gruplayın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### IMPORT_BATCH_ID_REQUIRED

- Başlık: İçe aktarma yığın kimliği gerekli
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `final: false` (ara parça) `batch_id` olmadan gönderildi; ara parçalar ancak aynı yığın kimliğiyle birleştirilebilir.
- Ne yapmalı: Bütün parçalara aynı `batch_id` (UUID) değerini ekleyin ya da tek istekte gönderin (`final` vermeyin).
- Dönen uçlar: [POST /v1/parties/import](../api/parties/import.md)

### IMPORT_TOO_MANY_ROWS

- Başlık: İçe aktarmada çok fazla satır
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekteki satır sayısı tek istek için üst sınırı aşıyor; hiçbir satır işlenmedi.
- Ne yapmalı: Satırları sınırın altında parçalara bölüp ayrı isteklerle gönderin.
- Dönen uçlar: [POST /v1/items/import](../api/items/import.md), [POST /v1/parties/import](../api/parties/import.md)

### INVALID_CONDITION

- Başlık: Kural koşulu geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kuralın koşul ağacı kurala uymuyor: alan ya da işleç tanınmıyor, değer eksik veya ağaç sınırları aşılmış. Yanıttaki `issues` listesi her sorunun yerini ve nedenini yazar.
- Ne yapmalı: Koşulu `issues` listesine göre düzeltin; geçerli alanları, işleçleri ve sınırları kural alanları ucundan okuyun.
- Dönen uçlar: [POST /v1/routing-rules](../api/branches/create-routing-rule.md), [PATCH /v1/routing-rules/{id}](../api/branches/update-routing-rule.md), [POST /v1/routing-rules/preview](../api/branches/preview-routing-rule.md)

### INVALID_CURSOR

- Başlık: Sayfalama imleci geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgudaki `cursor` değeri çözülemedi.
- Ne yapmalı: İmleci önceki sayfanın yanıtından aynen alın ya da ilk sayfadan başlayın.
- Dönen uçlar: [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md)

### INVALID_DOCUMENT

- Başlık: Belge nesnesi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `document` alanı yok ya da bir JSON nesnesi değil.
- Ne yapmalı: Belgeyi `document` alanında JSON nesnesi olarak gönderin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/documents](../api/documents/send.md)

### INVALID_DURATION

- Başlık: Bağlantı süresi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstenen bağlantı süresi firmanın izin verdiği sınırların dışında ya da süresiz bağlantı bu firmada kapalı.
- Ne yapmalı: Süreyi firmanın bağlantı süre sınırları içinde verin (`GET /v1/shares/channels` yanıtındaki `linkLimits`).
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md), [PATCH /v1/share-links/{id}](../api/shares/link-update.md), [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md)

### INVALID_EMAIL

- Başlık: E-posta adresi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Alıcı adresi geçerli bir e-posta adresi değil.
- Ne yapmalı: Alıcının e-posta adresini düzeltip isteği yineleyin.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md)

### INVALID_FORMAT

- Başlık: Bağlantı kipi ya da biçimi kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstenen bağlantı kipi ya da dosya biçimi bu çağıran için ya da bu belge kümesinde kullanılamaz.
- Ne yapmalı: Kipi ve biçimi vermeden isteği yineleyin; bağlantı alıcıya belge sayfasını açar.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md)

### INVALID_INPUT

- Başlık: Abonelik girdisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Olay listesi ya da açıklama izin verilen sınırların dışında.
- Ne yapmalı: Olay sayısını ve açıklama uzunluğunu sınırlar içine getirip isteği yineleyin.
- Dönen uçlar: [POST /v1/webhooks](../api/webhooks/create.md)

### INVALID_LIMIT

- Başlık: Sayfa boyutu geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgudaki `limit` değeri pozitif bir tam sayı değil.
- Ne yapmalı: `limit` değerini 1 ile 100 arasında bir tam sayı olarak verin.
- Dönen uçlar: [GET /v1/webhooks/{id}/deliveries](../api/webhooks/deliveries.md)

### INVALID_LINE_ITEMS

- Başlık: Kalem bilgisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `lineItems` alanı beklenen biçimde değil; ayrıntı gövdedeki `reason` alanında yazar.
- Ne yapmalı: Alanı uç şemasına göre düzeltin ya da kaldırın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### INVALID_QUERY

- Başlık: Sorgu geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgu alanlarından biri ucun beklediği biçimde ya da değer aralığında değil; ayrıntı gövdedeki `reason` alanında yazar.
- Ne yapmalı: Sorgu alanlarını uç belgesindeki kurallara göre düzeltip isteği yineleyin.
- Dönen uçlar: [GET /v1/pricing/email](../api/account/price-email.md), [GET /v1/pricing/quote](../api/account/price-quote.md)

### INVALID_REASON

- Başlık: Gerekçe geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `reason` alanı metin değil ya da ucun istediği uzunlukta değil.
- Ne yapmalı: `reason` alanını uç belgesindeki kurala uyan bir metin olarak gönderin.
- Dönen uçlar: [POST /v1/documents/{id}/cancel](../api/documents/cancel.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### INVALID_RECIPIENT

- Başlık: Alıcı geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Alıcı kanalla uyuşmuyor: e-postada adres, uygulama içinde kullanıcı kimliği gerekir; kullanıcı bu firmada yok ya da konuyu göremiyor.
- Ne yapmalı: Kanala uygun alıcıyı verin; uygulama içi alıcıları `GET /v1/shares/channels` yanıtından seçin.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md), [POST /v1/shares/resend](../api/shares/resend.md)

### INVALID_STATUS

- Başlık: Durum değeri geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `status` alanı izin verilen değerlerden biri değil.
- Ne yapmalı: `status` alanını `active` ya da `inactive` olarak verin veya alanı çıkarın.
- Dönen uçlar: [PATCH /v1/branches/{id}](../api/branches/update.md)

### INVALID_UPTO_DAY

- Başlık: Rapor son günü geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Rapor koşumunun son günü YYYY-AA-GG biçiminde geçerli bir takvim günü değil.
- Ne yapmalı: Son günü YYYY-AA-GG biçiminde gönderin ya da alanı göndermeyin; verilmezse dün (İstanbul) kullanılır.
- Dönen uçlar: [POST /v1/earsiv/report-runs](../api/documents/earsiv-report-run.md)

### LINK_CHANNEL_ROUTE

- Başlık: Bağlantı bu uçtan oluşturulmaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Paylaşım isteğinde `link` kanalı istendi; bağlantılı paylaşım ayrı uçtan oluşturulur.
- Ne yapmalı: Bağlantıyı `POST /v1/share-links` ile oluşturun.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md)

### LINK_EXCEEDS_AMOUNT

- Başlık: Belge bağları işlem tutarını aşıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgelere bağlanan tutarların toplamı işlemin tutarından büyük; işlem kaydedilmedi.
- Ne yapmalı: Bağ tutarlarını işlem tutarını aşmayacak biçimde düzeltip yineleyin.
- Dönen uçlar: [POST /v1/parties/{id}/transactions](../api/parties/record-transaction.md)

### LINK_SELF

- Başlık: Kalem kendisine bağlanamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Hedef kalem, bağlanacak kalemin kendisi ya da ona zaten bağlı bir kalem; bağ kurulmadı.
- Ne yapmalı: Hedef olarak başka bir kalem seçin.
- Dönen uçlar: [POST /v1/items/{id}/link](../api/items/link.md)

### LOGO_ANIMATED

- Başlık: Hareketli görsel logo olarak kabul edilmez
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dosya birden çok kare içeren hareketli bir görsel; logo tek kareli olmalıdır.
- Ne yapmalı: Görselin tek kareli (durağan) bir sürümünü yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### LOGO_ASPECT

- Başlık: Logonun en/boy oranı çok yüksek
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Logonun uzun kenarı kısa kenarına göre izin verilen orandan uzun.
- Ne yapmalı: Logoyu daha dengeli bir oranla kırpıp yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### LOGO_DIMENSIONS

- Başlık: Logonun çözünürlüğü sınır dışında
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Logonun bir kenarı izin verilen en küçük ya da en büyük piksel boyutunun dışında.
- Ne yapmalı: Logoyu sınırlar içindeki bir çözünürlükle kaydedip yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### MALFORMED_PAYLOAD

- Başlık: Gövdedeki base64 çözülemedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `payloadBase64` değeri base64 olarak çözülünce boş çıktı.
- Ne yapmalı: UBL XML'in baytlarını base64 ile kodlayıp gönderin.
- Dönen uçlar: [POST /v1/documents/preview](../api/documents/preview.md)

### MALFORMED_XML

- Başlık: Belge XML'i bozuk
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge ayrıştırılamadı: XML bozuk, UBL kökü tanınmıyor ya da belge numarası boş veya geçersiz.
- Ne yapmalı: Belgenin geçerli bir UBL-TR XML olduğunu denetleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/preview](../api/documents/preview.md)

### MISSING_BRANCH_ID

- Başlık: Şube kimliği eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu uç şube kimliğini sorgu parametresi olarak zorunlu ister; istekte yoktu.
- Ne yapmalı: Şube kimliğini `branchId` sorgu parametresiyle gönderin.
- Dönen uçlar: [GET /v1/account/aliases](../api/gib/aliases.md)

### MULTIPLE_TAX_TOTALS

- Başlık: Birden çok vergi özeti var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Fatura kökünde birden çok `cac:TaxTotal` var; tek vergi özeti bekleniyor.
- Ne yapmalı: Vergi özetlerini tek `cac:TaxTotal` altında birleştirin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### OVER_LIMIT_BRANCH_ONLY

- Başlık: Limit aşımı süzgeci yalnız şubede çalışır
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kredi limiti şube başına tanımlandığından `balance=over_limit` firma geneli kapsamda ya da şubesiz anahtarla kullanılamaz.
- Ne yapmalı: İsteği şube kapsamında (`scope` vermeden, gerekirse `X-Branch` ile) yineleyin.
- Dönen uçlar: [GET /v1/parties/balances](../api/parties/balances.md)

### PAGE_TOO_DEEP

- Başlık: Sayfa çok derin
- HTTP: 400
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sayfa numarasıyla sayfalama belirli bir kayıt derinliğiyle sınırlı ve istenen sayfa bu sınırı aşıyor.
- Ne yapmalı: Derin sayfalar için imleçle sayfalamayı kullanın.
- Dönen uçlar: [GET /v1/documents](../api/documents/list.md), [GET /v1/edocuments/drafts](../api/drafts/list.md), [GET /v1/shares](../api/shares/list.md)

### PARAM_NOT_APPLICABLE

- Başlık: Alan bu uçta geçerli değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdede bu uçta kullanılmayan bir alan var; hangi alan olduğu gövdedeki `reason` alanında yazar.
- Ne yapmalı: Alanı gövdeden çıkarın.
- Dönen uçlar: [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### PARAM_REMOVED

- Başlık: Alan kaldırıldı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdede artık desteklenmeyen bir alan var; yerine ne kullanılacağı gövdedeki `reason` alanında yazar.
- Ne yapmalı: Kaldırılan alanı gövdeden çıkarın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### PAYLOAD_AMBIGUOUS

- Başlık: Belge biçimi belirsiz ya da uçla uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki belge biçimi ucun beklediğiyle uyuşmuyor: XML ve JSON belge birlikte geldi ya da uç yalnız diğer biçimi kabul ediyor.
- Ne yapmalı: Belgeyi tek biçimde gönderin: XML için `payloadBase64`, JSON için `document` alanı; uç tek biçim kabul ediyorsa o biçimi kullanın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/document-tools/xml/validate](../api/tools/xml-validate.md), [POST /v1/documents](../api/documents/send.md)

### PERIOD_INVALID

- Başlık: Tarih takvimde yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgudaki gün değeri yıl-ay-gün biçiminde gerçek bir takvim günü değil.
- Ne yapmalı: Günü `YYYY-MM-DD` biçiminde ve takvimde var olan bir tarih olarak verin.
- Dönen uçlar: [GET /v1/item-reports/movements](../api/items/movement-report.md), [GET /v1/item-reports/profit](../api/items/profit-report.md), [GET /v1/item-reports/stock](../api/items/stock-report.md), [GET /v1/items](../api/items/list.md), [GET /v1/items/{id}](../api/items/get.md), [GET /v1/items/{id}/movements](../api/items/movements.md), [GET /v1/items/{id}/parties](../api/items/parties.md), [GET /v1/parties/{id}/ledger](../api/parties/ledger.md), [GET /v1/parties/{id}/statement.pdf](../api/parties/statement-pdf.md)

### PNG_DIMENSIONS

- Başlık: Görselin piksel boyutu çok büyük
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin bir kenarı izin verilen en büyük piksel boyutunu aşıyor.
- Ne yapmalı: Görseli daha düşük bir çözünürlükle kaydedip yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### PNG_INVALID

- Başlık: Görsel çözülemedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görsel ön taramadan geçti ancak saklanmak üzere yeniden kodlanırken çözülemedi.
- Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### PNG_MALFORMED

- Başlık: Görsel dosyası bozuk
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin başlığı ya da veri parçaları okunamadı.
- Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### PROFILE_INVALID

- Başlık: Profil tanınmıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgede verilen profil tanınan GİB profillerinden biri değil.
- Ne yapmalı: Profili GİB profil listesindeki değerlerden biriyle yazın ya da alanı çıkarıp profili sistemin çözmesine bırakın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md)

### REPORT_CURSOR_INVALID

- Başlık: Sayfa imleci geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen `cursor` değeri çözülemedi, başka bir sorguya ait ya da süresi dolmuş.
- Ne yapmalı: İmleci göndermeden ilk sayfayı yeniden isteyin ve sonraki sayfalar için yanıttaki imleci kullanın.
- Dönen uçlar: [GET /v1/report-runs](../api/reports/runs-list.md), [POST /v1/reports/rows](../api/reports/rows.md)

### REPORT_FILTER_NOT_FOUND

- Başlık: Süzgeçteki kayıt bulunamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Süzgeçte verilen bir kayıt (cari, ürün, şube vb.) yok ya da onu görme izniniz bulunmuyor; yerini `issues` dizisi gösterir.
- Ne yapmalı: Süzgeç değerlerini süzgeç değerleri ucundan alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/reports/preview](../api/reports/preview.md), [POST /v1/reports/rows](../api/reports/rows.md)

### REPORT_ROWS_TOO_MANY

- Başlık: Satır dökümü sınırı aşıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Rapor kaydının satır dökümü izin verilen en fazla satır sayısını aşıyor.
- Ne yapmalı: Süzgeç ekleyerek ya da dönemi daraltarak raporu yeniden üretin.
- Dönen uçlar: [POST /v1/reports/rows](../api/reports/rows.md)

### REPORT_TOO_MANY_GROUPS

- Başlık: Kırılım çok fazla değer üretiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen kırılım, bir raporda izin verilen en fazla grup sayısını aşıyor.
- Ne yapmalı: Süzgeç ekleyin, dönemi daraltın ya da kırılımı değiştirip isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/reports/preview](../api/reports/preview.md), [POST /v1/reports/rows](../api/reports/rows.md)

### ROWS_INVALID

- Başlık: Satırlarda hata var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Toplu istekteki bir ya da daha çok satır geçersiz; hiçbir satır işlenmedi. Yanıttaki `rows` her hatalı satırın numarasını ve kodunu verir.
- Ne yapmalı: Listelenen satırları düzeltip isteğin tamamını yeniden gönderin.
- Dönen uçlar: [POST /v1/item-adjustments/bulk](../api/items/bulk-adjustments.md)

### SAME_DOCUMENT

- Başlık: Belge kendisine bağlanamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağın iki ucu aynı belge ya da aynı faturanın (aynı ETTN) gelen ve giden kopyası.
- Ne yapmalı: Gövdede bağlanacak öbür belgenin kimliğini verin.
- Dönen uçlar: [POST /v1/documents/{id}/despatch-links](../api/documents/link-despatch.md), [POST /v1/documents/{id}/return-links](../api/documents/link-return.md)

### SCHEMA_INVALID

- Başlık: Belge şema doğrulamasından geçmedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge UBL-TR XSD ya da şematron doğrulamasından geçmedi; hatalar gövdedeki `errors` dizisinde yazar.
- Ne yapmalı: Belgeyi `errors` dizisindeki hatalara göre düzeltip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SENDER_IDENTIFIER_SCHEME_INVALID

- Başlık: Tanımlayıcı türü geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen tanımlayıcı türü göndericinin kalıcı ek tanımlayıcısı olamaz: GİB kod listesinde yok ya da belge başına girilen bir tür.
- Ne yapmalı: Göndericide kalıcı tanımlanabilen türlerden birini (ör. `MERSISNO`, `TICARETSICILNO`) kullanın; belge başına türleri belgede verin.
- Dönen uçlar: [PUT /v1/branches/{id}/sender-identifiers](../api/branches/set-sender-identifier.md)

### SIGNATURE_INVALID

- Başlık: İmza geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İmzalı belgenin imzası kriptografik olarak geçersiz.
- Ne yapmalı: Belgeyi yeniden imzalayıp gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SVG_CSS_IMPORT

- Başlık: Vektör görselin stili dış stil yüklüyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin stil bloğu başka bir stil dosyasını içe aktarıyor; güvenlik nedeniyle kabul edilmez.
- Ne yapmalı: Stili görselin içine yazın ve içe aktarma satırını kaldırın.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_CSS_SCRIPT

- Başlık: Vektör görselin stilinde yasak ifade var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin stili betik çalıştırabilen ya da dış adres yükleyen bir ifade içeriyor.
- Ne yapmalı: Stildeki betik ifadelerini ve dış adresleri kaldırıp yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_DOCTYPE

- Başlık: Vektör görsel belge türü bildirimi içeriyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görsel bir belge türü ya da varlık bildirimi içeriyor; güvenlik nedeniyle kabul edilmez.
- Ne yapmalı: Görseli belge türü bildirimi olmadan dışa aktarıp yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_EVENT_ATTRIBUTE

- Başlık: Vektör görselde olay niteliği var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin bir elemanı betik çalıştıran bir olay niteliği taşıyor.
- Ne yapmalı: Olay niteliklerini kaldırıp görseli yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_EXTERNAL_REFERENCE

- Başlık: Vektör görsel dış bir kaynağa başvuruyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görsel dış bir adresteki kaynağa başvuruyor; yalnız görselin kendi içindeki başvurular kabul edilir.
- Ne yapmalı: Dış kaynakları görselin içine gömün ya da başvuruları kaldırın.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_FORBIDDEN_ELEMENT

- Başlık: Vektör görselde yasak eleman var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görsel betik ya da yabancı içerik gibi güvenlik nedeniyle kabul edilmeyen bir eleman içeriyor.
- Ne yapmalı: Yasak elemanı kaldırıp görseli yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_MALFORMED

- Başlık: Vektör görsel okunamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görsel iyi biçimli bir XML belgesi değil.
- Ne yapmalı: Görseli bir vektör düzenleyicide yeniden dışa aktarıp yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_NO_DIMENSIONS

- Başlık: Vektör görselin boyutu belirlenemedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin kök elemanında piksel cinsinden genişlik ve yükseklik ya da görünüm kutusu yok.
- Ne yapmalı: Kök elemana piksel cinsinden genişlik ve yükseklik ya da görünüm kutusu ekleyip yeniden yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### SVG_ROOT_NOT_SVG

- Başlık: Dosyanın kök elemanı vektör görsel değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Dosya XML olarak okundu ancak kök elemanı bir vektör görsel elemanı değil.
- Ne yapmalı: Geçerli bir vektör görsel dosyası yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### TOO_MANY_COMBINATIONS

- Başlık: Tek istekte çok fazla varyant kombinasyonu
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekteki kombinasyon sayısı tek seferde izin verilen üst sınırı aştı; hiçbir varyant açılmadı.
- Ne yapmalı: Kombinasyonları üst sınırı aşmayan parçalara bölüp ayrı isteklerle gönderin; sınır yanıtta yazar.
- Dönen uçlar: [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### TOO_MANY_RECIPIENTS

- Başlık: Alıcı sayısı sınırı aşıldı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: E-posta paylaşımında tek istekte izin verilenden fazla alıcı verildi (en çok 10).
- Ne yapmalı: Alıcıları en çok 10 kişilik isteklere bölün.
- Dönen uçlar: [POST /v1/shares](../api/shares/create.md)

### TOO_MANY_ROWS

- Başlık: Satır sayısı üst sınırı aşıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Toplu istek tek seferde izin verilenden çok satır taşıyor; hiçbir satır işlenmedi. Yanıttaki `max_rows` üst sınırı verir.
- Ne yapmalı: Satırları `max_rows` sınırını aşmayan parçalara bölüp ayrı istekler gönderin.
- Dönen uçlar: [POST /v1/item-adjustments/bulk](../api/items/bulk-adjustments.md)

### TYPE_MISMATCH

- Başlık: Belge türü tutarsız
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgenin türü kendi içinde tutarsız: doğrulamada tespit edilen ya da JSON'dan kurulan tür, UBL kökü, profil ve beyan edilen türle uyuşmuyor.
- Ne yapmalı: UBL kökünü, `cbc:ProfileID` ve tip kodunu birbiriyle tutarlı yazın; JSON gövdede `documentType` ve profil alanlarını uyumlu verin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md)

### TYPE_UNMAPPED

- Başlık: Belge türü tanınmadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgenin UBL kökü, profili ya da tespit edilen türü desteklenen bir belge türüne eşlenemedi.
- Ne yapmalı: Desteklenen bir belge türü gönderin: e-Fatura, e-Arşiv, e-İrsaliye, e-SMM ya da e-MM.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### UNIT_IS_BASE

- Başlık: Ana birim için çevrim tanımlanmaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Çevrim istenen birim kalemin ana birimiyle aynı; ana birimin çarpanı her zaman 1 olduğundan çevrim eklenmedi.
- Ne yapmalı: Çevrimi kalemin ana biriminden farklı bir birim için tanımlayın.
- Dönen uçlar: [POST /v1/items/{id}/conversions](../api/items/add-conversion.md)

### UNIT_UNDEFINED

- Başlık: Birim kalemde tanımlı değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstenen birim kalemin ana birimi değil ve kalemde bu birim için çevrim yok; miktar ana birime çevrilemedi.
- Ne yapmalı: Ana birimi kullanın ya da önce kaleme bu birim için çevrim ekleyin.
- Dönen uçlar: [PATCH /v1/item-adjustments/{id}](../api/items/update-adjustment.md), [POST /v1/items/{id}/adjustments](../api/items/add-adjustment.md)

### UNSUPPORTED_TYPE

- Başlık: Belge türü desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge desteklenmeyen bir e-Arşiv alt paketi ya da belge tipi.
- Ne yapmalı: Desteklenen türlerden birini gönderin: e-Fatura, e-Arşiv Fatura, e-İrsaliye, e-Serbest Meslek Makbuzu ya da e-Müstahsil Makbuzu.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### USER_REQUIRED

- Başlık: İşlem kullanıcı oturumu ister
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Okundu ya da yazdırıldı işareti kişiye özgüdür; API anahtarının işaretleyebileceği bir kullanıcısı yoktur.
- Ne yapmalı: Kişisel işaretleri uygulamadan kullanıcı oturumuyla verin. Anahtarla yalnız arşiv ve ERP işaretleri ya da `scope: "all"` ile işaret temizliği yapılabilir.
- Dönen uçlar: [POST /v1/documents/mark](../api/documents/mark.md)

### VALIDATION_ERROR

- Başlık: İstek doğrulanamadı
- HTTP: 400
- Gövde alanı: `errorCode` ya da `error` (uca göre)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgu, yol parametresi ya da gövde ucun beklediği biçime uymuyor; ayrıntı gövdedeki alanlarda yazar.
- Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- Dönen uçlar: 154 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### VARIANT_COMBINATION_INVALID

- Başlık: Varyant kombinasyonu geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kombinasyonlardan en az biri varyant oluşturan özellik tanımlarına ya da değer türlerine uymadı; hiçbir varyant açılmadı.
- Ne yapmalı: Her kombinasyonda yalnız varyant oluşturan özellikleri ve tanıma uygun değerleri verip isteği yineleyin; gerekçe yanıtta yazar.
- Dönen uçlar: [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### WEBP_MALFORMED

- Başlık: WEBP dosyası bozuk
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Görselin başlığı okunamadı ya da dosya boyutuyla tutarsız.
- Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin.
- Dönen uçlar: [PUT /v1/branding/logo](../api/branding/logo-upload.md)

### WITHHOLDING_CODE_INVALID

- Başlık: Tevkifat kodu tanınmıyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kaleme verilen tevkifat kodu geçerli tevkifat kodları listesinde yok.
- Ne yapmalı: Tevkifat kodunu GİB tevkifat kodları listesinden seçin ya da alanı boş bırakın.
- Dönen uçlar: [POST /v1/items](../api/items/create.md), [PATCH /v1/items/{id}](../api/items/update.md)

### ADJUSTMENT_NOT_FOUND

- Başlık: Stok düzeltmesi bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir stok düzeltme kaydı yok.
- Ne yapmalı: Düzeltme kimliğini kalemin hareket listesinden alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/item-adjustments/{id}](../api/items/update-adjustment.md), [DELETE /v1/item-adjustments/{id}](../api/items/delete-adjustment.md)

### ATTRIBUTE_NOT_FOUND

- Başlık: Kalem özelliği bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen kimlikte bir özellik tanımı bu firmada yok ya da kimlik biçimi bozuk.
- Ne yapmalı: Özellik kimliğini özellik listesinden alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/item-attributes/{id}](../api/items/update-attribute.md), [DELETE /v1/item-attributes/{id}](../api/items/delete-attribute.md), [PUT /v1/item-attributes/order](../api/items/order-attributes.md), [PUT /v1/items/{id}/attributes/{definitionId}](../api/items/set-attribute-value.md)

### ATTRIBUTE_VALUE_NOT_FOUND

- Başlık: Kalemde bu özelliğin değeri yok
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Kalemde silinecek bir özellik değeri bulunamadı; kalem ya da özellik kimliği yanlış olabilir.
- Ne yapmalı: Kalem ayrıntısındaki özellik listesinden doğru kimlikleri alıp isteği yineleyin.
- Dönen uçlar: [DELETE /v1/items/{id}/attributes/{definitionId}](../api/items/delete-attribute-value.md)

### CONVERSION_NOT_FOUND

- Başlık: Birim çevrimi bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen kimlikte bir birim çevrimi bu firmada yok ya da kimlik biçimi bozuk.
- Ne yapmalı: Çevrim kimliğini kalem ayrıntısındaki çevrim listesinden alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/item-conversions/{id}](../api/items/update-conversion.md), [DELETE /v1/item-conversions/{id}](../api/items/delete-conversion.md)

### CURRENCY_NOT_FOUND

- Başlık: Para birimi kur bülteninde yok
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen para birimi, kullanılan TCMB kur bülteninde yayımlanmıyor.
- Ne yapmalı: Para birimi kodunu denetleyin; TCMB'nin yayımladığı bir kodla isteği yineleyin.
- Dönen uçlar: [GET /v1/tcmb/rates](../api/fx/rate.md)

### ENGAGEMENT_NOT_FOUND

- Başlık: Müşavir bağlantısı bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen kimlikle firmanın bir müşavir bağlantısı yok ya da kimlik bozuk.
- Ne yapmalı: Bağlantı kimliğini müşavir bağlantıları listesinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/advisors/{id}/cancel](../api/advisors/cancel.md), [POST /v1/advisors/{id}/end](../api/advisors/end.md), [POST /v1/advisors/{id}/reject](../api/advisors/reject.md)

### FOLDER_NOT_FOUND

- Başlık: Klasör bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen klasör (ya da verilen üst veya hedef klasör) firmada yok, anahtarın şubelerinden görünmüyor ya da kimliği UUID biçiminde değil.
- Ne yapmalı: Klasör kimliğini klasör listesinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/assign-folder](../api/folders/assign.md), [POST /v1/folders](../api/folders/create.md), [PATCH /v1/folders/{id}](../api/folders/update.md), [DELETE /v1/folders/{id}](../api/folders/delete.md), [POST /v1/folders/ensure](../api/folders/ensure.md)

### ITEM_NOT_FOUND

- Başlık: Kalem bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen kimlikte bir kalem bu firmada yok ya da kimlik biçimi bozuk.
- Ne yapmalı: Kalem kimliğini kalem listesinden alıp isteği yineleyin.
- Dönen uçlar: 18 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### LOGO_NOT_FOUND

- Başlık: Logo bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte ya da istenen düzeyde görebildiğiniz bir logo yok.
- Ne yapmalı: Güncel logo kimliğini ve düzeyini logo görünümünden okuyup isteği yineleyin.
- Dönen uçlar: [DELETE /v1/branding/logo](../api/branding/logo-delete.md), [GET /v1/branding/logo/{id}/content](../api/branding/logo-content.md), [PATCH /v1/branding/logo/placement](../api/branding/logo-placement.md)

### OFFICE_NOT_FOUND

- Başlık: Müşavir bürosu bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen VKN/TCKN değeri ya da davet koduyla bağlantı kurulabilecek etkin bir müşavir bürosu yok.
- Ne yapmalı: Değeri ya da davet kodunu büronuzdan doğrulayıp isteği yineleyin.
- Dönen uçlar: [POST /v1/advisors/lookup](../api/advisors/lookup.md)

### REPORT_PRESET_NOT_FOUND

- Başlık: Ön tanımlı rapor bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstekteki ön tanımlı rapor anahtarı (`preset:` önekli) tanımlı raporlardan hiçbirine karşılık gelmiyor.
- Ne yapmalı: Geçerli anahtarı rapor setleri listesindeki `presets` dizisinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/report-sets](../api/reports/sets-create.md), [GET /v1/report-sets/{id}](../api/reports/sets-get.md), [PATCH /v1/report-sets/{id}](../api/reports/sets-update.md), [DELETE /v1/report-sets/{id}](../api/reports/sets-delete.md)

### REPORT_RUN_NOT_FOUND

- Başlık: Rapor kaydı bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikle bir rapor kaydı yok, süresi dolmuş ya da kaydı görme izniniz bulunmuyor.
- Ne yapmalı: Kimliği rapor kayıtları listesinden alıp isteği yineleyin.
- Dönen uçlar: [GET /v1/report-runs/{id}](../api/reports/runs-get.md), [DELETE /v1/report-runs/{id}](../api/reports/runs-delete.md), [GET /v1/report-runs/{id}/export.pdf](../api/reports/runs-export-pdf.md), [GET /v1/report-runs/{id}/export.xlsx](../api/reports/runs-export-xlsx.md), [POST /v1/report-runs/{id}/save-as-set](../api/reports/runs-save-as-set.md), [POST /v1/reports/rows](../api/reports/rows.md)

### REPORT_SET_NOT_FOUND

- Başlık: Rapor seti bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikle bir rapor seti yok ya da set başka bir kullanıcının özel setidir ve görülemez.
- Ne yapmalı: Kimliği rapor setleri listesinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [GET /v1/report-sets/{id}](../api/reports/sets-get.md), [PATCH /v1/report-sets/{id}](../api/reports/sets-update.md), [DELETE /v1/report-sets/{id}](../api/reports/sets-delete.md)

### SHARE_NOT_FOUND

- Başlık: Paylaşım bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen kimlikte bir paylaşım bu firmada yok ya da anahtar onun konusunu göremiyor.
- Ne yapmalı: Paylaşım kimliğini oluşturma yanıtından alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/share-links/{id}](../api/shares/link-update.md), [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md), [POST /v1/share-links/{id}/revoke](../api/shares/link-revoke.md), [GET /v1/share-links/{id}/url](../api/shares/link-url.md), [GET /v1/shares/{id}](../api/shares/get.md), [POST /v1/shares/resend](../api/shares/resend.md)

### SUBJECT_NOT_FOUND

- Başlık: Paylaşım konusu bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen belge ya da konu bu firmada yok ya da anahtarın şubeleri onu göremiyor.
- Ne yapmalı: Konu kimliklerini denetleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/share-links](../api/shares/link-create.md), [POST /v1/shares](../api/shares/create.md), [POST /v1/shares/resend](../api/shares/resend.md)

### TAG_NOT_FOUND

- Başlık: Etiket bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen etiket kimliklerinden en az biri yok ya da bu kapsamda (firma geneli ve etkin şube) görünmüyor.
- Ne yapmalı: Etiket kimliklerini etiket listesinden alın; şubeye özel etiket için o şubeyi `X-Branch` başlığıyla seçin.
- Dönen uçlar: [POST /v1/documents/tags](../api/tags/assign.md), [POST /v1/edocuments/drafts/{id}/tags](../api/drafts/tags.md), [POST /v1/items/{id}/tags](../api/items/set-tags.md), [POST /v1/parties/{id}/tags](../api/parties/set-tags.md), [PATCH /v1/tags/{id}](../api/tags/update.md), [DELETE /v1/tags/{id}](../api/tags/delete.md)

### TARGET_NOT_FOUND

- Başlık: Hedef kalem bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: `target_item_id` ile verilen kalem bu firmada yok ya da kimlik biçimi bozuk.
- Ne yapmalı: Hedef kalem kimliğini kalem listesinden alıp isteği yineleyin.
- Dönen uçlar: [POST /v1/items/{id}/link](../api/items/link.md)

### UNKNOWN_ACTION

- Başlık: Eylem bilinmiyor
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Sorgudaki `action` biçimce doğru, ancak ücretlendirilebilir eylem kataloğunda böyle bir eylem yok.
- Ne yapmalı: Eylem anahtarını kontör kullanım kayıtlarındaki `action` değerlerinden birini kullanarak yineleyin.
- Dönen uçlar: [GET /v1/pricing/quote](../api/account/price-quote.md)

### ENGAGEMENT_STATE_CHANGED

- Başlık: Bağlantının durumu işleme uygun değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Müşavir bağlantısı istenen işlemin yapılabileceği durumda değil ya da durumu az önce değişti.
- Ne yapmalı: Bağlantının güncel durumunu listeden okuyun ve duruma uygun işlemi seçin.
- Dönen uçlar: [POST /v1/advisors/{id}/cancel](../api/advisors/cancel.md), [POST /v1/advisors/{id}/end](../api/advisors/end.md), [POST /v1/advisors/{id}/reject](../api/advisors/reject.md)

### IMPORT_BATCH_COMPLETED

- Başlık: İçe aktarma yığını tamamlanmış
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen `batch_id` ile yürüyen içe aktarmanın son parçası (`final: true`) daha önce gönderilmiş; yığın kapalı.
- Ne yapmalı: Yeni bir içe aktarma için yeni bir `batch_id` üretin. Yanıtta `results` varsa o satırlar yazılmıştır; tekrar göndermeyin.
- Dönen uçlar: [POST /v1/parties/import](../api/parties/import.md)

### IMPORT_BATCH_CONFLICT

- Başlık: İçe aktarma yığını başka bir içe aktarmaya ait
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen `batch_id` başka bir içe aktarmada (başka bir firma ya da kayıt türü) kullanılmış.
- Ne yapmalı: Her içe aktarma için yeni ve benzersiz bir `batch_id` (UUID) üretin.
- Dönen uçlar: [POST /v1/parties/import](../api/parties/import.md)

### ITEM_ARCHIVED

- Başlık: Kalem arşivlenmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem arşivlenmiş bir kalem üzerinde istendi; arşivdeki kalemle bu işlem yapılamaz, değişiklik uygulanmadı.
- Ne yapmalı: Kalemi arşivden çıkarıp isteği yineleyin ya da etkin bir kalem kullanın.
- Dönen uçlar: [POST /v1/items/{id}/adjustments](../api/items/add-adjustment.md), [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### ITEM_HAS_LINKED

- Başlık: Kaleme bağlı kalemler var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kaleme bağlanmış başka kalemler olduğu için kalem model olarak kullanılamaz; değişiklik uygulanmadı.
- Ne yapmalı: Önce bu kaleme bağlı kalemlerin bağını kaldırın, sonra isteği yineleyin.
- Dönen uçlar: [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### ITEM_HIERARCHY

- Başlık: Kalem bağı tek seviyeli olmalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstenen değişiklik bağlı ya da varyant kalemlerde ikinci bir seviye oluşturacaktı; değişiklik uygulanmadı.
- Ne yapmalı: Bağı ya da varyantı en üstteki kalem üzerinden kurun.
- Dönen uçlar: [PATCH /v1/items/{id}](../api/items/update.md), [POST /v1/items/{id}/link](../api/items/link.md)

### ITEM_IN_USE

- Başlık: Kalem kullanımda, silinemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Kalemin belge satırı, stok hareketi, bağlı kalemi ya da varyantı var; kalem silinmedi.
- Ne yapmalı: Kalemi silmek yerine arşivleyin; yanıttaki kullanım sayıları neyin bağlı olduğunu gösterir.
- Dönen uçlar: [DELETE /v1/items/{id}](../api/items/delete.md)

### ITEM_IS_LINKED

- Başlık: Kalem başka bir kaleme bağlı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kalem bir ana kaleme bağlanmış; bağlı kalemde bu işlem yapılamaz, değişiklik uygulanmadı.
- Ne yapmalı: İşlemi ana kalem üzerinde yapın ya da önce kalemin bağını kaldırın.
- Dönen uçlar: [PUT /v1/items/{id}/branches/{branchId}/min-stock](../api/items/set-min-stock.md), [PUT /v1/items/{id}/flag](../api/items/set-flag.md), [POST /v1/items/{id}/tags](../api/items/set-tags.md), [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### ITEM_IS_MODEL

- Başlık: Kalem bir model
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem varyantları olan bir model kalem üzerinde istendi; stok modelde değil varyantlarda tutulur, değişiklik uygulanmadı.
- Ne yapmalı: Stok işlemini ilgili varyant kalem üzerinde yapın.
- Dönen uçlar: [POST /v1/items/{id}/adjustments](../api/items/add-adjustment.md), [POST /v1/items/{id}/link](../api/items/link.md)

### ITEM_IS_SERVICE

- Başlık: Kalem bir hizmet
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem hizmet kalemi üzerinde istendi; hizmetin stoğu tutulmaz, değişiklik uygulanmadı.
- Ne yapmalı: Stok işlemini stoklu bir kalem üzerinde yapın; kalem stoklu olmalıysa türünü değiştirin.
- Dönen uçlar: [POST /v1/items/{id}/adjustments](../api/items/add-adjustment.md), [PUT /v1/items/{id}/branches/{branchId}/min-stock](../api/items/set-min-stock.md)

### ITEM_IS_VARIANT

- Başlık: Kalem bir varyant
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem bir modelin varyantı olan kalem üzerinde istendi; varyanttan yeni varyant üretilemez.
- Ne yapmalı: Varyantları varyantın bağlı olduğu model kalem üzerinden üretin.
- Dönen uçlar: [POST /v1/items/{id}/variants](../api/items/create-variants.md)

### LINK_EXPIRED_NEEDS_DURATION

- Başlık: Bağlantı yeni bir süreyle açılmalı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağlantının süresi dolmuş ya da korunacak bitiş tarihi firmanın güncel süre kuralına uymuyor; bağlantı süre verilmeden yeniden açılamaz.
- Ne yapmalı: İsteği gövdede `duration` (gün, dakika ya da süresiz) vererek yineleyin.
- Dönen uçlar: [POST /v1/share-links/{id}/reactivate](../api/shares/link-reactivate.md)

### LOGO_NO_LONGER_SAFE

- Başlık: Logo bugünkü güvenlik kurallarından geçmiyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Saklanan logo dosyası sunulmadan önce yeniden tarandı ve güncel güvenlik kurallarına uymadığı için sunulmadı.
- Ne yapmalı: Logoyu kurallara uyan yeni bir dosyayla değiştirin.
- Dönen uçlar: [GET /v1/branding/logo/{id}/content](../api/branding/logo-content.md)

### NOT_LINKED

- Başlık: Kalem bağlı değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Bağı kaldırılmak istenen kalem herhangi bir ana kaleme bağlı değil; değişiklik yapılmadı.
- Ne yapmalı: Kalemin bağ durumunu kalem detayından kontrol edin; bağlı değilse işlem gerekmez.
- Dönen uçlar: [DELETE /v1/items/{id}/link](../api/items/unlink.md)

### OPTION_IN_USE

- Başlık: Kullanımdaki seçenek kaldırılamaz
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kaldırılmak istenen liste seçeneklerinden en az biri kalemlerde değer olarak kullanılıyor; tanım güncellenmedi.
- Ne yapmalı: Seçeneği kullanan kalemlerin değerini değiştirin ya da seçeneği listede bırakıp isteği yineleyin; kullanılan seçenekler yanıtta yazar.
- Dönen uçlar: [PATCH /v1/item-attributes/{id}](../api/items/update-attribute.md)

### RECIPIENT_UNAVAILABLE

- Başlık: Alıcı adresi yeniden gönderime uygun değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Paylaşımın alıcı adresi kayıtta yok, çözülemiyor ya da tek bir geçerli e-posta adresi değil; yeniden gönderim yapılmadı.
- Ne yapmalı: Alıcıya yeni bir paylaşım oluşturarak gönderin; gövdedeki `ids` etkilenen paylaşımları listeler.
- Dönen uçlar: [POST /v1/shares/resend](../api/shares/resend.md)

### REPORT_PRESET_READ_ONLY

- Başlık: Ön tanımlı rapor değiştirilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Ön tanımlı raporlar salt okunurdur; düzenleme ya da silme isteği uygulanmadı.
- Ne yapmalı: Tanımı yeni bir rapor seti olarak kaydedin (kaynağı `sourcePresetKey` alanında belirtin) ve kopyayı düzenleyin.
- Dönen uçlar: [PATCH /v1/report-sets/{id}](../api/reports/sets-update.md), [DELETE /v1/report-sets/{id}](../api/reports/sets-delete.md)

### REPORT_RUN_FAILED

- Başlık: Rapor kaydı başarısız
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Rapor kaydı başarısız sonuçlandığı için bu kayıttan çıktı alınamaz.
- Ne yapmalı: Raporu yeniden üretin ve yeni kaydın çıktısını isteyin.
- Dönen uçlar: [GET /v1/report-runs/{id}/export.pdf](../api/reports/runs-export-pdf.md), [GET /v1/report-runs/{id}/export.xlsx](../api/reports/runs-export-xlsx.md)

### REPORT_RUN_NOT_ADHOC

- Başlık: Kayıt geçici sorguya ait değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Rapor kaydı bir rapor setinden ya da ön tanımlı rapordan üretilmiş; yalnız geçici sorgu kaydından rapor seti oluşturulabilir.
- Ne yapmalı: Rapor setini doğrudan rapor setleri ucuyla oluşturun.
- Dönen uçlar: [POST /v1/report-runs/{id}/save-as-set](../api/reports/runs-save-as-set.md)

### REPORT_RUN_NOT_FINISHED

- Başlık: Rapor henüz üretiliyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Rapor kaydı hâlâ üretim aşamasında; sonuç henüz hazır değil.
- Ne yapmalı: Kaydın durumunu okuyun; tamamlanınca isteği yineleyin.
- Dönen uçlar: [DELETE /v1/report-runs/{id}](../api/reports/runs-delete.md), [GET /v1/report-runs/{id}/export.pdf](../api/reports/runs-export-pdf.md), [GET /v1/report-runs/{id}/export.xlsx](../api/reports/runs-export-xlsx.md)

### REPORT_SET_ARCHIVED

- Başlık: Rapor seti arşivlenmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Rapor seti silinerek arşive alınmış; arşivdeki set düzenlenemez ve çalıştırılamaz.
- Ne yapmalı: Gerekiyorsa aynı tanımla yeni bir rapor seti oluşturun.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [PATCH /v1/report-sets/{id}](../api/reports/sets-update.md)

### REPORT_SET_VERSION_CONFLICT

- Başlık: Rapor seti siz düzenlerken değişti
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gövdedeki `version` setin güncel sürümüyle eşleşmiyor; başka bir istek seti sizden önce değiştirdi.
- Ne yapmalı: Seti yeniden okuyun, değişikliğinizi güncel sürüme uygulayın ve yeni `version` değeriyle isteği yineleyin.
- Dönen uçlar: [PATCH /v1/report-sets/{id}](../api/reports/sets-update.md)

### TARGET_ARCHIVED

- Başlık: Hedef kalem arşivlenmiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bağlanılmak istenen hedef kalem (ya da onun ana kalemi) arşivlenmiş; bağ kurulmadı.
- Ne yapmalı: Arşivlenmemiş bir hedef kalem seçin ya da hedefi önce arşivden çıkarın.
- Dönen uçlar: [POST /v1/items/{id}/link](../api/items/link.md)

### TARGET_IS_MODEL

- Başlık: Hedef kalem bir model
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Hedef kalem varyantları olan bir model; model kaleme bağlanılamaz, bağ kurulmadı.
- Ne yapmalı: Kalemi modele bağlamak yerine modelin varyantı olarak ekleyin ya da bir varyantı hedef seçin.
- Dönen uçlar: [POST /v1/items/{id}/link](../api/items/link.md)

### UNIT_CONVERSION_REQUIRED

- Başlık: Ana birim değişimi için çevrim çarpanı gerekli
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kalemin ana birimi değiştirilmek istendi, ancak yeni birimin eski birim karşılığı kalemde tanımlı değil ve istekte de verilmedi.
- Ne yapmalı: Yeni birimin eski ana birim karşılığını çarpan alanıyla birlikte gönderin.
- Dönen uçlar: [PATCH /v1/items/{id}](../api/items/update.md), [POST /v1/items/{id}/link](../api/items/link.md)

### VARIANT_NAME_FROM_MODEL

- Başlık: Varyantın adı değiştirilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Varyant kalemin adı bağlı olduğu model kalemden gelir; ad değişikliği uygulanmadı.
- Ne yapmalı: Adı model kalemde değiştirin; varyantların adı onunla birlikte güncellenir.
- Dönen uçlar: [PATCH /v1/items/{id}](../api/items/update.md)

### FST_ERR_CTP_BODY_TOO_LARGE

- Başlık: İstek gövdesi çok büyük
- HTTP: 413
- Gövde alanı: `code` (aynı kod `errorCode`'da da var; `error` HTTP durum adıdır)
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İstek gövdesi ucun boyut sınırını aştığı için kimlik denetiminden önce reddedildi.
- Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- Dönen uçlar: 151 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### PREVIEW_UNSUPPORTED_DOCTYPE

- Başlık: Belge türü önizlenemiyor
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: UBL'in kökü, senaryosu ve tip kodu desteklenen bir belge türüne karşılık gelmiyor.
- Ne yapmalı: Senaryo ve tip kodunu gönderilecek belge türüne göre düzeltin.
- Dönen uçlar: [POST /v1/document-tools/xml/transform](../api/tools/xml-transform.md), [POST /v1/documents/preview](../api/documents/preview.md)

### REPORT_INTERNAL

- Başlık: Rapor üretilemedi
- HTTP: 500
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Rapor üretilirken beklenmeyen bir iç hata oluştu.
- Ne yapmalı: İsteği bir kez yineleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/report-runs](../api/reports/runs-create.md), [POST /v1/reports/preview](../api/reports/preview.md), [POST /v1/reports/rows](../api/reports/rows.md)
