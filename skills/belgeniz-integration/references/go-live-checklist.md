# Canlıya geçiş listesi

Test ortamındaki doğrulama merdiveni ([testing-sandbox.md](testing-sandbox.md)) tamamen geçtikten sonra, canlıya ilk
istekten önce bu dosyayı oku. Maddeleri sırayla işaretle. İşaretlenmemiş madde varsa geliştiriciye söyle ve canlıya
geçme.

## Ortam ve ortam durumu

- [ ] Canlı ortam açık mı denetle. Canlı OpenAPI tanımında (`https://docs.belgeniz.com/openapi/live.json`) `info["x-environment-status"]`
  değeri `available` olmalı. `coming-soon` ise canlı henüz açık değildir; dur ve geliştiriciye bildir. Kaynak:
  [Test ve canlı ortam](guide-docs-test-and-live.md).
- [ ] Canlı taban adres `https://api.belgeniz.com` yalnız yapılandırmada: `BELGENIZ_API_URL`. Kodda adres yok.
- [ ] Kodda test adresi kalıntısı yok. Kaynak ağacında `api-sandbox.belgeniz.com` ara; yapılandırma örnekleri ve
  testler dışında çıkan her yeri geliştiriciye göster.
- [ ] Firma canlı ortamda ayrıca kayıtlı ve e-belge aktivasyonu canlıda yapılmış. Testteki kayıt canlıya taşınmaz
  ([Test ortamına başlangıç](guide-docs-onboarding.md)). Bunu geliştiriciye sor; ajan portal işini yapmaz.

## "Yalnız testte" uyarısı

- [ ] Entegrasyonun çağırdığı her ucu listele (yöntem + yol).
- [ ] Her ucu [api-index.md](api-index.md)'de bul ve "Ortam" sütununu oku.
- [ ] "Yalnız testte" yazan her uç canlıda yoktur. Bu uçları geliştiriciye **UYARI** olarak listele ve canlıya geçişi
  durdur. Geliştirici ucu kaldırana ya da uç canlıya gelene dek devam etme.
- [ ] Ucun kendi dosyasındaki "Ortam durumu" bölümü de aynı sonucu vermeli.

## Canlı anahtar ve en az izin

- [ ] Canlı anahtarı geliştirici canlı portalda oluşturur; ajan oluşturamaz (anahtar oluşturmak API anahtarıyla
  yapılamaz). Kaynak: [Kimlik doğrulama ve anahtarlar](guide-docs-authentication.md).
- [ ] Canlı anahtar yalnız `BELGENIZ_API_KEY` ortam değişkeninde ya da gizli bilgi kasasında. Kodda, depoda, sohbette
  ve günlükte yok.
- [ ] İzin listesini kullanılan uçlardan yeniden çıkar: her uç için [api-index.md](api-index.md) "İzin" sütunu,
  ayrıntı [permissions.md](permissions.md). Listeyi geliştiriciye ver; fazladan izin isteme.
- [ ] Şube kapsamı plandaki kadar. Webhook yönetimi gerekiyorsa anahtar "Bütün şubeler" kapsamlı olmalı.
- [ ] Son geçerlilik tarihi ve yenileme planı geliştiriciyle konuşuldu. 90 gün kullanılmayan anahtar kapanır.
- [ ] Canlıya ilk istekten önce [GET /v1/auth/whoami](api/identity/whoami.md) ile izinleri ve şubeleri doğrula
  (onay kuralı aşağıda).

## Mükerrer koruması

- [ ] ETTN (`uuid`) istemcide üretiliyor ve gönderimden ÖNCE kalıcı kaydediliyor.
- [ ] Yeniden deneme aynı ETTN ve aynı gövdeyle yapılıyor; `replayed: true` başarı sayılıyor.
- [ ] `DUPLICATE_UUID` (409) yeni belge sayılmıyor; belgenin durumu ETTN ile okunuyor
  ([errors/duplicate.md](errors/duplicate.md)).

## Webhook

- [ ] Canlı abonelik canlı anahtarla [POST /v1/webhooks](api/webhooks/create.md) üzerinden açıldı. Testteki abonelik
  canlıya taşınmaz.
- [ ] Canlı `whsec_` sırrı yalnız yanıtta bir kez gelir. `BELGENIZ_WEBHOOK_SECRET` olarak gizli değer gibi saklandı;
  test sırrı canlıda kullanılmıyor.
- [ ] İmza doğrulama açık ve kapatılamıyor: ham gövde, zaman toleransı, sabit zamanlı karşılaştırma, iki `v1`.
  Kaynak: [Webhook'lar](guide-webhooks-overview.md).
- [ ] Tekrar ayıklama zarftaki `id` ile çalışıyor; `x-webhook-id` ile değil.
- [ ] Canlı hedef adres `https`, port 443 ya da 8443.
- [ ] [POST /v1/webhooks/{id}/test](api/webhooks/test.md) ile canlı abonelik denendi (onayla; aşağıya bak).

## Günlük maskeleme

- [ ] `Authorization` başlığı günlükte maskeleniyor.
- [ ] `whsec_` sırrı ve `x-webhook-signature` değeri günlüğe yazılmıyor.
- [ ] Hata günlüğü istek gövdesini yazıyorsa kişisel veri (VKN/TCKN, ad, adres) için geliştiriciyle kural belirlendi.

## İzleme

- [ ] Başarısız gönderim için uyarı var: `document.send_failed` olayı ya da durum yoklamasında başarısız durum
  ([events/konu-belgeler.md](events/konu-belgeler.md)).
- [ ] Webhook teslim hatası için uyarı var: aboneliğin `status` değeri `unhealthy` olunca
  ([GET /v1/webhooks/{id}](api/webhooks/get.md)) ve teslim günlüğünde başarısız kayıtlar
  ([GET /v1/webhooks/{id}/deliveries](api/webhooks/deliveries.md)). `unhealthy` teslimi durdurmaz; yalnız erken
  uyarıdır.
- [ ] `yes` sınıfı hatalar üstel beklemeyle yeniden deneniyor, `Retry-After` varsa ona uyuluyor
  ([errors-index.md](errors-index.md)).

## İlk canlı istek

- [ ] Canlıya ilk isteği önce geliştiriciye göster: yöntem, yol, gövde, hedef adres. Geliştiricinin **açık onayı**
  olmadan gönderme.
- [ ] İlk istek okuma isteği olsun: [GET /v1/auth/whoami](api/identity/whoami.md).
- [ ] Geri alınamaz işler her seferinde ayrı onaya tabidir: belge gönderimi
  ([POST /v1/documents](api/documents/send.md)), gelen belgeye yanıt
  ([POST /v1/documents/{id}/accept](api/documents/accept.md),
  [POST /v1/documents/{id}/reject](api/documents/reject.md)), iptal
  ([POST /v1/documents/{id}/cancel](api/documents/cancel.md)) ve e-posta ile paylaşım. Bir onay bir sonraki işe
  geçmez.
- [ ] Canlıda düzenlenen belge gerçektir. İlk canlı belgenin alıcısını ve tutarını geliştirici seçer.
