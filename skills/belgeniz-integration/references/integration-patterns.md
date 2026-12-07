# Entegrasyon kalıpları

Bu dosyayı UYGULA adımında, istemciyi yazdıktan sonra akışları kurarken okuyun. Her kalıp aynı düzendedir: ne zaman,
adımlar, ilgili uçlar ve olaylar, tuzaklar. Uç ayrıntısı (alan, gövde, hata listesi) burada yoktur; her zaman bağlı
`api/...` dosyasını açın. Hata kodlarının anlamı ve yeniden deneme sınıfı [errors-index.md](errors-index.md) ve
`errors/` dosyalarındadır.

## 1. Outbox ve ETTN

**Ne zaman:** Her belge gönderiminde. Ağ kopması, zaman aşımı ya da süreç çökmesi sonrası mükerrer belge oluşmasını
önler.

**Adımlar**

1. Belgeyi göndermeden önce ETTN'i (`uuid`) istemcide üretin.
2. ETTN'i ve gönderilecek gövdeyi kendi veritabanınıza kalıcı olarak yazın (outbox kaydı). İstek bu kayıttan çıkar.
3. [`POST /v1/documents`](api/documents/send.md) çağırın. `202` gelince kaydı "kabul edildi" yapın ve yanıttaki
   `ettn` değerini saklayın.
4. Yanıt alamadıysanız (zaman aşımı, ağ hatası, yeniden denenebilir hata) aynı ETTN ve aynı gövdeyle, aynı şubeye
   yeniden deneyin. Gövdeyi yeniden üretmeyin; outbox'taki baytları gönderin.
5. Yeniden denemede `202` ve `"replayed": true` gelirse belge zaten alınmıştır; yeni belge oluşmamıştır. Kaydı
   "kabul edildi" yapın.
6. Durumu izlemeye geçin (kalıp 2).

**Yanıt sınıfları**

| Yanıt | Anlamı | Ne yapmalı |
| --- | --- | --- |
| `202` | Belge alındı | Kaydı kapatın, durumu izleyin |
| `202` + `"replayed": true` | Aynı şubede aynı ETTN ve aynı gövde: yan etkisiz tekrar | Kaydı kapatın |
| `409` `DUPLICATE_UUID` | ETTN farklı gövdeyle ya da başka şubede kayıtlı | Yeniden denemeyin; belgeyi ETTN ile okuyun |
| `409` `ETTN_RETIRED`, `ETTN_TYPE_CHANGED` | ETTN bu belge için kullanılamaz | Yeni ETTN ile yeni kayıt |
| `409` `DUPLICATE_DOCNO` | Numara kullanılmış | Numarayı düzeltin ya da numarasız gönderin |
| `400` (ör. `DOCUMENT_INVALID`) | İstek hatalı | Düzeltin; düzeltilen gövde yeni bir gönderimdir |
| `429`, `503` | Geçici | Aynı ETTN ve gövdeyle bekleyip yineleyin (kalıp 9) |

Yeniden deneme sınıfları [errors-index.md](errors-index.md)'de üçtür: `yes` (bekleyip aynısını yineleyin),
`after-fix` (düzeltmeden aynı isteği yinelemeyin), `no` (yinelemeyin). Her kodun sınıfı kendi `errors/` dosyasındaki
"Yeniden deneme" satırındadır. Gönderimde `yes` sınıfındaki başlıca kodlar: `SERVICE_BUSY`, `CONTEXT_UNAVAILABLE`,
`GIB_USERLIST_UNAVAILABLE`, `NUMBERING_UNAVAILABLE`, `SERIES_UNAVAILABLE`.

**İlgili uçlar ve olaylar:** [`POST /v1/documents`](api/documents/send.md),
[`GET /v1/documents/{ettn}`](api/documents/get.md), [guide-docs-json-documents.md](guide-docs-json-documents.md),
[guide-docs-errors.md](guide-docs-errors.md), [errors/duplicate.md](errors/duplicate.md).

**Tuzaklar**

- `Idempotency-Key` başlığı bu uçta yok sayılır. Tekilliği yalnız ETTN ve gövde sağlar.
- Tekrar denetimi isteğin çözülen şubesinde yapılır. Yeniden denemede şube seçimini (`X-Branch`, `branchId`) değiştirmeyin:
  ETTN başka şubede kayıtlıysa aynı gövde de `409 DUPLICATE_UUID` alır.
- Gövdede tek bir alanı değiştirip "yeniden deneme" yaparsanız `409 DUPLICATE_UUID` alırsınız. Değişen içerik yeni
  belgedir ve yeni ETTN ister.
- Önceki gönderimi başarısız olmuş ETTN mükerrer sayılmaz. Belge numarası denetimi ise yalnız doğrulamada reddedilmiş
  kaydı muaf tutar; numaralı belgede `DUPLICATE_DOCNO` gelebilir.
- Yanıttaki `ettn` küçük harfe çevrilmiştir. Karşılaştırmayı harf duyarsız yapın.
- Portaldan indirilen örnek JSON'da `uuid` vardır; her yeni belgede yeni UUID üretin.

## 2. Durum izleme

**Ne zaman:** Gönderilen belgenin sonucunu ve gelen belgeleri öğrenmek için.

**Adımlar**

1. Birincil yol webhook'tur. [`POST /v1/webhooks`](api/webhooks/create.md) ile abone olun. Giden belge için
   `document.status_changed`, `document.delivered`, `document.send_failed`; gelen belge için `document.received`;
   yanıt için `document.reply_changed` tipik seçimlerdir. Tam liste: [events-index.md](events-index.md).
2. Webhook işleyicisi imzayı doğrular, olayı zarf `id`'siyle ayıklar ve işi kuyruğa atıp hemen `2xx` döner.
3. Uzlaştırma için ikincil yol yoklamadır: açık kalan kayıtları [`GET /v1/documents/{ettn}`](api/documents/get.md)
   ya da [`GET /v1/documents`](api/documents/list.md) ile okuyun. Belge şu sıklığı koyar: aynı belgeyi en sık
   15 dakikada bir sorgulayın; liste ucuyla toplu uzlaştırmayı da 15 dakikadan sık çalıştırmayın.
4. Kaçan teslimleri [`GET /v1/webhooks/{id}/deliveries`](api/webhooks/deliveries.md) ile bulun ve
   [`POST /v1/webhooks/{id}/deliveries/{runId}/redeliver`](api/webhooks/redeliver.md) ile yeniden isteyin.

**Durum değerleri.** Giden belgenin durumları, anlamları, hangi durumdan hangisine geçilebileceği ve her geçişin olayı
[JSON ile belge gönderme](guide-docs-json-documents.md#gonderimden-sonra-belge-durumu) sayfasındaki "Gönderimden sonra
belge durumu" tablolarındadır. Tabloyu koda elle kopyalamayın; oradan okuyun. Kararlar:

- Son durumlar REPORTED, FAILED ve CANCELLED'dır. DELIVERED pratikte sondur; nadir geri dönüşü geçiş tablosundadır.
- Tanımadığınız bir değeri son durum saymayın; kaydı açık tutun.
- Durum değişimi olayı önceki ve yeni durumu `from` ve `to` alanlarında verir.
- Belge listesindeki durum nesnesi ayrıca üç değerli bir özet taşır: `pending`, `successful`, `failed`
  ([`GET /v1/documents`](api/documents/list.md)). İş kararını bu özete dayandırın; ayrıntılı değeri kullanıcıya
  gösterin.

**İlgili uçlar ve olaylar:** [guide-webhooks-overview.md](guide-webhooks-overview.md),
[events/konu-belgeler.md](events/konu-belgeler.md), [`GET /v1/webhooks/events`](api/webhooks/events.md).

**Tuzaklar**

- Ara durumların sırasını kendiniz varsaymayın; izinli geçişler yukarıdaki geçiş tablosundadır.
- Yoklamayı ana yol yapmayın: ana yol webhook'tur. Ek yoklamada aynı belgeyi en sık 15 dakikada bir, liste ucuyla toplu
  uzlaştırmayı 15 dakikadan seyrek çalıştırın. Belge listesi okumalarının firma başına dakikalık kotası da vardır
  (`429 RATE_LIMITED`).
- Sıra garanti değildir. Olayları zarftaki `createdAt` ile değerlendirin; bu değer yeniden denemede ve yeniden
  göndermede değişmez. Aynı belge için işlediğiniz son olaydan daha eski `createdAt` taşıyan olayı eski sayın ve yeni
  durumu onunla ezmeyin. `version` zarf biçiminin sürümüdür; sıralama için kullanmayın. Kural:
  [guide-webhooks-overview.md](guide-webhooks-overview.md) "Teslim sırası".
- Webhook abonesi olacak anahtar bütün şubelerde geçerli olmalı (`APIKEY_ALL_BRANCHES_REQUIRED`).

## 3. Taslak akışı ve iyimser kilit

**Ne zaman:** Belge adım adım doldurulacaksa ya da portaldaki kullanıcılarla birlikte düzenlenecekse. Belge tek
seferde hazırsa taslağa gerek yok; kalıp 1'i kullanın.

**Adımlar**

1. ETTN'i (belge gövdesindeki `uuid` alanı) istemcide üretip kaydedin ve [`POST /v1/edocuments/drafts`](api/drafts/create.md) ile
   taslağı bu ETTN'le açın (verilmezse sunucu üretir; o zaman mükerrer korumasını kendi tarafınızda kurmanız
   zorlaşır). Yanıttaki `id`, `uuid` ve `version` değerlerini saklayın; `uuid` taslak boyunca değişmez.
2. [`PATCH /v1/edocuments/drafts/{id}`](api/drafts/update.md) ile güncelleyin ve son bildiğiniz `version`'ı verin.
   Her başarılı güncelleme `version`'ı bir artırır; yeni değeri saklayın.
3. `409 DRAFT_VERSION_CONFLICT` gelirse taslağı [`GET /v1/edocuments/drafts/{id}`](api/drafts/get.md) ile yeniden
   okuyun, değişiklikleri birleştirin ve yanıttaki `currentVersion` ile tekrar deneyin.
4. Göndermeden önce geliştiriciye ya da kullanıcıya ne gönderileceğini gösterin
   ([`GET /v1/edocuments/drafts/{id}/preview`](api/drafts/preview.md)).
5. [`POST /v1/edocuments/drafts/{id}/send`](api/drafts/send.md) ile gönderin; gövdede yalnız `version` bulunur.

**Gönderim yanıtları**

| Yanıt | Ne yapmalı |
| --- | --- |
| `202`, `converted: true` | Belge gönderildi; ETTN ile izleyin |
| `202`, `converted: false` | Aynı çağrıyı tekrarlayın; ikinci belge oluşmaz |
| `200`, `alreadySent: true` | Taslak daha önce gönderilmiş; kaydı kapatın |
| `409 DRAFT_CHANGED` | Gönderimdeki `version` güncel değil; taslağı yeniden okuyup güncel sürümle gönderin |
| `409 LOCKED` | Taslak kilitli; kilit açılınca gönderimi tekrarlayın |
| `422 DRAFT_NOT_SENDABLE`, `422 DRAFT_BODY_UNBUILDABLE` | `issues` listesini kullanıcıya gösterin, düzeltin |

**İlgili uçlar ve olaylar:** [guide-docs-drafts.md](guide-docs-drafts.md), [errors/draft.md](errors/draft.md),
`draft.converted`, `draft.lock_changed` ([events/konu-taslaklar.md](events/konu-taslaklar.md)).

**Tuzaklar**

- Sürüm çakışmasının kodu uca göre değişir: güncellemede ([`PATCH /v1/edocuments/drafts/{id}`](api/drafts/update.md)) `409 DRAFT_VERSION_CONFLICT`, gönderimde
  `409 DRAFT_CHANGED`.
- Kilitli taslak düzenlenemez, gönderilemez ve silinemez: `409 LOCKED`. Beklemek izin istemez. Kilidi açmak ise
  `draft:lock` izni ister; bu izni taşıyan herkes açabilir, kilidi koyanın açması gerekmez. Kilidi kendiniz açmadan
  önce geliştiriciye sorun.
- `document` verilen güncelleme içeriği bütünüyle değiştirir; alan alan birleştirmez. Önce okuyup tam belgeyi yazın.
- Taslakta seri alanının adı `seriePrefix`'tir, doğrudan gönderimdeki `seriesPrefix` değil.
- Gönderilmiş taslak düzenlenemez: `409 DRAFT_NOT_OPEN`.
- Taslak, başka şubedeyse `409 DRAFT_OTHER_BRANCH` döner; yanıttaki şube kimliğiyle yineleyin.
- Kanal ve son profil taslak kaydında değil, gönderimde çözülür. Gönderimde `409 NO_DEFAULT_SERIES` gelebilir.
- `202`'den önce oluşan hatada taslak açık kalır; düzeltip tekrar gönderebilirsiniz.

## 4. Gelen belge ve yanıt

**Ne zaman:** Size gelen ticari faturayı kabul ya da ret edecekseniz.

**Adımlar**

1. Gelen belgeyi `document.received` olayından ya da [`GET /v1/documents`](api/documents/list.md) ile öğrenin.
2. Belgenin yanıtlanabilir olduğunu denetleyin (aşağıdaki koşullar).
3. Kararı kullanıcıya gösterin ve onay alın. Yanıt geri alınamaz bir iştir. Kullanıcı "kabul edin" dese de hangi
   belgeye (numara, gönderen, tutar) hangi yanıtı vereceğinizi gösterip açık onayını bekleyin; yanıtı aynı adımda
   göndermeyin.
4. Kabul için [`POST /v1/documents/{id}/accept`](api/documents/accept.md), ret için
   [`POST /v1/documents/{id}/reject`](api/documents/reject.md) çağırın.
5. `202` yanıtın kuyruğa alındığını gösterir. Sonucu `document.reply_changed` olayından ya da belgenin yanıt
   durumundan izleyin.
6. Gönderilmemiş bir yanıtı geri çekmek için [`POST /v1/documents/{id}/reply-cancel`](api/documents/reply-cancel.md)
   kullanın. `202` "iptal istendi" demektir, garanti değildir.

**Koşullar ve kodlar**

| Koşul | Aksi halde |
| --- | --- |
| Belge size gelen bir TICARIFATURA | `409 NOT_COMMERCIAL` |
| Belge iade grubundan değil | `409 RETURN_INVOICE_NOT_REPLYABLE` |
| Belge GİB'de tamamlanmış | `409 DOCUMENT_NOT_SETTLED` (biraz sonra yineleyin) |
| Daha önce yanıt verilmemiş | `409 ALREADY_REPLIED`, `409 REPLY_IN_PROGRESS` |
| Süre dolmamış | `409 REPLY_WINDOW_EXPIRED` |
| Ret gerekçesi dolu | `400 EMPTY_REJECT_REASON` |

**Süre sınırı.** Yanıt süresi 8 gündür (TTK md. 21). Süre zarfın servise ulaştığı gün başlar, sekizinci günün sonunda
İstanbul saatiyle 23:59:59'da biter. Olaydaki yanıt son günü alanını kullanıcıya gösterin.

**Gerekçe.** Kabulde `reason` gönderilmez. Retde `reason` zorunludur ve metin olmalıdır.

**İlgili uçlar ve olaylar:** [guide-docs-incoming-documents.md](guide-docs-incoming-documents.md),
[errors/reply.md](errors/reply.md), `document.received`, `document.reply_changed`. İzin: `invoice:reply`; bu izin
şube kapsamlıdır ve `invoice:view_in` iznini gerektirir.

**Tuzaklar**

- İlk yanıt geçerlidir; yanıt değiştirilemez.
- e-İrsaliye yanıtı ayrı uçlardır ([`POST /v1/documents/{id}/receipt-reply`](api/documents/receipt-reply.md)); ayrıntı
  uç dosyasındadır.

## 5. Çok şube

**Ne zaman:** Firmanın birden çok şubesi varsa ya da anahtar birden çok şubeye bağlıysa.

**Adımlar**

1. Anahtarın şubelerini [`GET /v1/auth/whoami`](api/identity/whoami.md) ve
   [`GET /v1/branches`](api/branches/list.md) ile öğrenin.
2. Her isteğin hangi şubede çalışacağını açıkça seçin.
3. Belge gönderiminde şube önceliği: gövdedeki `branchId` > `alias` > `X-Branch` başlığı > anahtarın varsayılan
   şubesi > anahtarın tek şubesi. Hiçbiri yoksa `400 BRANCH_REQUIRED`.
4. Tek belge okumada öncelik: sorgudaki `branchId` > `X-Branch` > varsayılan şube > tek şube
   ([`GET /v1/documents/{ettn}`](api/documents/get.md)).

**Şube hataları**

| Kod | Anlamı |
| --- | --- |
| `INVALID_BRANCH` | `X-Branch` değeri şube kimliği biçiminde değil |
| `BRANCH_FORBIDDEN` | Anahtar bu şubeye yetkili değil |
| `APIKEY_NO_BRANCH` | Anahtarın hiç şubesi yok; şubeli yeni anahtar gerekir |
| `BRANCH_INACTIVE` | Şube pasif |
| `FORBIDDEN` | Gövdedeki `branchId` anahtarın şubesi değil (gönderimde) |

**İlgili uçlar ve olaylar:** [guide-docs-authentication.md](guide-docs-authentication.md),
[errors/branch.md](errors/branch.md), [permissions.md](permissions.md).

**Tuzaklar**

- Belge başka şubedeyse tek belge okuması `404` döner; belge yok sanmayın, şubeyi denetleyin.
- ETTN'i ve şubeyi outbox kaydında birlikte saklayın (kalıp 1).
- Şubeye özel izinler (ör. `invoice:reply`) her şube için ayrı değerlendirilir.

## 6. Seri ve şablon seçimi

**Ne zaman:** Belge numarasının serisini ya da görünüm şablonunu siz seçecekseniz.

**Adımlar**

1. Serileri [`GET /v1/series`](api/series/list.md) ile, şablonları
   [`GET /v1/view-templates/choices`](api/templates/choices.md) ile listeleyin.
2. Numarasız belgede gönderim gövdesine `seriesPrefix`, şablon için `templateId` verin. Vermezseniz kanalın ya da
   şubenin varsayılanı kullanılır.
3. Gönderim yanıtındaki `resolved` nesnesini okuyun: seçilen seri ve şablon, `source` değeriyle (`given` ya da
   `channelDefault`) gelir. Değişiklik varsa `notes` listesi açıklar.

**İlgili uçlar ve olaylar:** [guide-docs-series-and-templates.md](guide-docs-series-and-templates.md),
[errors/numbering.md](errors/numbering.md), [errors/template.md](errors/template.md).

**Tuzaklar**

- Seri kanala bağlıdır. Fatura kanalı (e-Fatura ya da e-Arşiv) alıcının sicilinden gönderimde çözülür; verdiğiniz
  seri o kanala uymazsa kanalın varsayılanı kullanılır. Kanalda kullanımda seri yoksa `409 NO_DEFAULT_SERIES`.
- Numaralı belgede `seriesPrefix` vermeyin: `400 SERIES_PREFIX_NOT_APPLICABLE`.
- Varsayılan şablon yoksa `400 TEMPLATE_NOT_CONFIGURED`. Portalda varsayılan şablonu ayarlatın.
- Alıcının kanalını önceden görmek için [`GET /v1/gib/registry/{identifier}`](api/registry/lookup.md) kullanın.

## 7. Kontör ve hesap durumu hataları

**Ne zaman:** Her istekte. Bu kodlar erişim zincirinde, uca ulaşmadan döner.

**Kodlar ve geliştiriciye gösterilecek ileti**

| Kod | HTTP | Sınıf | Kullanıcıya gösterin |
| --- | --- | --- | --- |
| `CREDIT_LOCKED` | 423 | after-fix | "Kontör hesabı kilitli; portaldan kontör durumunu düzeltin." |
| `ACCESS_SUSPENDED` | 423 | after-fix | "Hesap erişimi askıda; portaldan ya da destekten bilgi alın." |
| `FEATURE_DISABLED` | 403 | after-fix | "Hesapta API özelliği açık değil." |
| `CREDIT_STATE_UNAVAILABLE` | 503 | yes | Göstermeyin; bekleyip yineleyin |
| `CONTEXT_UNAVAILABLE`, `FEATURE_STATE_UNAVAILABLE` | 503 | yes | Göstermeyin; bekleyip yineleyin |

Ayrı bir "bakiye yetersiz" kodu yoktur. Gönderim, hesap kilitlenene dek normal yanıt alır; kilitten sonra her istek
`423 CREDIT_LOCKED` alır. Bakiyenin azaldığını kodla değil, olaylarla (adım 3) öğrenin.

`423 CREDIT_LOCKED` gövdesi kilidin nedenini taşır:

| Alan | Anlamı |
| --- | --- |
| `reason` | Kullanıcıya gösterebileceğiniz Türkçe açıklama |
| `lockReason` | Birincil gerekçe; gerekçe bilinmiyorsa `null` |
| `reasons` | Açık gerekçelerin tamamı (boş olabilir) |
| `partialAccess` | Firmada kısmi erişim açık mı; API anahtarı kısmi erişimden yararlanmaz |

| Gerekçe | Ne oldu | Kilit nasıl kalkar |
| --- | --- | --- |
| `NEGATIVE_BALANCE` | Kontör bitti | Kontör yüklenince kendiliğinden |
| `OVERAGE_CAP` | Aşım sınırına ulaşıldı | Aşım ödenince ya da paket yükseltilince |
| `PAYMENT_OVERDUE` | Abonelik ödemesi gecikti | Ödeme yapılınca |
| `MANUAL` | Erişim elle durduruldu | Bayi ya da destek ekibiyle görüşülünce |

Birden çok gerekçe açıksa `lockReason` şu sırayla seçilir: `MANUAL`, `PAYMENT_OVERDUE`, `OVERAGE_CAP`, `NEGATIVE_BALANCE`.
`423`'ü otomatik yeniden denemeyin; gerekçeyi kullanıcıya gösterin.

**Adımlar**

1. `423` kodlarında gönderimi durdurun, outbox kaydını "beklemede" bırakın ve kullanıcıya iletiyi gösterin.
   Kilit kalkmadan aynı isteği yinelemeyin.
2. Kilidin kalktığını `credit.unlocked` olayıyla öğrenin, sonra bekleyen kayıtları gönderin.
3. Bakiye uyarısı için `credit.balance_low` ve `credit.depleted` olaylarına abone olun.
4. Bakiyeyi göstermek için [`GET /v1/credit/summary`](api/account/credit-summary.md) kullanın.

**İlgili uçlar ve olaylar:** [errors/credit.md](errors/credit.md), [errors/access.md](errors/access.md),
[errors/feature.md](errors/feature.md), [events/konu-kontor.md](events/konu-kontor.md), `credit.locked`.

**Tuzaklar**

- Belgede "bakiye yetersiz" için ayrı bir hata kodu yok. Bakiye bitince hangi kodun döneceğini geliştiriciye sorun;
  tahmin etmeyin.
- `423` yanıtlarını `429` gibi otomatik yeniden denemeye sokmayın.

## 8. Sayfalama

**Ne zaman:** Liste uçlarını tüketirken.

**Adımlar**

1. İlk istekte `limit` verin, `cursor` vermeyin.
2. Yanıttaki `page` nesnesinin `next_cursor` alanı doluysa sonraki isteğe `cursor` olarak aynen koyun.
3. Bitişi `page` nesnesinin `has_more` alanından anlayın: `false` ise başka sayfa istemeyin. Her liste ucunun `page` alanları
   kendi dosyasındadır ([`GET /v1/documents`](api/documents/list.md)).

**İlgili uçlar ve olaylar:** [`GET /v1/documents`](api/documents/list.md),
[`GET /v1/webhooks/{id}/deliveries`](api/webhooks/deliveries.md) (`limit` en çok 100).

**Tuzaklar**

- İmleci değiştirmeyin ya da kendiniz üretmeyin: `400 CURSOR_INVALID`. İlk sayfadan yeniden başlayın.
- Sayfa numarasıyla derine inmeyin: `400 PAGE_TOO_DEEP`. Derin listelerde imleç kullanın.
- Sayfalama biçimi uçtan uca değişebilir; her liste ucunun dosyasındaki parametreleri okuyun.

## 9. Hız sınırı

**Ne zaman:** Her istemcide, özellikle liste, istatistik ve webhook yönetimi çağrılarında.

**Bilinen sınırlar**

| Kapsam | Sınır |
| --- | --- |
| Belge listesi ve istatistik | Firma başına dakikalık kota; aşılınca `429 RATE_LIMITED` ve `Retry-After` |
| Webhook yönetim uçları | Anahtar başına dakikada 30 yazma, 120 okuma |
| Webhook testi, yeniden gönderme, sır döndürme | Firma başına dakikada 10 |

**Adımlar**

1. `429 RATE_LIMITED` ya da yeniden denenebilir `503` (`SERVICE_BUSY`, `READ_POOL_BUSY`) gelince yanıtın
   `Retry-After` başlığını okuyun ve en az o kadar saniye bekleyin.
2. Başlık yoksa üstel bekleyin (ör. 1, 2, 4, 8 saniye) ve deneme sayısına üst sınır koyun.
3. Birden çok süreç aynı anda yeniden deniyorsa beklemeye rastgele bir pay (sarsıntı, jitter) ekleyin. Belge bunu
   anmaz; istemci tarafı önlemdir.
4. Diğer 4xx kodlarını yeniden denemeyin.

**İlgili uçlar ve olaylar:** [guide-docs-errors.md](guide-docs-errors.md),
[guide-webhooks-overview.md](guide-webhooks-overview.md), [errors/availability.md](errors/availability.md).

**Tuzaklar**

- Bazı `503` yanıtları `Retry-After` taşımaz (ör. bazı uçlardaki `CONTEXT_UNAVAILABLE`); 2. adıma düşün.
- Yeniden denenen gönderim yine kalıp 1'e uyar: aynı ETTN, aynı gövde, aynı şube.
