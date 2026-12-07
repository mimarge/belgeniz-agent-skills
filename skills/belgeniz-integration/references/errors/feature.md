# Hatalar — Özellik

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### FEATURE_DISABLED

- Başlık: Özellik firmada kapalı
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu uç firmada açık olmayan bir özelliğe bağlı; gerekli özellik gövdedeki `feature` alanında yazar.
- Ne yapmalı: Özelliği firmanızın paketinde açtırın, ardından isteği yineleyin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))

### PLAN_LIMIT_REACHED

- Başlık: Plan sınırına ulaşıldı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın planındaki sınır doldu; yeni kayıt açılmadı. Gövdedeki `key` sınırın türünü, `limit` en çok sayıyı yazar.
- Ne yapmalı: Kullanılmayan kayıtları kaldırın ya da planınızı veya paketinizi yükseltip isteği yineleyin.
- Dönen uçlar: [POST /v1/branches](../api/branches/create.md)

### FEATURE_STATE_UNAVAILABLE

- Başlık: Özellik durumu geçici olarak okunamadı
- HTTP: 503
- Gövde alanı: `errorCode`
- Yeniden deneme: Evet (üstel bekleme; `Retry-After` varsa ona uyun); `Retry-After` başlığı döner
- Ne oldu: Firmanın özellik durumu geçici olarak okunamadığı için istek işlenmedi.
- Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- Dönen uçlar: Her uç (ortak hata; erişim zinciri: [errors-index.md](../errors-index.md))
