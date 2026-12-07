# Belgeyi yeniden gönder

`POST /v1/documents/{id}/resend`

- İşlem kimliği: `postDocumentsByIdResend`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `document:send`
- Ortam: Test ve canlı
- Sayfa: /api/documents/resend/

Gönderimi başarısız olmuş giden e-Fatura ya da e-İrsaliyeyi yeni bir deneme numarasıyla yeniden gönderir (202). Son zarfın GİB hatası belgenin kendisindeyse ya da kod yeniden gönderime kapalıysa 409 döner; aynı ETTN ile daha yeni bir kayıt varsa gönderim o kayıttan yapılır. Uç gövde okumaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Belge yeniden gönderime alındı. |

## Hatalar

- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: belge anahtarın şubelerinin dışında.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türü için bu işlem izni yok; işlem tanımlı olmayan yön ya da türdeki belge de bu yanıtı alır.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın. Bu uçta: Yeniden gönderim de bir gönderimdir; GİB hesapları kapanan firma bu yoldan da gönderemez.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın firmasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- ALREADY_DELIVERED (409) — Belge alıcıya teslim edildi. Ne yapmalı: Yeniden göndermeyin; belge teslim süreci tamamlandı.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- DOCUMENT_SUPERSEDED (409) — Belgenin daha yeni bir kaydı var. Ne yapmalı: İşlemi yeni kayıt üzerinden yapın; kimliği görünüyorsa gövdedeki `supersededBy` alanında yazar.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken yeniden gönderilemez; kilit açıldıktan sonra yeniden isteyin.
- NEEDS_RESIGN (409) — Belge düzeltilip yeniden imzalanmalı. Ne yapmalı: Belgeyi düzeltip yeniden imzalayın ve aynı ETTN ile yeni belge olarak gönderin. Bu uçta: Gövdedeki `gibCode` reddin GİB kodudur; düzeltilmiş kayıt zaten alındıysa `supersededBy` onu gösterir.
- NOT_RESENDABLE (409) — Yeniden gönderilemez. Ne yapmalı: Belgenin durumunu denetleyin; yanıtta yeni bir yanıt oluşturun. Bu uçta: Bu uçta yalnız gönderimi başarısız olmuş giden e-Fatura ya da e-İrsaliye yeniden gönderilir; gövdedeki `status` belgenin durumudur.
- NOT_RESENDABLE_GIB (409) — GİB hata kodu yeniden gönderime kapalı. Ne yapmalı: Belgeyi yeniden göndermeyin; ilk zarf hâlâ işlemdeyse sonucunu bekleyin, değilse destekle iletişime geçin. Bu uçta: Gövdedeki `gibCode` yeniden gönderime kapalı GİB kodudur; düzeltilmiş kayıt zaten alındıysa `supersededBy` onu gösterir.
- SEND_IN_PROGRESS (409) — Belgenin gönderimi sürüyor. Ne yapmalı: Gönderimin sonucunu bekleyin; belge başarısız olursa yeniden gönderin. Bu uçta: Gövdedeki `status` belgenin gönderim durumudur; aynı belgenin çalışan gönderim iş akışı da bu yanıtı verir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: Gönderim iş akışı başlatılamadı; belge yeniden başarısız gönderim durumuna alındı.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `workflowId` | `string` | evet | Gönderim iş akışının kimliği (belge başına tek). |
| `attempt` | `integer` | evet | Yeni gönderim denemesinin sırası (aynı ETTN'in bütün denemelerinden bir fazlası). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/resend" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 202`

```json
{
  "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "attempt": 1
}
```

Sayfa: https://docs.belgeniz.com/api/documents/resend/
