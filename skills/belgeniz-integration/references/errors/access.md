# Hatalar — Erişim

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### MAIN_USER_ONLY

- Başlık: Yalnız bütün şubelere erişen çağırana açık
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: İşlem firmanın bütün şubelerinin verisini okuduğu için yalnız ana kullanıcıya ya da bütün şubelere erişen anahtara açık; isteği yapan yalnız bazı şubelere erişebiliyor.
- Ne yapmalı: İsteği bütün şubelere erişen bir API anahtarıyla yineleyin.
- Dönen uçlar: [GET /v1/routing-rules/suggestions](../api/branches/routing-suggestions.md)

### ACCESS_SUSPENDED

- Başlık: Firmanın erişimi askıya alındı
- HTTP: 423
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın hesabı askıda olduğu için istek işlenmedi.
- Ne yapmalı: Askının nedenini öğrenmek ve kaldırmak için portaldan ya da destekten bilgi alın.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))
