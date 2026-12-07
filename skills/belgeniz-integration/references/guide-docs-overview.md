# Genel bakış

> belgeniz API'sinin ne yaptığını, belgelerin nasıl düzenlendiğini ve nereden başlayacağınızı anlatır.

Bu sayfa belgeniz API'sini tanıtır. Okuduktan sonra API'nin ne işe yaradığını, hangi ortamda çalışacağınızı ve ilk adımda hangi sayfayı açacağınızı bilirsiniz.

## API ne yapar

belgeniz API'si, kendi yazılımınızdan (ERP, muhasebe ya da e-ticaret sisteminiz) e-belge işlemlerini yapmanızı sağlar. Portalda elle yaptığınız işlerin bir bölümünü kodla yaparsınız:

- UBL-TR biçimindeki e-belgelerinizi gönderim hattına alırsınız.
- Gönderdiğiniz belgelerin durumunu ETTN ile sorgularsınız.
- Belgeleri listeler, ayrıntılarını ve GİB iptal taleplerini okursunuz.

Her istek bir API anahtarıyla kimlik doğrular. Anahtarı portalda siz oluşturursunuz. Anahtar yalnız seçtiğiniz izinlerle ve şubelerde çalışır.

## Belgeler iki katmandan oluşur

| Katman | Ne bulursunuz | Ne zaman açarsınız |
|---|---|---|
| Belgeler | Kısa makaleler: başlangıç adımları, kimlik doğrulama, hatalar | Bir konuyu ilk kez öğrenirken |
| API Dokümanları | Her uç için parametreler, yanıt şemaları, hata kodları | Kod yazarken ayrıntı ararken |

API Dokümanları doğrudan API'nin kendi tanımından (OpenAPI) üretilir. Uç listesi ve hata kodları elle yazılmaz, bu yüzden dokümanlar ile çalışan API aynı kalır. Dokümanlara [API Dokümanları](api-index.md) sayfasından ulaşırsınız. Bütün uçlarda ortak olan hatalar [ortak hatalar](errors-index.md) sayfasındadır.

## Test ve canlı ortam

API iki ortamda çalışır:

- Test ortamı (`https://api-sandbox.belgeniz.com`): Belgeler GİB'in test sistemine gider. Entegrasyonunuzu burada kurup denersiniz.
- Canlı ortam (`https://api.belgeniz.com`): Belgeler gerçek olarak düzenlenir. Canlı ortamın başvurusu şu an "yakında" olarak işaretlidir.

> [!KART] Temel adres
> ```text
> Test:  https://api-sandbox.belgeniz.com
> Canlı: https://api.belgeniz.com
> ```

Farkları [Test ve canlı ortam](guide-docs-test-and-live.md) sayfası anlatır.

## Nereden başlamalı

1. [Hızlı başlangıç](guide-docs-quickstart.md) sayfasında test ortamı için bir anahtar oluşturun ve ilk isteğinizi gönderin.
2. [Kimlik doğrulama ve anahtarlar](guide-docs-authentication.md) sayfasında izinleri, şube kapsamını ve anahtar güvenliğini okuyun.
3. Kodunuzun hataları doğru ele aldığından emin olmak için [Hataları ele alma](guide-docs-errors.md) sayfasını okuyun.
4. Kod yazarken [API Dokümanları](api-index.md) sayfasını açık tutun.

> [!NOT]
> Yapay zekâ ajanıyla çalışıyorsanız [AI Ajanları](guide-agents-overview.md) bölümüne bakın. Site, ajanların okuyabileceği biçimleri de sunar.
