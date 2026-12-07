# Ticari yanıtı iptal et

`POST /v1/documents/{id}/reply-cancel`

- İşlem kimliği: `postDocumentsByIdReplyCancel`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:reply`
- Ortam: Test ve canlı
- Sayfa: /api/documents/reply-cancel/

Sürmekte olan ticari yanıtın iptalini ister (202). Yanıt GİB'e gönderilmeden önce etkilidir; 202 iptalin istendiğini gösterir, garanti değildir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | Şube UUID. Yanıt her zaman belgenin kendi şubesinde yapılır; bu başlık işin şubesini seçmez. Başlık yalnız iki yerde etkilidir. Birincisi ortak doğrulamadır: değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtarın hiç şubesi yoksa 403 döner. İkincisi şube yazım kapısıdır: kapı etkin şube olarak bu başlıktaki şubeyi, başlık yoksa anahtarın varsayılan şubesini, o da yoksa anahtarın tek şubesini alır ve bu şube pasifse 409 döner. Bu yüzden anahtarın varsayılan şubesi pasifse, pasif olmayan bir şubedeki belgeye başlıksız gönderilen yanıt da 409 alır; anahtarın pasif olmayan bir şubesini bu başlıkla vermek bu engeli kaldırır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | İptal istendi. |

## Hatalar

- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Belgenin şubesinde yanıt için gereken yetenek yok; e-Fatura belgesinde bu, e-Fatura alma yeteneğidir.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: belge anahtarın şubelerinin dışında.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türüne yanıt izni yok; giden belgeler için yanıt izni tanımlı olmadığından onlar da bu yanıtı alır.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın firmasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken yanıt ve iptal işlemleri yapılamaz.
- NOT_COMMERCIAL (409) — Belge gelen ticari fatura değil. Ne yapmalı: İşlemi yalnız gelen ticari faturalarda kullanın.
- REPLY_NOT_IN_PROGRESS (409) — İptal edilecek açık yanıt yok. Ne yapmalı: Belgenin yanıt durumunu okuyun; yanıt tamamlanmışsa iptal gerekmez.
- REPLY_WORKFLOW_NOT_FOUND (409) — Süren yanıt işlemi bulunamadı. Ne yapmalı: Destekle iletişime geçin; belge durumunun onarılması gerekir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi belge bağlamı okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: İptal isteği iletilemedi; yanıt işlemi sürer.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `workflowId` | `string` | evet | — |
| `cancelRequested` | `boolean (true)` | evet | İptal İSTENDİ; yanıt GİB'e gönderilmişse iptal etkisiz kalır. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/reply-cancel" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 202`

```json
{
  "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "cancelRequested": true
}
```

Sayfa: https://docs.belgeniz.com/api/documents/reply-cancel/
