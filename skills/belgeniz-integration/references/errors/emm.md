# Hatalar — e-MM

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### EMM_MUSTAHSIL_INVALID

- Başlık: Müstahsil bilgisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Müstahsil makbuzunda müstahsilin kimliği eksik ya da geçersiz, 11 haneli TCKN'li gerçek kişi değil ya da adı soyadı eksik.
- Ne yapmalı: Müstahsili 11 haneli TCKN, ad ve soyadıyla gerçek kişi olarak yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_NET_GECERSIZ

- Başlık: Makbuzun ödenecek tutarı geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzun ödenecek tutarı (`PayableAmount`) sıfırdan büyük değil.
- Ne yapmalı: Ödenecek tutarı sıfırdan büyük olacak biçimde düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_SAAT_MISSING

- Başlık: Düzenleme saati eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Müstahsil makbuzunda düzenleme saati (`cbc:IssueTime`) yok; e-Arşiv raporunda bu saat zorunludur.
- Ne yapmalı: Makbuza düzenleme saatini ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_STOPAJ_INVALID

- Başlık: Vergi kırılımı geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzun vergi kırılımında kodsuz, tutarı okunamayan, raporun taşımadığı ya da birden çok oranlı bir satır var.
- Ne yapmalı: Vergi kırılımını yalnız desteklenen vergi kodlarıyla ve kod başına tek oranla yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_STOPAJ_MISSING

- Başlık: Vergi kırılımı eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Makbuzda e-Arşiv raporunun gerektirdiği vergi (stopaj) kırılımı yok.
- Ne yapmalı: Makbuza vergi kırılımını ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_TYPECODE_INVALID

- Başlık: Makbuz tip kodu geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Müstahsil makbuzunun `cbc:CreditNoteTypeCode` değeri beklenen değer değil.
- Ne yapmalı: Tip kodunu MUSTAHSILMAKBUZ olarak yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### EMM_TYPECODE_MISSING

- Başlık: Makbuz tip kodu eksik
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Müstahsil makbuzunda `cbc:CreditNoteTypeCode` yok.
- Ne yapmalı: Tip kodunu MUSTAHSILMAKBUZ olarak ekleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)
