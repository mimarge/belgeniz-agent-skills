# Hataları ele alma

> Hata gövdesinin biçimini, her istekte karşılaşabileceğiniz ortak hataları ve hangi hatanın yeniden deneneceğini anlatır.

Bu sayfa API'nin hata yanıtlarını anlatır. Okuduktan sonra hatayı kodundan tanır, hangisini yeniden deneyeceğinize ve hangisinde ne yapacağınıza karar verirsiniz.

## Hata gövdesi

Hata yanıtları JSON'dur ve iki biçimde gelir. Örneğin yetkisiz bir şube seçtiğinizde:

```json
{
  "error": "FORBIDDEN",
  "errorCode": "BRANCH_FORBIDDEN",
  "field": "X-Branch",
  "reason": "bu şubeye erişiminiz yok"
}
```

Anahtar geçersizse yalnız `error` alanı gelir:

```json
{ "error": "UNAUTHENTICATED" }
```

Hata kodunu şu kuralla okuyun:

1. Gövdede `errorCode` varsa kod odur.
2. Yoksa kod `error` alanındadır.

Yukarıdaki ilk örnekte `error` genel sınıfı (`FORBIDDEN`), `errorCode` asıl nedeni (`BRANCH_FORBIDDEN`) söyler. Yalnız `error`'a bakarsanız şube reddini izin reddinden ayıramazsınız.

Diğer alanlar:

- `reason`: İnsan için yazılmış açıklama. Günlüğe yazın ya da kullanıcıya gösterin, ama kodu bu metinden çıkarmayın; metin değişebilir.
- Koda özel ek alanlar: ör. izin reddinde `permission`, şube reddinde `field`, gövde doğrulama hatasında (`SCHEMA_INVALID`) `reason` yerine `errors` dizisi.

```js
function errorCodeOf(body) {
  return body.errorCode ?? body.error;
}
```

## Ortak hatalar

Her anahtar isteği aynı kapılardan aşağıdaki sırayla geçer. İlk takılan kapı yanıtı verir.

| Sıra | Durum | Kod | Ne yapmalı |
|---|---|---|---|
| 1. Kimlik | 401 | `UNAUTHENTICATED` | Anahtarı, süresini ve iptal durumunu denetleyin. |
| 2. Şube | 403 | `APIKEY_NO_BRANCH` | Şube seçerek yeni anahtar oluşturun. |
| 2. Şube | 400 | `INVALID_BRANCH` | `X-Branch` değerini düzeltin. |
| 2. Şube | 403 | `BRANCH_FORBIDDEN` | Anahtarın şubelerinden birini seçin. |
| 3. İzin | 403 | `FORBIDDEN` | `permission` alanındaki izni anahtara ekleyin. |
| 4. Erişim | 503 | `CONTEXT_UNAVAILABLE` | Yeniden deneyin. |
| 4. Erişim | 423 | `ACCESS_SUSPENDED` | Hesap erişimi askıda; portaldan hesap durumuna bakın. |
| 5. Kontör | 503 | `CREDIT_STATE_UNAVAILABLE` | Yeniden deneyin. |
| 5. Kontör | 423 | `CREDIT_LOCKED` | Kontör kilitli; portaldan kontör durumuna bakın. |
| 6. Özellik | 503 | `FEATURE_STATE_UNAVAILABLE` | Yeniden deneyin. |
| 6. Özellik | 403 | `FEATURE_DISABLED` | Hesabınızda API özelliği açık değil. |

Tanımsız bir yola giden istek `404` ve `errorCode: ROUTE_NOT_FOUND` alır. Kimliksiz istek ise yol olsun olmasın önce `401` alır.

Tam liste ve her ucun kendi hataları için [ortak hatalar](errors-index.md) ve [API Dokümanları](api-index.md) sayfalarına bakın.

## Yeniden deneme

Yalnız geçici hataları yeniden deneyin:

| Durum | Kod | Neden |
|---|---|---|
| 429 | `RATE_LIMITED` | Kısa sürede çok fazla belge listesi ya da istatistik isteği gönderdiniz. |
| 503 | `SERVICE_BUSY` | Hizmet geçici olarak yoğun. İşlem başlamadığı için hiçbir şey yazılmamıştır. |
| 503 | `CONTEXT_UNAVAILABLE`, `CREDIT_STATE_UNAVAILABLE`, `FEATURE_STATE_UNAVAILABLE` | Hesap durumu o an okunamadı. |

Kural:

1. Yanıtta `Retry-After` başlığı varsa en az o kadar saniye bekleyin.
2. Başlık yoksa artan aralıklarla bekleyin (ör. 1, 2, 4, 8 saniye) ve deneme sayısına bir üst sınır koyun.
3. Diğer 4xx hatalarını (400, 401, 403, 404, 409, 423) olduğu gibi yeniden denemeyin. Önce isteği ya da hesabı düzeltin.

Aşağıdaki `$BELGENIZ_API_URL` ortamın taban adresidir; değeri için bkz. [Test ve canlı ortam](guide-docs-test-and-live.md).

```bash
curl -i "$BELGENIZ_API_URL/v1/documents" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

```http
HTTP/1.1 429 Too Many Requests
retry-after: 3

{"error":"RATE_LIMITED","reason":"çok fazla belge listesi/istatistik isteği; kısa süre sonra yeniden deneyin"}
```

> [!NOT]
> Belge gönderimini (`POST /v1/documents`) güvenle yeniden deneyebilirsiniz. Aynı şubeye aynı ETTN ve aynı gövdeyle gelen ikinci istek yeni belge oluşturmaz; `202` ve `"replayed": true` döner. `Idempotency-Key` başlığı kullanılmaz; tekilliği belgenin ETTN'i sağlar.
