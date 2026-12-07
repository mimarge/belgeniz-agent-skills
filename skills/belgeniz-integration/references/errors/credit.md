# Hatalar — Kontör

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### CREDIT_LOCKED

- Başlık: Kontör kilidi
- HTTP: 423
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın kontör hesabı kilitli olduğu için API anahtarıyla yapılan istekler reddediliyor.
- Ne yapmalı: Portaldan kontör durumunu düzeltin; kilit kalkınca isteği yineleyin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### CREDIT_STATE_UNAVAILABLE

- Başlık: Kontör durumu geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Firmanın kontör durumu geçici olarak okunamadığı için istek işlenmedi.
- Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))
