# Hatalar — e-Arşiv

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### EARSIV_ALICI_KIMLIKSIZ

- Başlık: Alıcı kimliği e-Arşiv raporu için geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Arşiv faturasında alıcının VKN/TCKN değeri yok ya da 10 veya 11 haneli bir sayı değil; belge e-Arşiv raporuna alınamaz.
- Ne yapmalı: Alıcının (`AccountingCustomerParty`) VKN ya da TCKN değerini rakamlarla yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EARSIV_ALICI_UNVANSIZ

- Başlık: Alıcının unvanı ya da adı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Arşiv faturasında alıcının unvanı ya da adı soyadı boş veya iki karakterden kısa; belge e-Arşiv raporuna alınamaz.
- Ne yapmalı: Alıcının unvanını ya da adını soyadını belgeye ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EARSIV_CURRENCY_UNSUPPORTED

- Başlık: Para birimi e-Arşiv raporunda desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgenin para birimi GİB e-Arşiv rapor şemasının kabul ettiği listede yok; belge hiçbir rapora giremez.
- Ne yapmalı: e-Arşiv rapor şemasının kabul ettiği bir para birimi kullanın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EARSIV_SAAT_MISSING

- Başlık: Düzenleme saati eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Arşiv faturasında düzenleme saati (`cbc:IssueTime`) yok; e-Arşiv raporunda bu saat zorunludur.
- Ne yapmalı: Belgeye düzenleme saatini ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EARSIV_TYPE_UNSUPPORTED

- Başlık: Fatura tipi e-Arşiv raporunda desteklenmiyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu fatura tipi için e-Arşiv raporu üretilemiyor; belge kabul edilseydi hiçbir rapora giremezdi.
- Ne yapmalı: Belgeyi e-Arşiv raporunun desteklediği bir fatura tipiyle düzenleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### INTERNET_SALE_INVALID

- Başlık: İnternet satışı bilgisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Arşiv faturasındaki internet satışı bilgilerinden biri e-Arşiv rapor şemasına uymuyor.
- Ne yapmalı: İnternet satışı alanlarını gövdedeki `reason` alanında yazan açıklamaya göre düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE

- Başlık: Fatura tipi e-Arşiv kanalında kullanılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Alıcı e-Fatura sicilinde kayıtlı olmadığı için belge e-Arşiv kanalına çözüldü; belgenin fatura tipi bu kanalda geçerli değil ve sessizce değiştirilmedi.
- Ne yapmalı: Fatura tipini e-Arşiv'de geçerli bir tiple değiştirin ya da alıcının sicil kaydını denetleyin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md)

### WITHHOLDING_INVALID

- Başlık: Tevkifat kırılımı geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Tevkifatlı e-Arşiv faturasındaki tevkifat kırılımı eksik ya da birden çok bloğa dağılmış; rapor üretilemez.
- Ne yapmalı: Tevkifat kırılımını gövdedeki `reason` alanında yazan açıklamaya göre düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### WITHHOLDING_MISSING

- Başlık: Tevkifat kırılımı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Tevkifatlı tipteki e-Arşiv faturasında vergi koduyla tevkifat satırı yok; rapor üretilemez.
- Ne yapmalı: Faturaya tevkifat kırılımını vergi koduyla ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### YTB_INFO_INVALID

- Başlık: YTB bilgisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: YTB tipli faturadaki YTB numarası 6 haneli değil ya da YTB tarihi takvimde geçerli bir YYYY-AA-GG tarihi değil.
- Ne yapmalı: YTB numarasını ve tarihini düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### YTB_INFO_MISSING

- Başlık: YTB bilgisi eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: YTB tipli faturada YTB numarası ve tarihi (`cac:ContractDocumentReference`) yok.
- Ne yapmalı: Faturaya YTB numarasını ve tarihini ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### REPORT_BATCH_NOT_FOUND

- Başlık: Rapor paketi bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: İstenen rapor paketi bu firmada yok ya da başka bir firmaya ait.
- Ne yapmalı: Paket kimliğini rapor paketi listesinden alın.
- Dönen uçlar: [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md)

### REPORT_NOT_FOUND

- Başlık: Belge henüz bir rapora girmedi
- HTTP: 404
- Gövde alanı: `error`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge ne gönderim ne de iptal için bir e-Arşiv rapor paketine bağlı; henüz raporlanmamış belgede bu olağan durumdur.
- Ne yapmalı: Rapor paketi oluşunca isteği yineleyin; belgenin durumunu belge listesinden izleyin.
- Dönen uçlar: [GET /v1/documents/{id}/report](../api/documents/report.md)

### REPORT_RUN_IN_PROGRESS

- Başlık: Rapor koşumu zaten sürüyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Firmanın bir e-Arşiv rapor koşumu zaten çalıştığı için yeni koşum başlatılmadı.
- Ne yapmalı: Süren koşumun bitmesini bekleyin; ilerlemeyi rapor paketi listesinden izleyin ve gerekirse sonra yineleyin.
- Dönen uçlar: [POST /v1/earsiv/report-runs](../api/documents/earsiv-report-run.md)

### REPORT_TOO_LARGE_FOR_HTML

- Başlık: Rapor görüntülenemeyecek kadar büyük
- HTTP: 413
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Rapor XML'i görünüm sınırını (5 MB) aştığı için HTML ya da PDF görünümü üretilmedi.
- Ne yapmalı: Raporu XML olarak indirin.
- Dönen uçlar: [GET /v1/earsiv/report-batches/{id}/export](../api/documents/earsiv-batch-export.md)

### CANCEL_AMOUNT_UNRESOLVED

- Başlık: İptal tutarı çözülemedi
- HTTP: 422
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Raporla bildirilecek iptal için belgenin kayıtlı tutarı okunamadı; iptal başlatılmadı ve belge durumu değişmedi.
- Ne yapmalı: Destekle iletişime geçin; belge kaydının onarılması gerekir.
- Dönen uçlar: [POST /v1/documents/{id}/cancel](../api/documents/cancel.md)

### REPORT_GENERATE_FAILED

- Başlık: Rapor paketi üretilemedi
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun)
- Ne oldu: Rapor koşumu başladı, ancak en az bir rapor paketi üretilemedi; üretilemeyen paket iletime verilmedi.
- Ne yapmalı: Kısa bir süre bekleyip koşumu yineleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/earsiv/report-runs](../api/documents/earsiv-report-run.md)
