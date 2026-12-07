# Gelen irsaliyeye yanıt ver

`POST /v1/documents/{id}/receipt-reply`

- İşlem kimliği: `postDocumentsByIdReceiptReply`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `despatch:reply`
- Ortam: Test ve canlı
- Sayfa: /api/documents/receipt-reply/

Gelen e-İrsaliyeye irsaliye yanıtı (teslim alındı, reddedildi ya da kalem kalem) üretir, numaralar, doğrular ve GİB'e gönderir (202). Yalnız "Kutuda" (DELIVERED) durumundaki, henüz yanıtlanmamış gelen irsaliyede çalışır. Belgenin tamamının reddi yalnız malın fiili sevkinden önce gönderilebilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | Şube UUID. Yanıt her zaman belgenin kendi şubesinde yapılır; bu başlık işin şubesini seçmez. Başlık yalnız iki yerde etkilidir. Birincisi ortak doğrulamadır: değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtarın hiç şubesi yoksa 403 döner. İkincisi şube yazım kapısıdır: kapı etkin şube olarak bu başlıktaki şubeyi, başlık yoksa anahtarın varsayılan şubesini, o da yoksa anahtarın tek şubesini alır ve bu şube pasifse 409 döner. Bu yüzden anahtarın varsayılan şubesi pasifse, pasif olmayan bir şubedeki belgeye başlıksız gönderilen yanıt da 409 alır; anahtarın pasif olmayan bir şubesini bu başlıkla vermek bu engeli kaldırır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `mode` | `string` | evet | accept_all: tüm kalemler teslim alındı; reject_all: tüm kalemler reddedildi; partial: kalem kalem yanıt. Değerler: `accept_all`, `reject_all`, `partial` |
| `rejectReason` | `string` | hayır | reject_all kipinde zorunlu ret gerekçesi (tüm kalemlere uygulanır). |
| `deliveryDate` | `string \| null` | hayır | Teslim tarihi, YYYY-AA-GG. |
| `notes` | `string[]` | hayır | Yanıta eklenecek notlar (metin olmayan öğeler yok sayılır). |
| `lines` | `object[]` | hayır | Yalnız partial kipinde ve irsaliyenin her kalemi için tam bir satır; teslim + ret + eksik = sevk miktarı. |
| `lines.despatchLineId` | `string` | evet | İrsaliye kaleminin kimliği (UBL kalem kimliği; yoksa kalem sıra numarası). |
| `lines.receivedQuantity` | `number` | hayır | — |
| `lines.rejectedQuantity` | `number` | hayır | — |
| `lines.shortQuantity` | `number` | hayır | — |
| `lines.oversupplyQuantity` | `number` | hayır | Sevki aşan fazla miktar; dengeye girmez. |
| `lines.rejectReason` | `string` | hayır | Reddedilen miktar varsa zorunlu. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Yanıt kabul edildi. |

## Hatalar

- DESPATCH_ISSUEDATE_MISSING (400) — İrsaliyenin düzenlenme tarihi yok. Ne yapmalı: Destekle iletişime geçin; belge kaydının onarılması gerekir.
- EMPTY_REJECT_REASON (400) — Ret gerekçesi eksik. Ne yapmalı: Ret gerekçesini `reason` alanına yazın. Bu uçta: Bu uçta gerekçe alanı `rejectReason`: tümünü ret kipinde gövdede, kısmi kipte reddedilen miktarı olan her kalemde zorunludur.
- INVALID_DELIVERY_DATE (400) — Teslim tarihi geçersiz. Ne yapmalı: Teslim tarihini YYYY-AA-GG biçiminde gönderin ya da alanı hiç göndermeyin.
- INVALID_MODE (400) — Yanıt kipi geçersiz. Ne yapmalı: `mode` alanına accept_all, reject_all ya da partial değerlerinden birini yazın.
- LINE_MISMATCH (400) — Yanıt kalemleri belgeyle eşleşmiyor. Ne yapmalı: Kısmi yanıtta irsaliyedeki her kalem için kalem kimliğiyle tek bir satır gönderin; diğer kiplerde `lines` alanını kaldırın.
- NOT_ELIGIBLE (400) — Belge gelen e-İrsaliye değil. Ne yapmalı: İşlemi yalnız gelen e-İrsaliyelerde kullanın.
- PARTY_NAME_MISSING (400) — Tarafın adı bulunamadı. Ne yapmalı: Destekle iletişime geçin; tarafın kaydının onarılması gerekir.
- QUANTITY_MISMATCH (400) — Kalem miktarları tutmuyor. Ne yapmalı: Her kalemde teslim alınan, reddedilen ve eksik miktarların toplamını sevk miktarına eşitleyin; fazla gelen miktarı ayrı alanda yazın.
- RECEIVER_VKN_MISSING (400) — Alıcının VKN/TCKN değeri yok. Ne yapmalı: Belgeye alıcının VKN ya da TCKN değerini ekleyin; kayıtlı bir belgede bu durum için destekle iletişime geçin.
- REPLY_SCHEMA_INVALID (400) — Üretilen yanıt doğrulanamadı. Ne yapmalı: Destekle iletişime geçin; yanıtlanan belgenin verisinin incelenmesi gerekir.
- SOURCE_ALIAS_MISSING (400) — Belgenin zarf etiketleri eksik. Ne yapmalı: Destekle iletişime geçin.
- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Belgenin şubesinde yanıt için gereken yetenek yok; e-Fatura belgesinde bu, e-Fatura alma yeteneğidir.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: belge anahtarın şubelerinin dışında.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türüne yanıt izni yok; giden belgeler için yanıt izni tanımlı olmadığından onlar da bu yanıtı alır.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın. Bu uçta: Firmanın GİB hesapları kapandıysa firma irsaliye yanıtı veremez.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın firmasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- ACTUAL_DESPATCH_UNKNOWN (409) — İrsaliyenin fiili sevk zamanı bilinmiyor. Ne yapmalı: Belgenin tamamını reddetmek yerine kısmi kabul ya da ret yanıtı verin.
- ALREADY_REPLIED (409) — Belge zaten yanıtlandı. Ne yapmalı: Belgenin yanıt durumunu okuyun; aynı belge için yeni yanıt göndermeyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- DOCUMENT_NOT_SETTLED (409) — Belge henüz yanıtlanabilir durumda değil. Ne yapmalı: Belge "Kutuda" durumuna geçince isteği yineleyin.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken yanıt ve iptal işlemleri yapılamaz.
- REJECT_AFTER_ACTUAL_DESPATCH (409) — Fiili sevkten sonra tam ret yapılamaz. Ne yapmalı: Kısmi kabul ya da ret yanıtı verin; belgenin tamamı hatalıysa malı taşıyan taraf yeni bir e-İrsaliye düzenlemelidir.
- REPLY_IN_PROGRESS (409) — Belgede süren bir yanıt var. Ne yapmalı: Belgenin yanıt durumunu okuyun; açık yanıtı geri almak için yanıt iptal ucunu kullanın. Bu uçta: Eşzamanlı iki yanıt isteğinden geç kalan da bu yanıtı alır.
- WINDOW_EXPIRED (409) — İrsaliye yanıt süresi doldu. Ne yapmalı: Süresi geçmiş irsaliyeyle ilgili karşı tarafla doğrudan iletişime geçin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- NUMBERING_UNAVAILABLE (503) — Numaralama geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Gövdedeki `retryable` alanı false ise neden yapılandırma eksikliğidir (ör. irsaliye yanıtı serisi tanımlı değil) ve beklemek çözmez; `numberingReason` nedeni yazar.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Yanıtlanan irsaliyenin saklı belgesi yalnız 11 haneli (TCKN) taraf içeren irsaliyede okunur; okuma numara alınmadan önce yapılır.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: İrsaliye yanıtı iş akışı başlatılamadı; belgenin yanıt durumu geri alındı.
- XSLT_UNAVAILABLE (503) — Yanıt doğrulama hizmeti geçici olarak erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `workflowId` | `string` | evet | İrsaliye yanıtı iş akışının kimliği (belge başına tek). |
| `attempt` | `integer` | evet | Yanıt denemesi sırası (1'den başlar). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/receipt-reply" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "accept_all"
  }'
```

## Örnek yanıt

`HTTP 202`

```json
{
  "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "attempt": 1
}
```

Sayfa: https://docs.belgeniz.com/api/documents/receipt-reply/
