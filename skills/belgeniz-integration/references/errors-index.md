# Hatalar

Kod `errorCode` ya da `error` alanındadır. İstek gövdesi ayrıştırılamadan reddedilen birkaç kodda (ör. gövde çok büyük) gövde `{ statusCode, code, error, message, errorCode }` biçimindedir: kod `code` ve `errorCode`'da, `error` HTTP durum adıdır. Kod başına alan her girdinin 'Gövde alanı' satırında.
Her kodun ayrıntısı (HTTP durumu, ne oldu, ne yapmalı, yeniden deneme, dönen uçlar) kategori dosyasındadır.

## Ortak hatalar

Her uçta, istek uca ulaşmadan dönebilir; erişim zinciri sırasıyla.

1. `UNAUTHENTICATED` (HTTP 401) — Kimlik doğrulanamadı. [errors/auth.md](errors/auth.md)
2. `APIKEY_NO_BRANCH` (HTTP 403) — Anahtar hiçbir şubeye bağlı değil. [errors/branch.md](errors/branch.md)
3. `INVALID_BRANCH` (HTTP 400) — Şube kimliği geçersiz. [errors/branch.md](errors/branch.md)
4. `BRANCH_FORBIDDEN` (HTTP 403) — Anahtarın bu şubeye yetkisi yok. [errors/branch.md](errors/branch.md)
5. `FORBIDDEN` (HTTP 403) — Bu işlem için izin yok. [errors/permission.md](errors/permission.md)
6. `CONTEXT_UNAVAILABLE` (HTTP 503) — İstek bağlamı geçici olarak okunamadı. [errors/availability.md](errors/availability.md)
7. `ACCESS_SUSPENDED` (HTTP 423) — Firmanın erişimi askıya alındı. [errors/access.md](errors/access.md)
8. `CREDIT_STATE_UNAVAILABLE` (HTTP 503) — Kontör durumu geçici olarak okunamadı. [errors/credit.md](errors/credit.md)
9. `CREDIT_LOCKED` (HTTP 423) — Kontör kilidi. [errors/credit.md](errors/credit.md)
10. `FEATURE_STATE_UNAVAILABLE` (HTTP 503) — Özellik durumu geçici olarak okunamadı. [errors/feature.md](errors/feature.md)
11. `FEATURE_DISABLED` (HTTP 403) — Özellik firmada kapalı. [errors/feature.md](errors/feature.md)

## Yeniden deneme sınıfları

| Sınıf | Anlam | Kod sayısı |
| --- | --- | --- |
| `yes` | Evet (üstel bekleme; `Retry-After` varsa ona uyun) | 32 |
| `after-fix` | Düzelttikten sonra: aynı isteği değiştirmeden tekrarlamayın | 290 |
| `no` | Hayır | 98 |

## Kategoriler

| Kategori | Kod sayısı | Dosya |
| --- | --- | --- |
| Kimlik | 2 | [errors/auth.md](errors/auth.md) |
| Şube | 18 | [errors/branch.md](errors/branch.md) |
| İzin | 10 | [errors/permission.md](errors/permission.md) |
| Erişim | 2 | [errors/access.md](errors/access.md) |
| Kontör | 2 | [errors/credit.md](errors/credit.md) |
| Özellik | 3 | [errors/feature.md](errors/feature.md) |
| İstek | 143 | [errors/request.md](errors/request.md) |
| Belge | 23 | [errors/document.md](errors/document.md) |
| Ticari yanıt | 26 | [errors/reply.md](errors/reply.md) |
| Taslak | 20 | [errors/draft.md](errors/draft.md) |
| Numaralama | 20 | [errors/numbering.md](errors/numbering.md) |
| Şablon | 10 | [errors/template.md](errors/template.md) |
| Taraf ve sicil | 36 | [errors/party.md](errors/party.md) |
| GİB | 7 | [errors/gib.md](errors/gib.md) |
| e-Arşiv | 17 | [errors/earsiv.md](errors/earsiv.md) |
| e-MM | 7 | [errors/emm.md](errors/emm.md) |
| e-SMM | 10 | [errors/esmm.md](errors/esmm.md) |
| Mükerrer ve çakışma | 17 | [errors/duplicate.md](errors/duplicate.md) |
| Hizmet durumu | 33 | [errors/availability.md](errors/availability.md) |
| Webhook | 14 | [errors/webhook.md](errors/webhook.md) |
