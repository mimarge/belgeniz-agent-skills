# Hatalar — Numaralama

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### DOCNO_FORMAT

- Başlık: Belge numarası biçimi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge numarası (`cbc:ID`) üç karakterli önek, dört haneli yıl ve dokuz haneli sıra biçiminde değil.
- Ne yapmalı: Belge numarasını bu biçimde yazın ya da belgeyi numarasız gönderip numarayı sistemin vermesini sağlayın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### DOCNO_YEAR_MISMATCH

- Başlık: Belge numarasının yılı belge tarihiyle uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge numarasındaki yıl, belge tarihinin yılından farklı.
- Ne yapmalı: Belge numarasındaki yılı belge tarihiyle aynı yapın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### NUMBER_REJECTED

- Başlık: Belge numarası numaralama kurallarına uymuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge numarası, belge tarihi ya da seri tanımı numaralama kurallarına uymuyor.
- Ne yapmalı: Belge numarasını, tarihini ya da seri tanımını düzeltip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SEED_INVALID

- Başlık: Kaldığınız numara listesinde hatalı satır var
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Beyan listesindeki satırlardan en az biri geçersiz (varyant biçimi, yinelenen varyant ve yıl, tarih ya da tarihin yılı); hiçbir satır kaydedilmedi.
- Ne yapmalı: Gövdedeki ayrıntıda sırasıyla verilen satırları düzeltip listeyi yeniden gönderin.
- Dönen uçlar: [POST /v1/series](../api/series/create.md), [POST /v1/series/{id}/seed](../api/series/seed.md)

### SERIES_DOCTYPE_MISMATCH

- Başlık: Seri türü belgeyle uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen seri başka bir belge türüne ait.
- Ne yapmalı: Belgenin türüne ait bir serinin öneğini verin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SERIES_INACTIVE

- Başlık: Seri pasif
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seçilen seri pasif olduğu için numara veremez.
- Ne yapmalı: Etkin bir seri seçin ya da seriyi portalda etkinleştirin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SERIES_LOOKUP_REJECTED

- Başlık: Seri listesi alınamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Seri listesi isteği reddedildi; seri seçimi doğrulanamadı.
- Ne yapmalı: Seri ayarlarını portalda denetleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SERIES_NOT_FOUND

- Başlık: Seri bulunamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen seri öneği firmanın hiçbir serisine çözülmüyor.
- Ne yapmalı: Seriyi portalın seriler ekranında tanımlayın ya da var olan bir önek verin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SERIES_PREFIX_INVALID

- Başlık: Seri öneği biçimi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `seriesPrefix` 1–3 karakterlik büyük harf ya da rakam değil; seri kimliği değil seri öneği beklenir.
- Ne yapmalı: Serinin öneğini (ör. ABC) verin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/document-tools/json/validate](../api/tools/json-validate.md), [POST /v1/documents](../api/documents/send.md)

### SERIES_PREFIX_NOT_APPLICABLE

- Başlık: Seri öneği bu belgede kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: `seriesPrefix` yalnız numarasız belgede geçerlidir; bu belgenin numarası zaten var.
- Ne yapmalı: Numaralı belgede `seriesPrefix` alanını kaldırın ya da belgeyi numarasız gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### CHAIN_ALREADY_USED

- Başlık: Varyant numara vermiş
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Beyan edilen varyantlardan en az biri zaten numara verdiği için beyan gerçeğin üzerine yazılamaz; liste tek işlemde yazıldığından hiçbir satır kaydedilmedi.
- Ne yapmalı: Gövdedeki aday satırları listeden çıkarıp kalanları yeniden gönderin.
- Dönen uçlar: [POST /v1/series/{id}/seed](../api/series/seed.md)

### CORRECTION_DATE_IN_PAST

- Başlık: Düzeltilmiş belgenin tarihi geçmişte
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu ETTN ile daha önce gönderilmiş bir belge var; düzeltilerek yeniden gönderilen belge yeni numara alır ve tarihi bugünden önce olamaz.
- Ne yapmalı: Belge tarihini bugün ya da sonrası yapın veya belgeyi yeni bir ETTN ile gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### CORRECTION_SERIES_CHANGED

- Başlık: Düzeltilmiş belgenin serisi değiştirilemez
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Düzeltilerek yeniden gönderilen belgenin numarası ilk gönderimdeki seriden verilir; istekte başka bir seri seçildi.
- Ne yapmalı: Seriyi ilk gönderimdeki gibi bırakın ya da belgeyi yeni bir ETTN ile gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### NO_DEFAULT_SERIES

- Başlık: Varsayılan seri tanımlı değil
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Geri tarihli numarasız belgeyi numaralamak için belge türünde varsayılan, etkin bir seri gerekir; tanımlı değil.
- Ne yapmalı: Portalda seriler ekranından belge türü için varsayılan seriyi işaretleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### NUMBER_CONFLICT

- Başlık: Belge numarası çakışıyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge numarası başka bir beyan ya da ayırmayla zaten kayıtlı.
- Ne yapmalı: Belgeye kullanılmamış bir numara verin ya da belgeyi numarasız gönderin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### NUMBER_RESERVE_CONFLICT

- Başlık: Numara ayrılamadı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Geri tarihli belge için numara ayırma isteği serinin durumuyla ya da önceki bir istekle çakıştı.
- Ne yapmalı: Gövdedeki `reason` alanında yazan açıklamaya göre belge tarihini ya da seriyi düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### PREFIX_CONFLICT

- Başlık: Seri öneki çakışıyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Önek firma genelinde tekildir; aynı önek ya da biri ötekinin başı olan bir önek başka bir seride zaten tanımlı.
- Ne yapmalı: Başka bir önek seçin; çakışan önek gövdedeki ayrıntıda yazar.
- Dönen uçlar: [POST /v1/series](../api/series/create.md)

### SERIES_IN_USE

- Başlık: Seri kullanımda
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Seri numara verdiği ya da kaldığı numara beyan edildiği için silinemez.
- Ne yapmalı: Seriyi silmek yerine pasifleştirin.
- Dönen uçlar: [DELETE /v1/series/{id}](../api/series/delete.md)

### NUMBERING_UNAVAILABLE

- Başlık: Numaralama geçici olarak yapılamıyor
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Belge numarası doğrulanamadığı ya da ayrılamadığı için belge kabul edilmedi.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md)

### SERIES_UNAVAILABLE

- Başlık: Seri bilgisi geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Seri listesi geçici olarak alınamadığı için seri seçimi doğrulanamadı.
- Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)
