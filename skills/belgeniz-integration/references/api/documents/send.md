# Belge gönder

`POST /v1/documents`

- İşlem kimliği: `postDocuments`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:send`, `despatch:send`, `smm:send` ya da `mm:send`
- Ortam: Test ve canlı
- Sayfa: /api/documents/send/

UBL-TR belgeyi gönderime alır (202). Belge ya UBL XML (`payloadBase64`) ya JSON (`document`) olarak gönderilir; JSON'dan UBL sunucuda kurulur, sonraki adımlar iki yolda aynıdır.

`Idempotency-Key` başlığı yok sayılır; mükerrer denetimi ETTN (`cbc:UUID`) ve gövdeyle yapılır. Ön denetim isteğin çözülen şubesinde koşar: aynı şubede aynı ETTN ve aynı gövdeyle yeniden deneme `replayed: true` ile 202 alır, farklı gövde 409 alır. Aynı ETTN firmanın başka bir şubesinde kayıtlıysa ön denetim onu görmez; istek doğrulamayı geçerse kayıt anında firma geneli tekillik denetimine takılır ve 409 döner, bu durumda aynı gövde de yeniden deneme sayılmaz. Önceki kaydı başarısız olmuş ETTN mükerrer sayılmaz; belge numarası denetimi ise yalnız doğrulamada reddedilmiş kaydı muaf tutar.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payloadBase64` | `string` | hayır | UBL-TR belgesinin base64 kodlu baytları. `document` ile birlikte verilemez; ikisinden biri zorunlu. |
| `document` | `object` | hayır | Belge JSON olarak (taslak gövdesiyle aynı biçim; alanlar: /docs/json-documents/). UBL sunucuda katı kipte kurulur; kurulamazsa 400 ve `issues[]` (alan yolu + ileti) döner. `uuid` zorunludur ve ETTN olur. `payloadBase64` ile birlikte verilemez. Gönderici (`sender`; e-SMM'de `supplier`, e-MM'de `issuer`) isteğe bağlı ve kısmidir: verilmeyen alanlar şubenin/firmanın güncel varsayılanından doldurulur, verilenler üzerine yazar. Gönderici VKN/TCKN API anahtarının firmasından kilitlidir; gövdede farklı değer 400. |
| `documentType` | `string` | hayır | Yalnız `document` ile. Belge türü: FATURA \| IRSALIYE \| SMM \| MM (isteğe bağlı). Verilmezse `document.profile`dan çözülür (fatura profilleri → FATURA; TEMELIRSALIYE/HKSIRSALIYE/IDISIRSALIYE → IRSALIYE; EARSIVBELGE → gövde anahtarından: `supplier` → SMM, `issuer`/`producer` → MM). Profil de yoksa FATURA. Tür ile profil çelişirse 400 DOCUMENT_TYPE_CONFLICT; tanınmayan değer (eski EFATURA/EARSIV/… adları dahil) de 400 ile reddedilir (kodlar ucun hata listesinde). Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `liability` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED. e-Fatura/e-Arşiv kanalı alıcının GİB sicilinden çözülür. |
| `branchId` | `string` | hayır | Şube kimliği. Şube önceliği: bu alan > `alias` > `X-Branch` başlığı > anahtarın varsayılan şubesi > anahtarın tek şubesi; hiçbiri yoksa 400 BRANCH_REQUIRED. Anahtarın şubesi değilse 403 FORBIDDEN (`errorCode`). |
| `alias` | `string` | hayır | Şube çözümü için şube etiketi (branchId yerine; `X-Branch` başlığından önce gelir). |
| `senderAlias` | `string` | hayır | Gönderici posta kutusu (GB) etiketi (e-Fatura, e-İrsaliye). JSON gövdede `sender.alias` ile çelişirse 400; e-Arşiv/e-SMM/e-MM kanalında verilirse 400. |
| `receiverAlias` | `string` | hayır | Alıcı posta kutusu (PK) etiketi. JSON gövdede `customer.alias` ile çelişirse 400; e-Arşiv/e-SMM/e-MM kanalında verilirse 400. |
| `seriesPrefix` | `string` | hayır | Numarasız belge için seri öneki. |
| `lineItems` | `object[] \| null` | hayır | UBL satır no → kalem kartı bağı (UBL'e girmez). |
| `lineItems.lineId` | `string` | hayır | UBL satırının `cbc:ID` değeri |
| `lineItems.itemId` | `string` | hayır | Kalem kartı kimliği |
| `templateId` | `string` | hayır | Görünüm şablonu kimliği; yalnız imzasız ve gömülü şablonu olmayan belgede. |
| `type` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED. Belge tipi UBL'den okunur. |
| `tenantVkn` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED. Firma kimliği API anahtarından gelir. |
| `direction` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED. Bu uç yalnız giden belge üretir. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Belge kabul edildi (ya da aynı içerikli yeniden deneme: `replayed: true`). |

## Hatalar

- ALIAS_CONFLICT (400) — Posta kutusu etiketi iki yerde farklı verildi. Ne yapmalı: Etiketi yalnız bir yerde verin ya da iki yerde aynı yazın; hatalı alan gövdedeki `field` alanında yazar. Bu uçta: Üst düzey etiket alanı ile gövdedeki tarafın `alias` alanı farklı; yalnız birini verin.
- ALIAS_NOT_APPLICABLE (400) — Bu kanalda posta kutusu etiketi kullanılmaz. Ne yapmalı: Gövdedeki `field` alanında yazan etiket alanını istekten kaldırın. Bu uçta: Çözülen kanal posta kutusu kullanmıyor (ör. e-Arşiv); etiket alanını kaldırın.
- AUTHZ_UNCHECKABLE (400) — Gönderim yetkisi denetlenemedi. Ne yapmalı: Belgede gönderici VKN/TCKN değerinin dolu ve imzanın okunabilir olduğunu denetleyin; sorun sürerse destekle iletişime geçin.
- BRANCH_CAPABILITY_MISSING (400) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin.
- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- BRANCH_SENDER_CLOSED_AT_GIB (400) — Gönderici etiketi GİB'de kapalı. Ne yapmalı: Başka bir gönderici etiketi seçin ya da etiketi GİB'de yeniden açtırın.
- BRANCH_SENDER_NOT_ACTIVATED (400) — Şubede etkin gönderici etiketi yok. Ne yapmalı: Portalda e-Belge aktivasyonları ekranından bu şube için gönderici etiketini etkinleştirin.
- BRANCH_SERVICE_NOT_ACTIVATED (400) — Hizmet bu şubede etkinleştirilmemiş. Ne yapmalı: Portalda e-Belge aktivasyonları ekranından hizmeti bu şubede etkinleştirin.
- DOCNO_FORMAT (400) — Belge numarası biçimi geçersiz. Ne yapmalı: Belge numarasını bu biçimde yazın ya da belgeyi numarasız gönderip numarayı sistemin vermesini sağlayın.
- DOCNO_YEAR_MISMATCH (400) — Belge numarasının yılı belge tarihiyle uyuşmuyor. Ne yapmalı: Belge numarasındaki yılı belge tarihiyle aynı yapın.
- DOCUMENT_INVALID (400) — JSON belge kurulamadı. Ne yapmalı: Listelenen alanları düzeltip isteği yeniden gönderin. Bu uçta: Gövde `issues` dizisi taşır: her öğede belge JSON'undaki alan yolu (`field`, varsa) ve düzeltme iletisi (`message`).
- DOCUMENT_TYPE_CONFLICT (400) — Belge türü profille uyuşmuyor. Ne yapmalı: Belge türünü profile uygun verin ya da `documentType` alanını çıkarıp türü profilden belirletin.
- DOCUMENT_TYPE_INVALID (400) — Belge türü geçersiz. Ne yapmalı: Belge türünü uç belgesindeki değerlerden biriyle gönderin ya da alanı çıkarın. Bu uçta: Belge türü `FATURA`, `IRSALIYE`, `SMM` ya da `MM` olmalı; verilmezse türü profil ve gövde belirler.
- DOCUMENT_TYPE_UNDETERMINED (400) — Belge türü belirlenemedi. Ne yapmalı: Belge türünü `documentType` alanında açıkça verin ya da gövdede türü belirleyen taraf alanlarından yalnız birini doldurun.
- EARSIV_ALICI_KIMLIKSIZ (400) — Alıcı kimliği e-Arşiv raporu için geçersiz. Ne yapmalı: Alıcının (`AccountingCustomerParty`) VKN ya da TCKN değerini rakamlarla yazın.
- EARSIV_ALICI_UNVANSIZ (400) — Alıcının unvanı ya da adı eksik. Ne yapmalı: Alıcının unvanını ya da adını soyadını belgeye ekleyin.
- EARSIV_CURRENCY_UNSUPPORTED (400) — Para birimi e-Arşiv raporunda desteklenmiyor. Ne yapmalı: e-Arşiv rapor şemasının kabul ettiği bir para birimi kullanın.
- EARSIV_SAAT_MISSING (400) — Düzenleme saati eksik. Ne yapmalı: Belgeye düzenleme saatini ekleyin.
- EARSIV_TYPE_UNSUPPORTED (400) — Fatura tipi e-Arşiv raporunda desteklenmiyor. Ne yapmalı: Belgeyi e-Arşiv raporunun desteklediği bir fatura tipiyle düzenleyin.
- EMM_MUSTAHSIL_INVALID (400) — Müstahsil bilgisi geçersiz. Ne yapmalı: Müstahsili 11 haneli TCKN, ad ve soyadıyla gerçek kişi olarak yazın.
- EMM_NET_GECERSIZ (400) — Makbuzun ödenecek tutarı geçersiz. Ne yapmalı: Ödenecek tutarı sıfırdan büyük olacak biçimde düzeltin.
- EMM_SAAT_MISSING (400) — Düzenleme saati eksik. Ne yapmalı: Makbuza düzenleme saatini ekleyin.
- EMM_STOPAJ_INVALID (400) — Vergi kırılımı geçersiz. Ne yapmalı: Vergi kırılımını yalnız desteklenen vergi kodlarıyla ve kod başına tek oranla yazın.
- EMM_STOPAJ_MISSING (400) — Vergi kırılımı eksik. Ne yapmalı: Makbuza vergi kırılımını ekleyin.
- EMM_TYPECODE_INVALID (400) — Makbuz tip kodu geçersiz. Ne yapmalı: Tip kodunu MUSTAHSILMAKBUZ olarak yazın.
- EMM_TYPECODE_MISSING (400) — Makbuz tip kodu eksik. Ne yapmalı: Tip kodunu MUSTAHSILMAKBUZ olarak ekleyin.
- EMPTY_PAYLOAD (400) — Belge içeriği boş. Ne yapmalı: Belgenin UBL XML içeriğini Base64 olarak `payloadBase64` alanına ya da belge JSON'unu `document` alanına koyun.
- ENVELOPE_TOO_LARGE (400) — Belge zarfı çok büyük. Ne yapmalı: Belgeyi küçültün; ekleri ve gömülü içerikleri azaltın.
- ESMM_ALICI_KIMLIKSIZ (400) — Alıcı kimliği geçersiz. Ne yapmalı: Alıcının (`AccountingCustomerParty`) VKN ya da TCKN değerini rakamlarla yazın.
- ESMM_ALICI_UNVANSIZ (400) — Alıcının unvanı ya da adı eksik. Ne yapmalı: Alıcının unvanını ya da adını soyadını makbuza ekleyin.
- ESMM_DOVIZ_DESTEKSIZ (400) — Dövizli serbest meslek makbuzu desteklenmiyor. Ne yapmalı: Makbuzu TRY para birimiyle düzenleyin.
- ESMM_GONDERIM_SEKLI_GECERSIZ (400) — Gönderim şekli geçersiz. Ne yapmalı: Gönderim şeklini KAGIT ya da ELEKTRONIK yazın veya alanı kaldırıp varsayılan elektronik gönderimi kullanın.
- ESMM_NET_GECERSIZ (400) — Makbuzun ödenecek tutarı geçersiz. Ne yapmalı: Ödenecek tutarı sıfırdan büyük olacak biçimde düzeltin.
- ESMM_SAAT_MISSING (400) — Düzenleme saati eksik. Ne yapmalı: Makbuza düzenleme saatini ekleyin.
- ESMM_TEVKIFAT_DESTEKSIZ (400) — Tevkifat biçimi desteklenmiyor. Ne yapmalı: KDV tevkifatını `cac:TaxTotal` altında 9015 kodlu vergi satırı olarak yazın.
- ESMM_TYPECODE_MISSING (400) — Makbuz tip kodu eksik. Ne yapmalı: Tip kodunu SERBESTMESLEKMAKBUZU olarak ekleyin.
- ESMM_VERGI_DESTEKSIZ (400) — Vergi satırı desteklenmiyor. Ne yapmalı: Vergi satırlarını desteklenen kodlarla, matrah, oran ve tutarıyla yazın.
- ESMM_VERGI_MISSING (400) — Vergi kırılımı eksik. Ne yapmalı: Makbuza vergi kırılımını ekleyin.
- GTB_RECEIVER_MISMATCH (400) — Alıcı Gümrük ve Ticaret Bakanlığı olmalı. Ne yapmalı: Alıcıyı gövdedeki `reason` alanında yazan bakanlık VKN'siyle düzenleyin ya da senaryoyu düzeltin.
- HKS_CHARGE_INVALID (400) — Komisyoncu masraf zinciri tutarsız. Ne yapmalı: Masraf satırlarını ve ödenecek tutarı gövdedeki `reason` alanına göre düzeltin.
- HKS_CHARGE_TOTAL_MISSING (400) — Komisyoncu masraf toplamı eksik. Ne yapmalı: Belgeye eksik toplam bilgisini gövdedeki `reason` alanına göre ekleyin.
- IHRACKAYITLI_702_MIXED (400) — İhraç kayıtlı vergi özeti satırlarla çelişiyor. Ne yapmalı: Vergi özetini satırlardaki istisna kodlarına göre gruplayın.
- INTERNET_SALE_INVALID (400) — İnternet satışı bilgisi geçersiz. Ne yapmalı: İnternet satışı alanlarını gövdedeki `reason` alanında yazan açıklamaya göre düzeltin.
- INVALID_DOCUMENT (400) — Belge nesnesi geçersiz. Ne yapmalı: Belgeyi `document` alanında JSON nesnesi olarak gönderin. Bu uçta: Alan hiç verilmezse bu kod değil, belge içeriği eksik yanıtı döner; bu kod `document` var ama nesne değilken gelir.
- INVALID_LINE_ITEMS (400) — Kalem bilgisi geçersiz. Ne yapmalı: Alanı uç şemasına göre düzeltin ya da kaldırın.
- INVALID_TEMPLATE_ID (400) — Şablon kimliği geçersiz. Ne yapmalı: Şablon kimliğini portaldaki şablon listesinden alın.
- INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE (400) — Fatura tipi e-Arşiv kanalında kullanılamaz. Ne yapmalı: Fatura tipini e-Arşiv'de geçerli bir tiple değiştirin ya da alıcının sicil kaydını denetleyin. Bu uçta: Alıcı e-Fatura sicilinde kayıtlı olmadığı için kanal e-Arşiv çözüldü; belgenin fatura tipi bu kanalda kesilemez.
- MALFORMED_XML (400) — Belge XML'i bozuk. Ne yapmalı: Belgenin geçerli bir UBL-TR XML olduğunu denetleyip isteği yineleyin.
- MULTIPLE_TAX_TOTALS (400) — Birden çok vergi özeti var. Ne yapmalı: Vergi özetlerini tek `cac:TaxTotal` altında birleştirin.
- NUMBER_REJECTED (400) — Belge numarası numaralama kurallarına uymuyor. Ne yapmalı: Belge numarasını, tarihini ya da seri tanımını düzeltip isteği yineleyin.
- PARAM_NOT_APPLICABLE (400) — Alan bu uçta geçerli değil. Ne yapmalı: Alanı gövdeden çıkarın. Bu uçta: XML gövdede tür ve mükellefiyet belgenin kendisinden okunur; bu iki alan yalnız JSON gövdeyle verilir.
- PARAM_REMOVED (400) — Alan kaldırıldı. Ne yapmalı: Kaldırılan alanı gövdeden çıkarın. Bu uçta: Emekli gövde alanlarından biri (ör. `liability`) verildi; kanal alıcının GİB sicilinden çözülür.
- PAYLOAD_AMBIGUOUS (400) — Belge biçimi belirsiz ya da uçla uyuşmuyor. Ne yapmalı: Belgeyi tek biçimde gönderin: XML için `payloadBase64`, JSON için `document` alanı; uç tek biçim kabul ediyorsa o biçimi kullanın. Bu uçta: Bu uç iki biçimi de kabul eder; gövdede `payloadBase64` ile `document` birlikte geldiğinde döner.
- PROFILE_INVALID (400) — Profil tanınmıyor. Ne yapmalı: Profili GİB profil listesindeki değerlerden biriyle yazın ya da alanı çıkarıp profili sistemin çözmesine bırakın. Bu uçta: Gövdedeki `document.profile` tanınan bir GİB profili değil.
- RECEIVER_ALIAS_INVALID (400) — Alıcı etiketi geçersiz. Ne yapmalı: Alıcının sicildeki geçerli etiketlerinden birini kullanın.
- RECEIVER_NOT_REGISTERED (400) — Alıcı e-Fatura sicilinde kayıtlı değil. Ne yapmalı: Belgeyi e-Arşiv faturası olarak düzenleyin.
- RECEIVER_REGISTERED (400) — Alıcı e-Fatura sicilinde kayıtlı. Ne yapmalı: Belgeyi e-Fatura olarak düzenleyin.
- RECEIVER_VKN_MISSING (400) — Alıcının VKN/TCKN değeri yok. Ne yapmalı: Belgeye alıcının VKN ya da TCKN değerini ekleyin; kayıtlı bir belgede bu durum için destekle iletişime geçin.
- SCHEMA_INVALID (400) — Belge şema doğrulamasından geçmedi. Ne yapmalı: Belgeyi `errors` dizisindeki hatalara göre düzeltip isteği yineleyin. Bu uçta: Gövde `reason` yerine doğrulama hatalarını içeren `errors` dizisi taşır.
- SEAL_CONSENT_REQUIRED (400) — Mali mühür muvafakati yok. Ne yapmalı: Portaldan mali mühür muvafakatini verin ya da belgeyi kendi imzanızla imzalayıp gönderin.
- SENDER_ALIAS_INVALID (400) — Gönderici etiketi geçersiz. Ne yapmalı: Şubenin geçerli gönderici etiketlerinden birini kullanın.
- SENDER_INVALID (400) — Gönderici bilgisi geçersiz. Ne yapmalı: Gönderici alanını nesne olarak verin ya da alanı çıkarıp gönderici bilgilerini şubeden doldurtun.
- SENDER_MISMATCH (400) — Gönderici firmanın kendisi değil. Ne yapmalı: Göndericiyi firmanızın VKN/TCKN değeriyle yazın.
- SENDER_NOT_REGISTERED (400) — Göndericinin sicilde gönderici etiketi yok. Ne yapmalı: Firmanın gönderici etiketini GİB'de açtırın, ardından isteği yineleyin.
- SENDER_TAX_ID_MISMATCH (400) — Gönderici vergi numarası firmanınkinden farklı. Ne yapmalı: Gönderici vergi numarası alanını boş bırakın ya da firmanın kendi VKN/TCKN değerini yazın. Bu uçta: Gövdedeki gönderici vergi numarası firmanın vergi numarasından farklı; gönderici her zaman firmanın kendisidir.
- SERIES_DOCTYPE_MISMATCH (400) — Seri türü belgeyle uyuşmuyor. Ne yapmalı: Belgenin türüne ait bir serinin öneğini verin.
- SERIES_INACTIVE (400) — Seri pasif. Ne yapmalı: Etkin bir seri seçin ya da seriyi portalda etkinleştirin.
- SERIES_LOOKUP_REJECTED (400) — Seri listesi alınamadı. Ne yapmalı: Seri ayarlarını portalda denetleyin; sorun sürerse destekle iletişime geçin.
- SERIES_NOT_FOUND (400) — Seri bulunamadı. Ne yapmalı: Seriyi portalın seriler ekranında tanımlayın ya da var olan bir önek verin.
- SERIES_PREFIX_INVALID (400) — Seri öneği biçimi geçersiz. Ne yapmalı: Serinin öneğini (ör. ABC) verin.
- SERIES_PREFIX_NOT_APPLICABLE (400) — Seri öneği bu belgede kullanılamaz. Ne yapmalı: Numaralı belgede `seriesPrefix` alanını kaldırın ya da belgeyi numarasız gönderin.
- SICIL_QUERY_REJECTED (400) — Sicil sorgusu reddedildi. Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- SIGNATURE_INVALID (400) — İmza geçersiz. Ne yapmalı: Belgeyi yeniden imzalayıp gönderin.
- TEMPLATE_CHOICE_NOT_APPLICABLE (400) — Şablon seçimi bu belgede kullanılamaz. Ne yapmalı: `templateId` alanını kaldırın.
- TEMPLATE_NOT_CONFIGURED (400) — Görünüm şablonu tanımlı değil. Ne yapmalı: Portalda şablonlar ekranından varsayılan şablonu tanımlayın ya da `templateId` verin.
- TEMPLATE_NOT_FOUND (400) — Şablon bulunamadı. Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin.
- TEMPLATE_PROFILE_UNSUPPORTED (400) — Şablon bu profili desteklemiyor. Ne yapmalı: Belgenin profilini destekleyen bir şablon seçin.
- TEMPLATE_REJECTED (400) — Şablon isteği reddedildi. Ne yapmalı: Şablon ayarlarını portalda denetleyin; sorun sürerse destekle iletişime geçin.
- TYPE_MISMATCH (400) — Belge türü tutarsız. Ne yapmalı: UBL kökünü, `cbc:ProfileID` ve tip kodunu birbiriyle tutarlı yazın; JSON gövdede `documentType` ve profil alanlarını uyumlu verin. Bu uçta: JSON gövdede kurulan belgenin türü beyan edilen türle uyuşmadığında da döner; o zaman gövde `documentType` alanını gösteren `issues` dizisi taşır.
- TYPE_UNMAPPED (400) — Belge türü tanınmadı. Ne yapmalı: Desteklenen bir belge türü gönderin: e-Fatura, e-Arşiv, e-İrsaliye, e-SMM ya da e-MM.
- UNAUTHORIZED (400) — İmzacı gönderime yetkili değil. Ne yapmalı: Belgeyi göndericinin kendi imzasıyla imzalayın ya da mali mühür muvafakatini verin.
- UNSUPPORTED_TYPE (400) — Belge türü desteklenmiyor. Ne yapmalı: Desteklenen türlerden birini gönderin: e-Fatura, e-Arşiv Fatura, e-İrsaliye, e-Serbest Meslek Makbuzu ya da e-Müstahsil Makbuzu.
- WITHHOLDING_INVALID (400) — Tevkifat kırılımı geçersiz. Ne yapmalı: Tevkifat kırılımını gövdedeki `reason` alanında yazan açıklamaya göre düzeltin.
- WITHHOLDING_MISSING (400) — Tevkifat kırılımı eksik. Ne yapmalı: Faturaya tevkifat kırılımını vergi koduyla ekleyin.
- YTB_INFO_INVALID (400) — YTB bilgisi geçersiz. Ne yapmalı: YTB numarasını ve tarihini düzeltin.
- YTB_INFO_MISSING (400) — YTB bilgisi eksik. Ne yapmalı: Faturaya YTB numarasını ve tarihini ekleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: gövdedeki `branchId` (ya da `alias` ile çözülen şube) anahtarın şubesi değil.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın.
- TENANT_GIB_ISSUE_DATE_AFTER_CLOSURE (403) — Belge tarihi hesap kapanışından sonra. Ne yapmalı: Belge tarihini gövdedeki `reason` alanında yazan kapanış tarihi ya da öncesi yapın.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin.
- CONTEXT (404) — Şube ya da etiket bulunamadı. Ne yapmalı: Şube kimliğini ya da etiketi portaldaki şube bilgilerinden alıp isteği yineleyin. Bu uçta: Gövdedeki `branchId` firmada yok ya da `alias` ile bir şube çözülemedi.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Şube yazım kapısının yanıtı: isteğin etkin şubesi pasif.
- CORRECTION_DATE_IN_PAST (409) — Düzeltilmiş belgenin tarihi geçmişte. Ne yapmalı: Belge tarihini bugün ya da sonrası yapın veya belgeyi yeni bir ETTN ile gönderin.
- CORRECTION_SERIES_CHANGED (409) — Düzeltilmiş belgenin serisi değiştirilemez. Ne yapmalı: Seriyi ilk gönderimdeki gibi bırakın ya da belgeyi yeni bir ETTN ile gönderin.
- DRAFT_IS_SAMPLE (409) — Örnek belge gönderilemez. Ne yapmalı: Örnekten yeni bir taslak üretip onu gönderin.
- DUPLICATE_DOCNO (409) — Belge numarası zaten kullanılmış. Ne yapmalı: Belgeye yeni bir numara verin ya da belgeyi numarasız gönderip numarayı sistemin vermesini sağlayın. Bu uçta: ETTN başka bir şubede kayıtlıyken numaralı belgede de gelebilir; önceki kaydı gönderimde başarısız olmuş numaralı belge de bu yanıtı alır.
- DUPLICATE_UUID (409) — Bu ETTN ile belge zaten kayıtlı. Ne yapmalı: Belgenin durumunu ETTN ile okuyun; yeni bir belge göndermek istiyorsanız yeni bir ETTN kullanın. Bu uçta: Aynı şubede aynı ETTN farklı gövdeyle geldiğinde ya da ETTN firmanın başka bir şubesinde kayıtlıyken döner; ikinci durumda aynı gövde de yeniden deneme sayılmaz.
- ETTN_RETIRED (409) — ETTN kullanımdan kaldırılmış. Ne yapmalı: Belgeyi yeni bir ETTN ile gönderin.
- ETTN_TYPE_CHANGED (409) — ETTN başka bir belge türünde kullanılmış. Ne yapmalı: Yeni belge türü için yeni bir ETTN kullanın.
- NO_DEFAULT_SERIES (409) — Varsayılan seri tanımlı değil. Ne yapmalı: Portalda seriler ekranından belge türü için varsayılan seriyi işaretleyin.
- NUMBER_CONFLICT (409) — Belge numarası çakışıyor. Ne yapmalı: Belgeye kullanılmamış bir numara verin ya da belgeyi numarasız gönderin.
- NUMBER_RESERVE_CONFLICT (409) — Numara ayrılamadı. Ne yapmalı: Gövdedeki `reason` alanında yazan açıklamaya göre belge tarihini ya da seriyi düzeltin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- GIB_USERLIST_UNAVAILABLE (503) — GİB sicil sorgusu geçici olarak yapılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- NUMBERING_UNAVAILABLE (503) — Numaralama geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- SERIES_UNAVAILABLE (503) — Seri bilgisi geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- TEMPLATE_UNAVAILABLE (503) — Şablon hizmeti geçici olarak erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- VALIDATOR_UNAVAILABLE (503) — Doğrulama hizmeti geçici olarak erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ettn` | `string` | evet | ETTN: UBL `cbc:UUID` değerinin küçük harfe çevrilmiş hâli (XML'deki değerle harf farkı olabilir). |
| `replayed` | `boolean (true)` | hayır | Aynı şubede aynı ETTN + aynı gövdeyle yeniden deneme: yan etkisiz kabul. |
| `resolved` | `object` | hayır | Gönderimde çözülen bağlam. Kanal alıcının GİB sicilinden çıkar (kayıtlı ve açık → e-Fatura, aksi e-Arşiv ve profil EARSIVFATURA); sicile ulaşılamayan araç çağrısında profil/tercih varsayılır (`channelSource: assumed`). Seri ve şablon kanala bağlıdır; verilen kanala uymuyorsa kanalın varsayılanı seçilir ve `notes` ile bildirilir. |
| `resolved.documentType` | `string` | evet | Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `resolved.profile` | `string` | evet | Çözülen profil (ör. TICARIFATURA, EARSIVFATURA, TEMELIRSALIYE). |
| `resolved.channel` | `string` | evet | Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` |
| `resolved.channelSource` | `string` | evet | `registry`: sicil sorgusundan; `assumed`: sicil yok/erişilemez, varsayım. Değerler: `registry`, `assumed` |
| `resolved.notes` | `object[]` | evet | Bilgi notları (ör. profil e-Arşiv'e çevrildi; seri ya da şablon kanalın varsayılanıyla değiştirildi — ör. SERIES_REPLACED_FOR_CHANNEL). |
| `resolved.notes.code` | `string` | evet | — |
| `resolved.notes.message` | `string` | evet | — |
| `resolved.series` | `object` | hayır | Seçilen seri (yalnız numarasız belge). |
| `resolved.series.prefix` | `string` | evet | — |
| `resolved.series.id` | `string \| null` | evet | — |
| `resolved.series.source` | `string` | evet | Değerler: `given`, `channelDefault` |
| `resolved.template` | `object` | hayır | Gömülen görünüm şablonu. |
| `resolved.template.id` | `string` | evet | — |
| `resolved.template.source` | `string` | evet | Değerler: `given`, `channelDefault` |
| `warnings` | `object[]` | hayır | Uyarılar (varsa): bağlı e-İrsaliye daha önce faturalanmış. API anahtarıyla bu durumda gönderim kabul edilir, 409 yerine bu uyarı döner. |
| `warnings.code` | `string ("DESPATCH_ALREADY_INVOICED")` | evet | — |
| `warnings.despatch_document_id` | `string` | evet | — |
| `warnings.despatch_number` | `string \| null` | evet | — |
| `warnings.message` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 202`

```json
{
  "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "replayed": true,
  "resolved": {
    "documentType": "FATURA",
    "profile": "örnek",
    "channel": "EFATURA",
    "channelSource": "registry",
    "notes": [
      {
        "code": "örnek",
        "message": "örnek"
      }
    ],
    "series": {
      "prefix": "örnek",
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "given"
    },
    "template": {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "given"
    }
  },
  "warnings": [
    {
      "code": "DESPATCH_ALREADY_INVOICED",
      "despatch_document_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "despatch_number": "örnek",
      "message": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/send/
