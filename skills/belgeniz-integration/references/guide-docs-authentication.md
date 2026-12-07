# Kimlik doğrulama ve anahtarlar

> API anahtarının nasıl gönderildiğini, izinleri, şube kapsamını, süre sonunu ve anahtarla yapılamayan işlemleri anlatır.

Bu sayfa API anahtarının nasıl çalıştığını anlatır. Okuduktan sonra anahtarı doğru izin ve şubeyle oluşturur, isteklerde gönderir ve güvende tutarsınız.

> [!KART] API anahtarınız
> Her isteğin `Authorization` başlığında gönderilir:
>
> ```text
> Authorization: Bearer $BELGENIZ_API_KEY
> ```

## Anahtarı gönderme

Her isteğe `Authorization` başlığını ekleyin. Örneklerdeki `$BELGENIZ_API_URL` ortamın taban adresidir; değerini [Test ve canlı ortam](guide-docs-test-and-live.md) sayfasında bulursunuz.

```bash
curl "$BELGENIZ_API_URL/v1/auth/whoami" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Başlık yoksa, anahtar yanlışsa, iptal edilmişse ya da süresi dolmuşsa yanıt aynıdır:

```json
{ "error": "UNAUTHENTICATED" }
```

Durum kodu `401`'dir. Yanıt nedeni bilerek söylemez; anahtarınızı portaldaki listeden denetleyin.

## İzinler

Anahtar yalnız oluştururken seçtiğiniz izinlerle çalışır. İzni olmayan bir uca giden istek `403` alır ve gövde eksik izni adlandırır:

```json
{ "error": "FORBIDDEN", "permission": "invoice:send" }
```

- Anahtara yalnız sizde olan izinleri verebilirsiniz. Ana kullanıcı değilseniz sizde olmayan bir izin seçtiğinizde anahtar oluşturulmaz.
- Bazı izinler yalnız otomasyon robotlarına aittir; anahtara verilemez.

## Şube kapsamı

Anahtar oluştururken ya şube seçersiniz ya da "Bütün şubeler" seçeneğini işaretlersiniz. İkisinden biri zorunludur.

- Şube listesi: Anahtar yalnız bu şubelerde çalışır.
- Bütün şubeler: Sonradan açılan şubeler de kapsama girer. Bu seçeneği ana kullanıcı ya da bütün şubeli bir anahtar verebilir.
- Varsayılan şube: Şube belirtmeyen istekler buraya gider. Seçmezseniz listedeki ilk şube, bütün şubelerde ana şube kullanılır.

Başka bir şubede çalışmak için isteğe `X-Branch` başlığını ekleyin:

```bash
curl "$BELGENIZ_API_URL/v1/auth/whoami" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "X-Branch: 7d1c0e52-3f4a-4b8e-9a61-2c5d8e9f0a13"
```

| Durum | Yanıt |
|---|---|
| Değer şube kimliği biçiminde değil | `400`, `error: INVALID_BRANCH` |
| Anahtar bu şubeye yetkili değil | `403`, `errorCode: BRANCH_FORBIDDEN` |
| Anahtarın hiç şubesi yok (eski anahtarlar) | `403`, `errorCode: APIKEY_NO_BRANCH` |

Şubesi olmayan eski bir anahtarınız varsa en az bir şube seçerek yenisini oluşturun.

## Süre sonu ve kullanılmayan anahtarlar

- Son geçerlilik tarihi isteğe bağlıdır. Boş bırakırsanız anahtar iptal edilene dek geçerlidir.
- Süresi dolan anahtar `401 UNAUTHENTICATED` alır.
- 90 gün boyunca hiç kullanılmayan anahtar otomatik olarak kapatılır. Hiç kullanılmamışsa süre oluşturma anından sayılır. Webhook aboneliği gibi otomasyon için yayında olan anahtarlar bu kuraldan muaftır.

## Anahtarla yapılamayanlar

Bazı işlemler yalnız portalda oturum açmış bir kullanıcıyla yapılır. Bu işlemler API anahtarıyla yapılamaz; portaldan yapılır:

- API anahtarı oluşturmak ve iptal etmek.
- Kullanıcı oluşturmak.
- Başka bir kullanıcının parolasını belirlemek.
- Rol oluşturmak, değiştirmek, silmek ve kullanıcıya rol, şube ya da varsayılan şube atamak.
- E-imza isteyen GİB akışları: GİB'deki fatura iptal talepleri, GİB hesap açılışı ve e-Fatura başvurusu. İmza yalnız portalda oturum açan kullanıcıya verilir; bu akışlar anahtarla başlatılsa imza adımında yarım kalırdı.

## Anahtarı güvende tutma

- Anahtarın tam değeri yalnız oluşturulduğunda bir kez gösterilir. Sunucu tam değeri geri vermez.
- Anahtarı kod deposuna yazmayın; ortam değişkeninde ya da bir gizli bilgi kasasında tutun.
- Her entegrasyon için ayrı anahtar açın ve yalnız gereken izinleri verin.
- Bir son geçerlilik tarihi verin ve tarih yaklaşınca yeni anahtara geçin.
- Anahtarın sızdığından şüphelenirseniz portaldan hemen iptal edin.
