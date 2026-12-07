# Hatalar — e-SMM

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### ESMM_ALICI_KIMLIKSIZ

- Başlık: Alıcı kimliği geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Serbest meslek makbuzunda alıcının VKN/TCKN değeri yok ya da 10 veya 11 haneli değil; makbuz e-Arşiv raporuna alınamaz.
- Ne yapmalı: Alıcının (`AccountingCustomerParty`) VKN ya da TCKN değerini rakamlarla yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_ALICI_UNVANSIZ

- Başlık: Alıcının unvanı ya da adı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Serbest meslek makbuzunda alıcının unvanı ya da adı soyadı boş veya iki karakterden kısa.
- Ne yapmalı: Alıcının unvanını ya da adını soyadını makbuza ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_DOVIZ_DESTEKSIZ

- Başlık: Dövizli serbest meslek makbuzu desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzun para birimi Türk lirası değil; serbest meslek makbuzu yalnız TRY ile kabul edilir.
- Ne yapmalı: Makbuzu TRY para birimiyle düzenleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_GONDERIM_SEKLI_GECERSIZ

- Başlık: Gönderim şekli geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzda verilen gönderim şekli değeri KAGIT ya da ELEKTRONIK değil.
- Ne yapmalı: Gönderim şeklini KAGIT ya da ELEKTRONIK yazın veya alanı kaldırıp varsayılan elektronik gönderimi kullanın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_NET_GECERSIZ

- Başlık: Makbuzun ödenecek tutarı geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzun ödenecek tutarı (`PayableAmount`) sıfırdan büyük değil.
- Ne yapmalı: Ödenecek tutarı sıfırdan büyük olacak biçimde düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_SAAT_MISSING

- Başlık: Düzenleme saati eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Serbest meslek makbuzunda düzenleme saati (`cbc:IssueTime`) yok; e-Arşiv raporunda bu saat zorunludur.
- Ne yapmalı: Makbuza düzenleme saatini ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_TEVKIFAT_DESTEKSIZ

- Başlık: Tevkifat biçimi desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuz tevkifatı `cac:WithholdingTaxTotal` bloğunda taşıyor; bu biçim desteklenmiyor.
- Ne yapmalı: KDV tevkifatını `cac:TaxTotal` altında 9015 kodlu vergi satırı olarak yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_TYPECODE_MISSING

- Başlık: Makbuz tip kodu eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Serbest meslek makbuzu olarak gelen belgede `cbc:InvoiceTypeCode` yok.
- Ne yapmalı: Tip kodunu SERBESTMESLEKMAKBUZU olarak ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_VERGI_DESTEKSIZ

- Başlık: Vergi satırı desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzdaki bir vergi satırı kodsuz, desteklenen kodlar (0003, 0015, 9015) dışında ya da matrahı, oranı veya tutarı eksik.
- Ne yapmalı: Vergi satırlarını desteklenen kodlarla, matrah, oran ve tutarıyla yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### ESMM_VERGI_MISSING

- Başlık: Vergi kırılımı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzda e-Arşiv raporunun gerektirdiği vergi kırılımı yok.
- Ne yapmalı: Makbuza vergi kırılımını ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)
