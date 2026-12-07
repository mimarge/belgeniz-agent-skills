# Hatalar — Taraf ve sicil

Ortak hatalar, gövde biçimi ve yeniden deneme sınıfları: [errors-index.md](../errors-index.md)

### AUTHZ_UNCHECKABLE

- Başlık: Gönderim yetkisi denetlenemedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki imzacı ya da gönderici kimliği okunamadığı veya mali mühür muvafakati sorgulanamadığı için gönderim yetkisi denetlenemedi.
- Ne yapmalı: Belgede gönderici VKN/TCKN değerinin dolu ve imzanın okunabilir olduğunu denetleyin; sorun sürerse destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### CREDIT_LIMIT_BRANCH_MISMATCH

- Başlık: Kredi limitinin şubesi kapsamla uyuşmuyor
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Şube kapsamından yalnız o şubenin kredi limiti düzenlenir; istekte başka bir şube verildi.
- Ne yapmalı: Limitin şubesini kapsamdaki şubeyle aynı verin ya da alanı kaldırın.
- Dönen uçlar: [PATCH /v1/parties/{id}](../api/parties/update.md)

### CREDIT_LIMIT_BRANCH_ONLY

- Başlık: Kredi limitinin şubesi belirtilmedi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Kredi limiti şubeye aittir; firma geneli kapsamda hangi şubenin limitinin yazılacağı belirlenemedi.
- Ne yapmalı: Limiti şube kapsamından yazın ya da limitin şubesini istekte verin.
- Dönen uçlar: [PATCH /v1/parties/{id}](../api/parties/update.md)

### GTB_RECEIVER_MISMATCH

- Başlık: Alıcı Gümrük ve Ticaret Bakanlığı olmalı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Faturanın senaryosu belgeyi Gümrük ve Ticaret Bakanlığı'na yönlendiriyor, ancak alıcının VKN'si bakanlığın VKN'si değil.
- Ne yapmalı: Alıcıyı gövdedeki `reason` alanında yazan bakanlık VKN'siyle düzenleyin ya da senaryoyu düzeltin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### IDENTIFIER_NOT_DOCUMENT_ELIGIBLE

- Başlık: Tanımlayıcı belgeye yansıtılamaz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Anahtar belgelerin ek tanımlayıcı listesinde olmadığı için belgeye yansıma işareti açılamadı.
- Ne yapmalı: Belgeye yansıma işaretini kapalı bırakın ya da belgelerin kabul ettiği bir anahtar kullanın.
- Dönen uçlar: [POST /v1/parties/{id}/identifiers](../api/parties/set-identifier.md), [PATCH /v1/party-identifiers/{id}](../api/parties/update-identifier.md)

### IDENTITY_INVALID

- Başlık: Kimlik numarası geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Verilen kimlik numarası geçerli bir VKN (10 hane) ya da TCKN (11 hane) değil.
- Ne yapmalı: Kimlik numarasını denetleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/parties](../api/parties/create.md)

### INVALID_VKN

- Başlık: VKN ya da TCKN geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki ya da üretilen yanıttaki bir tarafın VKN/TCKN değeri 10 ya da 11 haneli değil.
- Ne yapmalı: Belgedeki taraf kimliklerini denetleyin; veri onarımı için destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [GET /v1/gib/registry/{identifier}](../api/registry/lookup.md)

### PARTY_NAME_MISSING

- Başlık: Tarafın adı bulunamadı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: 11 haneli (TCKN) bir tarafın adı ne yanıtlanan belgeden ne de kayıtlı unvandan bulunabildi; yanıt üretilemez.
- Ne yapmalı: Destekle iletişime geçin; tarafın kaydının onarılması gerekir.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### PREFERRED_ALIAS_BRANCH_ONLY

- Başlık: Tercih edilen etiket şubeye aittir
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Tercih edilen e-Fatura etiketi şube katmanında tutulur; firma geneli kapsamda hangi şubenin tercihinin yazılacağı belirlenemedi.
- Ne yapmalı: Tercih edilen etiketi şube kapsamından yazın.
- Dönen uçlar: [PATCH /v1/parties/{id}](../api/parties/update.md)

### PREFERRED_PROFILE_MASTER_ONLY

- Başlık: Varsayılan profil carinin ana kaydına aittir
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Varsayılan e-Fatura profili carinin ana kaydında tutulur; şube kapsamındaki yazımla değiştirilemez.
- Ne yapmalı: Profili firma geneli kapsamla ve firma yönetimi yetkili bir anahtarla yazın.
- Dönen uçlar: [POST /v1/parties](../api/parties/create.md), [PATCH /v1/parties/{id}](../api/parties/update.md)

### RECEIVER_ALIAS_INVALID

- Başlık: Alıcı etiketi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki alıcı etiketi, alıcının GİB sicilindeki geçerli posta kutusu etiketlerinden biri değil.
- Ne yapmalı: Alıcının sicildeki geçerli etiketlerinden birini kullanın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### RECEIVER_NOT_REGISTERED

- Başlık: Alıcı e-Fatura sicilinde kayıtlı değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Fatura alıcısı belge tarihinde GİB e-Fatura sicilinde kayıtlı değil; belge e-Arşiv faturası olmalı.
- Ne yapmalı: Belgeyi e-Arşiv faturası olarak düzenleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### RECEIVER_REGISTERED

- Başlık: Alıcı e-Fatura sicilinde kayıtlı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: e-Arşiv alıcısı belge tarihinde GİB e-Fatura sicilinde kayıtlı; belge e-Fatura olmalı.
- Ne yapmalı: Belgeyi e-Fatura olarak düzenleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### RECEIVER_VKN_MISSING

- Başlık: Alıcının VKN/TCKN değeri yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgede alıcının VKN ya da TCKN değeri bulunamadı.
- Ne yapmalı: Belgeye alıcının VKN ya da TCKN değerini ekleyin; kayıtlı bir belgede bu durum için destekle iletişime geçin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/receipt-reply](../api/documents/receipt-reply.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### SENDER_ALIAS_INVALID

- Başlık: Gönderici etiketi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki gönderici etiketi, şubenin GİB'de geçerli gönderici etiketlerinden biri değil.
- Ne yapmalı: Şubenin geçerli gönderici etiketlerinden birini kullanın.
- Dönen uçlar: [PUT /v1/branches/{id}/sender-defaults](../api/branches/set-sender-default.md), [POST /v1/documents](../api/documents/send.md)

### SENDER_GB_NOT_REGISTERED

- Başlık: Karşı tarafın gönderici etiketi yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Faturayı gönderen taraf GİB e-Fatura sicilinde gönderici birim etiketi taşımadığı için ona ticari yanıt gönderilemez.
- Ne yapmalı: Yanıtı karşı tarafa başka bir yolla iletin; karşı taraf etiketini açtığında isteği yineleyin.
- Dönen uçlar: [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md)

### SENDER_INVALID

- Başlık: Gönderici bilgisi geçersiz
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belge gövdesindeki gönderici alanı bir nesne değil.
- Ne yapmalı: Gönderici alanını nesne olarak verin ya da alanı çıkarıp gönderici bilgilerini şubeden doldurtun.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md)

### SENDER_MISMATCH

- Başlık: Gönderici firmanın kendisi değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki göndericinin VKN/TCKN değeri anahtarın firmasıyla uyuşmuyor; başkası adına belge gönderilemez.
- Ne yapmalı: Göndericiyi firmanızın VKN/TCKN değeriyle yazın.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SENDER_NOT_REGISTERED

- Başlık: Göndericinin sicilde gönderici etiketi yok
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Gönderici GİB sicilinde kayıtlı bir gönderici birim etiketi taşımıyor; belge gönderilemez.
- Ne yapmalı: Firmanın gönderici etiketini GİB'de açtırın, ardından isteği yineleyin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### SENDER_TAX_ID_MISMATCH

- Başlık: Gönderici vergi numarası firmanınkinden farklı
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgedeki gönderici VKN/TCKN değeri firmanın kendi VKN/TCKN değerinden farklı; gönderici her zaman firmanın kendisidir.
- Ne yapmalı: Gönderici vergi numarası alanını boş bırakın ya da firmanın kendi VKN/TCKN değerini yazın.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/edocuments/drafts](../api/drafts/create.md), [PATCH /v1/edocuments/drafts/{id}](../api/drafts/update.md)

### SICIL_QUERY_REJECTED

- Başlık: Sicil sorgusu reddedildi
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: GİB sicil sorgusu, taraf bilgisi geçersiz olduğu için reddedildi.
- Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- Dönen uçlar: [POST /v1/document-tools/json/transform](../api/tools/json-transform.md), [POST /v1/documents](../api/documents/send.md), [POST /v1/documents/{id}/accept](../api/documents/accept.md), [POST /v1/documents/{id}/reject](../api/documents/reject.md), [GET /v1/gib/registry/{identifier}](../api/registry/lookup.md), [POST /v1/gib/user-check](../api/registry/user-check.md)

### UNAUTHORIZED

- Başlık: İmzacı gönderime yetkili değil
- HTTP: 400
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Belgeyi imzalayan ne göndericinin kendisi ne de mühür muvafakati etkin olan özel entegratör.
- Ne yapmalı: Belgeyi göndericinin kendi imzasıyla imzalayın ya da mali mühür muvafakatini verin.
- Dönen uçlar: [POST /v1/documents](../api/documents/send.md)

### LAYER_FORBIDDEN

- Başlık: Kayıt başka bir katmana ait
- HTTP: 403
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Satır, isteğin yazım katmanından farklı bir katmana ait (ör. şube kapsamından ana listedeki satır) olduğu için değiştirilmedi.
- Ne yapmalı: Satırı ait olduğu kapsamdan düzenleyin.
- Dönen uçlar: [PATCH /v1/party-addresses/{id}](../api/parties/update-address.md), [DELETE /v1/party-addresses/{id}](../api/parties/delete-address.md), [PATCH /v1/party-contacts/{id}](../api/parties/update-contact.md), [DELETE /v1/party-contacts/{id}](../api/parties/delete-contact.md), [PATCH /v1/party-identifiers/{id}](../api/parties/update-identifier.md), [DELETE /v1/party-identifiers/{id}](../api/parties/delete-identifier.md), [DELETE /v1/party-notes/{id}](../api/parties/delete-note.md)

### ADDRESS_NOT_FOUND

- Başlık: Cari adresi bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir cari adresi yok.
- Ne yapmalı: Adres kimliğini carinin ayrıntısındaki adres listesinden alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/party-addresses/{id}](../api/parties/update-address.md), [DELETE /v1/party-addresses/{id}](../api/parties/delete-address.md)

### CONTACT_NOT_FOUND

- Başlık: Cari kişisi bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir cari kişisi yok (kimlik UUID değilse de aynı yanıt döner).
- Ne yapmalı: Kişi kimliğini cari detayındaki `contacts[].id` değerinden alın.
- Dönen uçlar: [PATCH /v1/party-contacts/{id}](../api/parties/update-contact.md), [DELETE /v1/party-contacts/{id}](../api/parties/delete-contact.md)

### IDENTIFIER_NOT_FOUND

- Başlık: Cari tanımlayıcısı bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir cari tanımlayıcısı yok.
- Ne yapmalı: Tanımlayıcı kimliğini carinin ayrıntısındaki tanımlayıcı listesinden alıp isteği yineleyin.
- Dönen uçlar: [PATCH /v1/party-identifiers/{id}](../api/parties/update-identifier.md), [DELETE /v1/party-identifiers/{id}](../api/parties/delete-identifier.md)

### NOTE_NOT_FOUND

- Başlık: Cari notu bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir cari notu yok (kimlik UUID değilse de aynı yanıt döner).
- Ne yapmalı: Not kimliğini cari zaman akışındaki `kind=note` satırının `ref_id` değerinden alın.
- Dönen uçlar: [DELETE /v1/party-notes/{id}](../api/parties/delete-note.md)

### PARTY_NOT_FOUND

- Başlık: Cari bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Bu kimlikte görebildiğiniz bir cari yok.
- Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin.
- Dönen uçlar: 18 uç. Bir ucun bu kodu dönüp dönmediğini o ucun dosyasındaki 'Hatalar' bölümünden okuyun.

### TRANSACTION_NOT_FOUND

- Başlık: Tahsilat ya da tediye bulunamadı
- HTTP: 404
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Verilen kimlikle erişilebilir bir tahsilat ya da tediye kaydı yok ya da kimlik bozuk.
- Ne yapmalı: Kimliği carinin işlem listesinden alın ve anahtarın kaydın şubesine yetkili olduğunu denetleyin.
- Dönen uçlar: [GET /v1/party-transactions/{id}](../api/parties/get-transaction.md), [DELETE /v1/party-transactions/{id}](../api/parties/delete-transaction.md)

### ADDRESS_EXISTS

- Başlık: Aynı adres zaten kayıtlı
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Carinin bu listesinde tüm alanları aynı olan bir adres zaten var; yeni satır yazılmadı.
- Ne yapmalı: Var olan adresi kullanın ya da adresin en az bir alanını farklılaştırıp isteği yineleyin.
- Dönen uçlar: [POST /v1/parties/{id}/addresses](../api/parties/add-address.md), [PATCH /v1/party-addresses/{id}](../api/parties/update-address.md)

### BRANCH_LIST_ACTIVE

- Başlık: Liste şubenin kendi listesi
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Firmanın tek etkin şubesi bu cari için kendi listesini kurmuş; ana listeye yazılan satır o şubede görünmeyeceği için yazım yapılmadı.
- Ne yapmalı: Satırı şube kapsamından yazın ya da şubeyi portalda yeniden firma listesine bağlayın.
- Dönen uçlar: [POST /v1/parties/{id}/addresses](../api/parties/add-address.md), [POST /v1/parties/{id}/contacts](../api/parties/add-contact.md), [PATCH /v1/party-addresses/{id}](../api/parties/update-address.md), [DELETE /v1/party-addresses/{id}](../api/parties/delete-address.md), [PATCH /v1/party-contacts/{id}](../api/parties/update-contact.md), [DELETE /v1/party-contacts/{id}](../api/parties/delete-contact.md)

### IDENTIFIER_SCHEME_EXISTS

- Başlık: Bu anahtarla tanımlayıcı zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Carinin aynı listesinde bu anahtarla kayıtlı başka bir tanımlayıcı olduğu için değişiklik yapılmadı.
- Ne yapmalı: Var olan tanımlayıcıyı güncelleyin ya da farklı bir anahtar seçin.
- Dönen uçlar: [PATCH /v1/party-identifiers/{id}](../api/parties/update-identifier.md)

### LIST_ALREADY_OWNED

- Başlık: Şube listesi zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Şube bu cari için adres ya da kişi listesini daha önce kurmuş; liste yeniden kopyalanmadı.
- Ne yapmalı: Satırları şube kapsamından doğrudan düzenleyin; firma listesine dönmek için listeyi silin.
- Dönen uçlar: [POST /v1/parties/{id}/branch-lists/{list}](../api/parties/own-branch-list.md)

### LIST_NOT_OWNED

- Başlık: Şubenin kendi listesi yok
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Düzelttikten sonra
- Ne oldu: Şube kapsamındaki yazım şubenin kendi listesine gider; şube bu listeyi firma kaydından devraldığı için satır yazılmadı.
- Ne yapmalı: Satırı firma geneli kapsamla ana listeye yazın ya da önce portalda şubenin kendi listesini oluşturun.
- Dönen uçlar: [POST /v1/parties/{id}/addresses](../api/parties/add-address.md), [POST /v1/parties/{id}/contacts](../api/parties/add-contact.md), [PATCH /v1/party-addresses/{id}](../api/parties/update-address.md), [DELETE /v1/party-addresses/{id}](../api/parties/delete-address.md), [PATCH /v1/party-contacts/{id}](../api/parties/update-contact.md), [DELETE /v1/party-contacts/{id}](../api/parties/delete-contact.md)

### PARTY_BRANCH_IN_USE

- Başlık: Cari şubede kullanılıyor
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Carinin bu şubede belgesi, tahsilat/tediyesi ya da şube kaydı (not, kişi, adres, limit) var; şube ilişkisi kaldırılmadı. Yanıt gövdesinde sayılar döner.
- Ne yapmalı: İlişkiyi koruyun ya da önce şubedeki şube kayıtlarını kaldırın; belgeli ve hareketli ilişki kaldırılamaz.
- Dönen uçlar: [DELETE /v1/parties/{id}/branch-links/{branchId}](../api/parties/unlink-branch.md)

### PARTY_EXISTS

- Başlık: Bu kimlikle cari zaten var
- HTTP: 409
- Gövde alanı: `errorCode`
- Yeniden deneme: Hayır
- Ne oldu: Görebildiğiniz bir cari aynı VKN ya da TCKN ile kayıtlı olduğu için yeni cari açılmadı.
- Ne yapmalı: Yanıttaki cari kimliğiyle var olan cariyi kullanın ya da güncelleyin.
- Dönen uçlar: [POST /v1/parties](../api/parties/create.md)
