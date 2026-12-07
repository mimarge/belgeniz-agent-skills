# İrsaliye yanıtını yeniden gönder

`POST /v1/documents/{id}/receipt-reply-resend`

- İşlem kimliği: `postDocumentsByIdReceiptReplyResend`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `despatch:reply`
- Ortam: Test ve canlı
- Sayfa: /api/documents/receipt-reply-resend/

GİB'de zarf düzeyinde başarısız olmuş irsaliye yanıtını aynı imzalı belgeyle, yeni zarf kimliğiyle yeniden gönderir (202). Kalemler istemciden alınmaz; saklı imzalı yanıttan okunur. Belge hataları yeni yanıt ister. Uç gövde okumaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | Şube UUID. Yanıt her zaman belgenin kendi şubesinde yapılır; bu başlık işin şubesini seçmez. Başlık yalnız iki yerde etkilidir. Birincisi ortak doğrulamadır: değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtarın hiç şubesi yoksa 403 döner. İkincisi şube yazım kapısıdır: kapı etkin şube olarak bu başlıktaki şubeyi, başlık yoksa anahtarın varsayılan şubesini, o da yoksa anahtarın tek şubesini alır ve bu şube pasifse 409 döner. Bu yüzden anahtarın varsayılan şubesi pasifse, pasif olmayan bir şubedeki belgeye başlıksız gönderilen yanıt da 409 alır; anahtarın pasif olmayan bir şubesini bu başlıkla vermek bu engeli kaldırır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Yanıt yeniden gönderime alındı. |

## Hatalar

- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Belgenin şubesinde yanıt için gereken yetenek yok; e-Fatura belgesinde bu, e-Fatura alma yeteneğidir.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: belge anahtarın şubelerinin dışında.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türüne yanıt izni yok; giden belgeler için yanıt izni tanımlı olmadığından onlar da bu yanıtı alır.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın. Bu uçta: Başarısız yanıtın yeniden gönderimi de bir yanıt işlemidir; GİB hesapları kapanan firma bu işlemi yapamaz.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın firmasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- ACTUAL_DESPATCH_UNKNOWN (409) — İrsaliyenin fiili sevk zamanı bilinmiyor. Ne yapmalı: Belgenin tamamını reddetmek yerine kısmi kabul ya da ret yanıtı verin. Bu uçta: Saklı yanıt belgenin tamamını reddediyorsa yeniden gönderim de yeni bir ret gönderimidir.
- ALREADY_REPLIED (409) — Belge zaten yanıtlandı. Ne yapmalı: Belgenin yanıt durumunu okuyun; aynı belge için yeni yanıt göndermeyin. Bu uçta: Yanıtı kesinleşmiş belgede yeniden gönderilecek başarısız yanıt yoktur.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- DOCUMENT_NOT_SETTLED (409) — Belge henüz yanıtlanabilir durumda değil. Ne yapmalı: Belge "Kutuda" durumuna geçince isteği yineleyin.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken yanıt ve iptal işlemleri yapılamaz.
- NEEDS_NEW_REPLY (409) — Yanıt yeniden gönderilemez, yeni yanıt gerekir. Ne yapmalı: Belge için yeni bir yanıt oluşturun; belge yeniden yanıt bekler durumdadır. Bu uçta: Gövdedeki `gibCode` alanı reddin GİB kodudur.
- NOT_ELIGIBLE (409) — Belge gelen e-İrsaliye değil. Ne yapmalı: İşlemi yalnız gelen e-İrsaliyelerde kullanın. Bu uçta: Bu uçta 409 döner: yalnız gelen e-İrsaliyeye verilmiş yanıt yeniden gönderilir.
- NOT_RESENDABLE (409) — Yeniden gönderilemez. Ne yapmalı: Belgenin durumunu denetleyin; yanıtta yeni bir yanıt oluşturun. Bu uçta: Bu uçta son yanıt zarfı GİB hata kodu almadan kapandı (ör. gönderimden önce iptal edildi); imzalı yanıt saklanmadığından yeni yanıt oluşturun.
- NOTHING_TO_RESEND (409) — Yeniden gönderilecek başarısız yanıt yok. Ne yapmalı: Yanıtın durumunu belgenin yanıtlar listesinden denetleyin; yalnız başarısız yanıt yeniden gönderilir. Bu uçta: Gövdedeki `status` alanı en son yanıt zarfının durumudur; belgenin yanıt zarfı yoksa boştur.
- REJECT_AFTER_ACTUAL_DESPATCH (409) — Fiili sevkten sonra tam ret yapılamaz. Ne yapmalı: Kısmi kabul ya da ret yanıtı verin; belgenin tamamı hatalıysa malı taşıyan taraf yeni bir e-İrsaliye düzenlemelidir. Bu uçta: Saklı yanıt belgenin tamamını reddediyorsa yeniden gönderim de yeni bir ret gönderimidir.
- REPLY_IN_PROGRESS (409) — Belgede süren bir yanıt var. Ne yapmalı: Belgenin yanıt durumunu okuyun; açık yanıtı geri almak için yanıt iptal ucunu kullanın. Bu uçta: Eşzamanlı iki yeniden gönderim isteğinden geç kalan da bu yanıtı alır.
- RESEND_BLOCKED (409) — GİB hata kodu yeniden gönderime kapalı. Ne yapmalı: Yanıtı yeniden göndermeyin; GİB kodunun anlamına göre karşı tarafla ya da destekle iletişime geçin. Bu uçta: Gövdedeki `gibCode` alanı yeniden gönderime kapalı GİB kodudur.
- SIGNED_REPLY_MISSING (409) — Yeniden gönderilecek imzalı yanıt bulunamadı. Ne yapmalı: Belge için yeni bir yanıt oluşturun.
- SIGNED_REPLY_UNREADABLE (409) — Saklı imzalı yanıt okunamadı. Ne yapmalı: Belge için yeni bir yanıt oluşturun.
- WINDOW_EXPIRED (409) — İrsaliye yanıt süresi doldu. Ne yapmalı: Süresi geçmiş irsaliyeyle ilgili karşı tarafla doğrudan iletişime geçin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: İmzalı yanıtın depo kaydı var, ancak saklı kopya okunamadı.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: Yeniden gönderim iş akışı başlatılamadı; belgenin yanıt durumu geri alındı.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `workflowId` | `string` | evet | Yanıt iş akışının kimliği (belge başına tek; ilk yanıtla aynı). |
| `attempt` | `integer` | evet | Yeniden gönderilen yanıtın deneme sırası (yanıtın kendisi değişmez). |
| `envelope_attempt` | `integer` | evet | Aynı yanıtın kaçıncı zarfla gönderildiği (2'den başlar). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/receipt-reply-resend" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 202`

```json
{
  "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "attempt": 1,
  "envelope_attempt": 1
}
```

Sayfa: https://docs.belgeniz.com/api/documents/receipt-reply-resend/
