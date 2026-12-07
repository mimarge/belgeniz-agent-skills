# Yapay zekâ ajanınızı hesabınıza bağlayın (MCP)

> Claude, ChatGPT gibi bir ajanı portal hesabınıza bağlayın; faturanızı sohbetle hazırlayın, gönderimi siz onaylayın.

Bu sayfa portalı kullanan **son kullanıcı** içindir: Claude, ChatGPT ya da Claude Code gibi bir yapay zekâ ajanını kendi portal hesabınıza bağlarsınız, sonra faturanızı, carilerinizi ve raporlarınızı sohbet ederek yönetirsiniz. Kod yazmanız ya da API anahtarı almanız gerekmez.

Entegratörler ve bayiler bu sayfayı müşterilerine olduğu gibi paylaşabilir ya da kendi anlatımlarına temel alabilir. Yazılımınızı portala bağlamak istiyorsanız aradığınız bu değil, REST API'dir; farkı sayfanın sonunda anlatılıyor.

## Nasıl çalışır

- Bağlantı **kullanıcı hesabına özeldir.** Her kullanıcı kendi ajanını kendi hesabıyla bağlar; bağlantı firmanın ortak anahtarı değildir.
- Ajan **sizin yetkilerinizle** çalışır. Portalda göremediğiniz bir şeyi ajan da göremez, yapamadığınız bir işi ajan da yapamaz.
- GİB'e gönderim gibi **geri alınamaz işleri ajan kendisi yapmaz**; onayınıza sunar. Siz portalda onaylamadan hiçbir belge gitmez.

> [!NOT]
> Test ortamının panelinden bağlandıysanız ajanın hazırladığı ve sizin onayladığınız belgeler GİB'in **test sistemine** gider; **hiçbir resmî değeri yoktur**, gerçek bir alıcıya ulaşmaz.

## Bağlanın

### 1. Portalda bağlantı adresini alın

1. Size paylaşılan panel adresinden (`https://<size-paylaşılan-panel-adresi>`) portala kendi kullanıcınızla girin.
2. Sol kenar çubuğunun altındaki adınıza tıklayın; açılan çekmecede **Hesap ayarları**'nı seçin.
3. **Ajan bağlantıları** sayfasını açın. Bu sayfayı her kullanıcı görür; ayrı bir yetki gerekmez.
4. **Bağlantı adresi** bölümündeki MCP adresini **Kopyala** düğmesiyle kopyalayın. Adres bayiden bayiye değişir; bu sayfada `<MCP adresi>` diye geçer.

> [!KART] Ajan bağlantıları sayfasında neler var
> - **Bekleyen onaylar:** ajanınızın onayınıza sunduğu işler.
> - **Bağlantı adresi:** ajan uygulamanıza ekleyeceğiniz MCP adresi ve uygulama başına kurulum adımları.
> - **Bağlantılarınız:** izin verdiğiniz ajanlar; bağlandığı ve son kullandığı zamanla. Bağlantıyı buradan kesersiniz.

Mali müşavirseniz ajanınızı büro hesabınızdan bir kez bağlarsınız; ajan her müşteri firmada size verilen yetkiyle çalışır. Müşteri firmanın ekranında bu sayfa yalnız o firmadaki bekleyen onayları gösterir.

### 2. Adresi ajan uygulamanıza ekleyin

Üçüncü taraf uygulamaların menüleri sık değişir; aşağıdaki adımlar portalda gösterilenlerle aynıdır.

**Claude** (claude.ai ve Claude masaüstü uygulaması)

1. Bağlayıcılar (Connectors) bölümünden özel bağlayıcı ekleyin (Add custom connector). Team/Enterprise planında bağlayıcıyı kuruluş yöneticiniz ekler; siz listeden bağlanırsınız.
2. Bir ad verin, MCP adresini sunucu adresi alanına yapıştırın ve eklemeyi tamamlayın; ardından bağlayıcıda oturum açmayı başlatın.
3. Açılan sayfada hesabınızı ve dönüş alan adını denetleyip bağlantıyı onaylayın.

**ChatGPT** (chatgpt.com; bağlayıcı eklemek için geliştirici kipi gerekir)

1. Ayarlarda geliştirici kipini (Developer mode) açın; kurumsal planlarda yöneticinizin izin vermesi gerekebilir.
2. Yeni bir uygulama ya da bağlayıcı oluşturun: MCP adresini yapıştırın, kimlik doğrulama olarak OAuth'u seçin.
3. Açılan sayfada hesabınızı ve dönüş alan adını denetleyip bağlantıyı onaylayın.

**Claude Code** (uçbirimde çalışan Claude Code). Portal, adresiniz yerleşmiş hazır komutu **Kopyala** düğmesiyle verir:

```bash
claude mcp add --transport http --scope user <ad> <MCP adresi>
```

1. Komutu uçbirimde çalıştırın; sunucu bütün projelerinizde kullanılacak biçimde eklenir.
2. Claude Code içinde `/mcp` yazın, sunucuyu seçip kimlik doğrulamayı başlatın; tarayıcıda açılan sayfayı izleyin.
3. Açılan sayfada hesabınızı ve dönüş alan adını denetleyip bağlantıyı onaylayın.

### 3. İzin ekranında onaylayın

Ajan uygulaması sizi portalın izin ekranına götürür: "**<Ajan>, <portal> hesabına erişmek istiyor**". Ekranda hangi hesapla bağlandığınızı ve yanıtın döneceği alan adını görürsünüz. Doğruysa **İzin ver**'e, değilse **Reddet**'e basın.

> [!UYARI]
> Dönüş alan adı kullandığınız ajan uygulamasının adresi değilse ya da bağlanmayı siz başlatmadıysanız izin vermeyin. Ekran böyle bir uyuşmazlığı ayrıca uyarıyla gösterir.

İzin verdikten sonra bağlantı **Bağlantılarınız** listesinde görünür ve ajanınız çalışmaya hazırdır.

## Neler yapabilirsiniz

Ajana günlük dilde yazmanız yeterli; hangi aracı kullanacağına ajan kendisi karar verir. Aşağıdaki istemler örnektir.

| Ne | Örnek istem | Onay gerekir mi |
|---|---|---|
| Fatura ve irsaliye hazırlama, kontrol, önizleme | "ABC Ltd.'ye 10 adet A4 kâğıt için e-Fatura hazırla, önce kontrol et." | Hayır (taslak) |
| Taslakları kaydetme, düzeltme, silme | "Dünkü taslakta birim fiyatı 120 TL yap." | Hayır |
| GİB'e gönderim | "Bu iki taslağı gönder." | **Evet** |
| Belge arama ve okuma | "Bu ay kesilen faturaları listele." / "Takılan gönderim var mı?" | Hayır |
| Cari ve kalem | "Yeni cari ekle: …" / "Kalem listemde 'toner' var mı?" | Hayır |
| Mükellefiyet sorgusu | "Bu VKN e-Fatura mükellefi mi?" | Hayır |
| Seri, şablon, şube, kod listeleri | "Hangi faturalama serilerim var?" | Hayır (yalnız okur) |
| Gelen faturaya kabul/red, irsaliye yanıtı | "Dünkü gelen faturayı reddet, gerekçe: fiyat hatalı." | **Evet** |
| e-Arşiv faturayı iptal | "Bu e-Arşiv faturayı iptal et." | **Evet** |
| Belgeyi e-postayla gönderme | "Bu faturayı müşteriye e-postayla ilet." | **Evet** |
| Paylaşım bağlantısı | "Bu faturalar için süreli bir paylaşım bağlantısı oluştur." | Hayır |
| Tahsilat ve ödeme kaydı | "ABC Ltd.'den 5.000 TL tahsilat kaydet." | Hayır |
| Cari ekstresi, stok, raporlar | "ABC Ltd.'nin bu yılki ekstresini çıkar." / "Stok durumunu göster." | Hayır |
| e-Belge mevzuatı soruları | "İade faturasında hangi alanlar zorunlu?" | Hayır |
| Onay bekleyen işler | "Onayımı bekleyen işlemler neler?" / "Gönderim isteğini geri çek." | Hayır |

Onay gerektirmeyen yazma işleri (taslak, cari, kalem, ödeme kaydı, paylaşım bağlantısı, kayıtlı rapor) geri alınabilir işlerdir ve hesabınızın izinleriyle hemen yapılır.

## Onay ve güvenlik

Ajan geri alınamaz bir iş istediğinde iş yapılmaz, **onay isteği** açılır:

1. İstek **Hesap ayarları › Ajan bağlantıları › Bekleyen onaylar** listesine düşer; ajan da size doğrudan onay bağlantısını verir.
2. **İncele** ile onay sayfasını açın; neyin yapılacağını görürsünüz (ör. hangi taslaklar GİB'e gidecek).
3. **Onayla** derseniz iş yapılır; **Reddet** derseniz isteğe bağlı bir gerekçe yazarak kapatırsınız.
4. Onay süresi sınırlıdır (varsayılan 30 dakika). Süresi dolan istek kendiliğinden kapanır.

Güvencenin portal tarafında olduğunu bilin: onay kuralı ajan uygulamasının iyi davranmasına bırakılmaz, portalın kendisi uygular. Ajan;

- kendi isteğini onaylayamaz, reddedemez;
- onaylanan işin dışına çıkamaz (onayladığınız taslaklar yerine başka belge gönderemez);
- API anahtarı, kullanıcı ve rol, parola, GİB hesabı, numaralama serisi, görünüm şablonu ve bildirim tercihi gibi ayarları değiştiremez;
- yeni ajan bağlantısı onaylayamaz.

> [!UYARI]
> Ajan sizin yetkilerinizle çalışır: hesabınızın yapabildiği her geri alınabilir yazmayı ajan da yapabilir. Ajanı yalnız güvendiğiniz bir uygulamaya ve yalnız kendi hesabınızla bağlayın.

## Bağlantıyı kaldırın

1. **Hesap ayarları › Ajan bağlantıları › Bağlantılarınız** listesini açın.
2. Kaldırmak istediğiniz ajanın satırında **Bağlantıyı kes**'e basın ve **Evet, bağlantıyı kes** ile onaylayın.
3. Ajanın erişimi en geç yarım dakika içinde sona erer; ajan hesabınıza bir daha erişemez. Yeniden kullanmak isterseniz baştan bağlanırsınız.

Ajan uygulamasından bağlayıcıyı silmek tek başına yetmez; erişimi kesin olarak bitirmek için bağlantıyı portaldan kesin.

## Geliştiriciyseniz

Bu sayfadaki MCP bağlantısı **son kullanıcı** içindir: kişi kendi hesabıyla bağlanır, ajan o kişinin yetkileriyle çalışır, geri alınamaz işleri o kişi tek tek onaylar.

Kendi yazılımınızı (ERP, e-ticaret, muhasebe programı) portala bağlıyorsanız **REST API** kullanın:

| | MCP (bu sayfa) | REST API |
|---|---|---|
| Kimin için | Portalı kullanan kişi | Entegrasyon yazan geliştirici |
| Kimlik | Kullanıcı girişi + izin ekranı (OAuth) | Firma için oluşturulan API anahtarı |
| Kim çalıştırır | Kişinin ajan uygulaması | Sizin sunucunuz |
| Gönderim | Her seferinde kullanıcı onayı | Kodunuz doğrudan gönderir |
| Webhook aboneliği | Yapılamaz | Yapılır |

Başlamak için [Kimlik doğrulama](guide-docs-authentication.md) ve [Hızlı başlangıç](guide-docs-quickstart.md) sayfalarına bakın. Kod yardımcınıza bu siteyi okutmak için `/llms.txt` adresini verin; ayrıntı [AI Ajanları için dev-docs](guide-agents-overview.md) sayfasında.
