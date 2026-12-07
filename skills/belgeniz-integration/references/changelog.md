# Değişiklik günlüğü

API ve belgelerdeki değişiklikler, en yeni üstte.

## 2026-12-03 — Gönderim v2

Ortam: Test · Etiketler: Kırıcı değişiklik

JSON ile belge gönderiminde tür, kanal ve gönderici artık sunucuda çözülür. Ayrıntı: [JSON ile belge gönderme](guide-docs-json-documents.md).

- Kırıcı: `liability` alanı kaldırıldı. Gönderirseniz `400 PARAM_REMOVED` alırsınız; alanı silin.
- Kırıcı: `documentType` yeni sözlükle verilir: `FATURA`, `IRSALIYE`, `SMM`, `MM` (isteğe bağlı). `POST /v1/documents` eski adları (`EFATURA`, `EARSIV`, …) `400 DOCUMENT_TYPE_INVALID` ile reddeder; taslak uçları geçiş süresince kabul eder.
- Kanal sunucuda: fatura, alıcı GİB e-Fatura sicilinde kayıtlı ve açıksa e-Fatura'dan, değilse `EARSIVFATURA` profiliyle e-Arşiv'den gider.
- Yeni mükellefiyet ucu: göndermeden önce alıcının hangi kanaldan alacağını görürsünüz.
- `202` yanıtında `resolved`: çözülen `documentType`, `profile`, `channel`, `channelSource` ve açıklayıcı `notes`.
- Yeni üst düzey etiket alanları: `senderAlias`, `receiverAlias` (doğrudan gönderim ve taslak).
- Gönderici isteğe bağlı ve kısmi verilebilir; eksik alanlar firma ve şube bilgilerinizden tamamlanır, VKN/TCKN her zaman anahtarın firmasından gelir.
- Seri ve şablon çözülen kanala göre seçilir; kanalda kullanımda seri yoksa `409 NO_DEFAULT_SERIES`.

## 2026-12-03 — Geliştirici belgeleri test ortamında

Ortam: Test · Etiketler: Yeni

Belgeniz geliştirici belgeleri test ortamı için yayında.

- Belgeler: başlarken, kimlik doğrulama, webhook ve gelen belgeler makaleleri.
- API Dokümanları: her uç için OpenAPI belgesinden üretilen sayfa (parametreler, gövde alanları, istek ve yanıt örnekleri).
- Hata kataloğu: ortak hatalar ve bütün hata kodları, her kod için ne yapmanız gerektiği.
- Ajan dosyaları: `llms.txt`, `llms-full.txt`, sayfa başına `.md` kopyaları ve OpenAPI belgeleri (test ve canlı).
