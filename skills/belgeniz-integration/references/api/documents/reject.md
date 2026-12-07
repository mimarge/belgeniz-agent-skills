# Gelen faturayı reddet

`POST /v1/documents/{id}/reject`

- İşlem kimliği: `postDocumentsByIdReject`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:reply`
- Ortam: Test ve canlı
- Sayfa: /api/documents/reject/

Gelen ticari faturayı RED eder (gövde `reason` zorunlu). Kapılar KABUL ile aynıdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | Şube UUID. Yanıt her zaman belgenin kendi şubesinde yapılır; bu başlık işin şubesini seçmez. Başlık yalnız iki yerde etkilidir. Birincisi ortak doğrulamadır: değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtarın hiç şubesi yoksa 403 döner. İkincisi şube yazım kapısıdır: kapı etkin şube olarak bu başlıktaki şubeyi, başlık yoksa anahtarın varsayılan şubesini, o da yoksa anahtarın tek şubesini alır ve bu şube pasifse 409 döner. Bu yüzden anahtarın varsayılan şubesi pasifse, pasif olmayan bir şubedeki belgeye başlıksız gönderilen yanıt da 409 alır; anahtarın pasif olmayan bir şubesini bu başlıkla vermek bu engeli kaldırır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reason` | `string` | evet | Gerekçe metni; zorunlu ve yalnız boşluktan oluşamaz. Metin değilse ya da boşsa 400 döner. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Yanıt kabul edildi. |

## Hatalar

- EMPTY_REJECT_REASON (400) — Ret gerekçesi eksik. Ne yapmalı: Ret gerekçesini `reason` alanına yazın.
- INVALID_REASON (400) — Gerekçe geçersiz. Ne yapmalı: `reason` alanını uç belgesindeki kurala uyan bir metin olarak gönderin.
- INVALID_VKN (400) — VKN ya da TCKN geçersiz. Ne yapmalı: Belgedeki taraf kimliklerini denetleyin; veri onarımı için destekle iletişime geçin.
- PARTY_NAME_MISSING (400) — Tarafın adı bulunamadı. Ne yapmalı: Destekle iletişime geçin; tarafın kaydının onarılması gerekir.
- RECEIVER_VKN_MISSING (400) — Alıcının VKN/TCKN değeri yok. Ne yapmalı: Belgeye alıcının VKN ya da TCKN değerini ekleyin; kayıtlı bir belgede bu durum için destekle iletişime geçin.
- REPLY_SCHEMA_INVALID (400) — Üretilen yanıt doğrulanamadı. Ne yapmalı: Destekle iletişime geçin; yanıtlanan belgenin verisinin incelenmesi gerekir.
- SENDER_GB_NOT_REGISTERED (400) — Karşı tarafın gönderici etiketi yok. Ne yapmalı: Yanıtı karşı tarafa başka bir yolla iletin; karşı taraf etiketini açtığında isteği yineleyin. Bu uçta: Karşı taraf, yanıtlanan faturayı gönderen taraftır.
- SICIL_QUERY_REJECTED (400) — Sicil sorgusu reddedildi. Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- SOURCE_ALIAS_MISSING (400) — Belgenin zarf etiketleri eksik. Ne yapmalı: Destekle iletişime geçin.
- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Belgenin şubesinde yanıt için gereken yetenek yok; e-Fatura belgesinde bu, e-Fatura alma yeteneğidir.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: belge anahtarın şubelerinin dışında.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türüne yanıt izni yok; giden belgeler için yanıt izni tanımlı olmadığından onlar da bu yanıtı alır.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın. Bu uçta: Firmanın GİB hesapları kapandıysa firma ticari yanıt veremez.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın firmasında değil.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- ALREADY_REPLIED (409) — Belge zaten yanıtlandı. Ne yapmalı: Belgenin yanıt durumunu okuyun; aynı belge için yeni yanıt göndermeyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- DOCUMENT_NOT_SETTLED (409) — Belge henüz yanıtlanabilir durumda değil. Ne yapmalı: Belge "Kutuda" durumuna geçince isteği yineleyin. Bu uçta: Zarfı alınmış ama verdiğimiz sistem yanıtının GİB teyidi beklenen gelen belge de bu yanıtı alır.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken yanıt ve iptal işlemleri yapılamaz.
- NOT_COMMERCIAL (409) — Belge gelen ticari fatura değil. Ne yapmalı: İşlemi yalnız gelen ticari faturalarda kullanın.
- REPLY_IN_PROGRESS (409) — Belgede süren bir yanıt var. Ne yapmalı: Belgenin yanıt durumunu okuyun; açık yanıtı geri almak için yanıt iptal ucunu kullanın. Bu uçta: Eşzamanlı iki yanıt isteğinden geç kalan da bu yanıtı alır.
- REPLY_WINDOW_EXPIRED (409) — Yanıt süresi doldu. Ne yapmalı: Bu belgeye artık yanıt göndermeyin; gerekiyorsa karşı tarafla doğrudan iletişime geçin. Bu uçta: Süre zarfın alınma anından (zarf bağı yoksa belgenin kayıt anından) başlar ve İstanbul saatiyle sekizinci günün sonunda biter.
- RETURN_INVOICE_NOT_REPLYABLE (409) — İade faturası yanıtlanamaz. Ne yapmalı: İade faturalarına ticari yanıt göndermeyin. Bu uçta: İade grubu tipli faturalar (IADE, TEVKIFATIADE, YTBIADE, YTBTEVKIFATIADE) yanıtlanamaz.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi belge bağlamı okuma hatası; `Retry-After` başlığı taşımaz.
- GIB_USERLIST_UNAVAILABLE (503) — GİB sicil sorgusu geçici olarak yapılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Saklı belge yalnız 11 haneli (TCKN) taraf içeren faturada okunur; belgenin depo kaydı hiç yoksa yeniden deneme sonucu değiştirmez.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: Yanıt iş akışı başlatılamadı; belgenin yanıt durumu geri alındı.
- XSLT_UNAVAILABLE (503) — Yanıt doğrulama hizmeti geçici olarak erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `workflowId` | `string` | evet | Ticari yanıt iş akışının kimliği (belge başına tek; KABUL ve RED aynı kimliğe çarpar). |
| `attempt` | `integer` | evet | Yanıt denemesi sırası (1'den başlar). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/reject" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "reason": "örnek"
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

Sayfa: https://docs.belgeniz.com/api/documents/reject/
