# Test ve canlı ortam

> Test ve canlı ortamın taban adreslerini, aralarındaki farkları ve canlı ortamın "yakında" işaretini anlatır.

Bu sayfa iki ortamı karşılaştırır. Okuduktan sonra isteklerinizi hangi adrese göndereceğinizi ve canlıya geçmeden önce neyi denetleyeceğinizi bilirsiniz.

## Taban adresler

| Ortam | Taban adres | Belgeler nereye gider |
|---|---|---|
| Test | `https://api-sandbox.belgeniz.com` | GİB test sistemi |
| Canlı | `https://api.belgeniz.com` | GİB (gerçek belge) |

Bütün uç yolları bu adreslere eklenir. Taban adresi kodunuzda tek bir yapılandırma değeri olarak tutun; böylece ortam değiştirirken adresi tek yerden değiştirirsiniz. Bu belgelerdeki bütün örnekler adresi `BELGENIZ_API_URL` ortam değişkeninden okur:

```bash
export BELGENIZ_API_URL="https://api-sandbox.belgeniz.com"
curl "$BELGENIZ_API_URL/v1/auth/whoami" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Canlıya geçerken yalnız bu değeri `https://api.belgeniz.com` yapın.

## Farklar

İki ortamın API tanımı aynı kaynaktan üretilir. Tanımlar yalnız iki noktada ayrılır:

- Sunucu adresi (`servers`).
- Ortam durumu (`info` altındaki `x-environment-status`).

Uçlar, parametreler, yanıt şemaları ve hata kodları iki ortamda aynıdır. Test ortamında çalışan bir entegrasyon, canlıda aynı istekleri gönderir.

Test ortamında belgeler GİB'in test sistemine gider. Canlı ortamda düzenlediğiniz belge gerçektir. Canlıya geçmeden önce bütün akışlarınızı testte deneyin.

## "Yakında" işareti

Her ortamın API tanımında `x-environment-status` alanı bulunur:

| Değer | Anlamı |
|---|---|
| `available` | Ortam kullanıma açık. |
| `coming-soon` | Ortam henüz açık değil; başvuruda "yakında" olarak gösterilir. |

Şu an test ortamı `available`, canlı ortam `coming-soon` durumundadır. Bu yüzden [API Dokümanları](api-index.md) canlı ortamı "yakında" diye işaretler.

Tanımları makineyle okumak isterseniz iki dosyayı indirin:

- `/openapi/test.json`
- `/openapi/live.json`

Kod üretirken ya da bir ajanı bağlarken kullandığınız ortamın dosyasını seçin. Ortam durumunu otomatik denetlemek için `info["x-environment-status"]` alanını okuyun.

## Sonraki adımlar

- İlk isteğinizi göndermek için [Hızlı başlangıç](guide-docs-quickstart.md) sayfasına geçin.
- Anahtarın kapsamı için [Kimlik doğrulama ve anahtarlar](guide-docs-authentication.md) sayfasını okuyun.
