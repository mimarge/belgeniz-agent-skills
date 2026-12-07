# Düzeltme taslağı aç

`POST /v1/documents/{id}/correction-draft`

- İşlem kimliği: `postDocumentsByIdCorrectionDraft`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:draft` ya da `despatch:draft`
- Ortam: Test ve canlı
- Sayfa: /api/documents/correction-draft/

Gönderimi GİB'in içerik ya da imza reddiyle başarısız olmuş, portal taslağından doğmuş giden e-Fatura veya e-İrsaliye için düzeltme taslağı açar: kaynak taslağın içeriği, aynı ETTN, belge numarası boş, belge tarihi bugün. Belgenin açık düzeltme taslağı varsa yenisi açılmaz, o döner (200). Gövde okunmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Açık düzeltme taslağı zaten vardı. |
| 201 | Düzeltme taslağı açıldı. |

## Hatalar

- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Belgenin şubesi bu belge türünü gönderemiyor; düzeltilmiş belge aynı şubeden gönderilir.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Belgenin şubesinde, belge ailesinde hem taslak hem gönderim izni gerekir; gövdede eksik izin `permission` alanındadır.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimlik bozuksa ya da anahtarın belgeyi görme izni yoksa da döner.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin.
- DOCUMENT_SUPERSEDED (409) — Belgenin daha yeni bir kaydı var. Ne yapmalı: İşlemi yeni kayıt üzerinden yapın; kimliği görünüyorsa gövdedeki `supersededBy` alanında yazar. Bu uçta: Gövdedeki `supersededBy`, yerini alan kayıt anahtara görünüyorsa onun kimliğidir.
- DRAFT_UUID_TAKEN (409) — Bu ETTN ile belge zaten gönderilmiş. Ne yapmalı: Gönderilmiş belgeyi giden belgelerde bulun ya da yeni bir ETTN ile taslak oluşturun.
- NOT_CORRECTABLE (409) — Belge düzeltilerek yeniden gönderilemez. Ne yapmalı: Düzeltmeyi yalnız gönderimi başarısız olmuş giden e-Fatura ve e-İrsaliye için isteyin. Bu uçta: Yalnız gönderimi başarısız olmuş giden e-Fatura ve e-İrsaliye düzeltilebilir.
- NOT_CORRECTABLE_GIB (409) — GİB reddi düzeltme gerektirmiyor. Ne yapmalı: Gövdedeki GİB koduna bakın; içerik hatası değilse belgeyi düzeltmeden yeniden gönderin. Bu uçta: GİB reddi belgenin içeriğinden kaynaklanmıyorsa ya da hiç GİB kodu yoksa döner; gövdedeki `gibCode` son kodu verir.
- NOT_FROM_DRAFT (409) — Belge portal taslağından oluşturulmamış. Ne yapmalı: Belgeyi gönderdiğiniz sistemde düzeltip aynı ETTN ile yeniden gönderin. Bu uçta: API ile gönderilmiş belge, gönderildiği sistemde düzeltilip aynı ETTN ile yeniden gönderilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `draftId` | `string` | evet | Düzeltme taslağının kimliği. |
| `correctionOfDocumentId` | `string` | evet | Düzeltilen belgenin kimliği (istekteki `id`). |
| `existing` | `boolean` | evet | `true`: belgenin açık düzeltme taslağı zaten vardı, o döndü. |
| `warnings` | `object[]` | evet | Taslağı açarken gösterilecek uyarılar (tarih ve sevk anı düzeltmeleri). |
| `warnings.code` | `string` | evet | Değerler: `DESPATCH_TIME_ADJUSTED`, `DATE_REFRESHED`, `DATE_STALE_LOCKED` |
| `warnings.field` | `string` | evet | — |
| `warnings.message` | `string` | evet | — |
| `warnings.previous` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/correction-draft" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "draftId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "correctionOfDocumentId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "existing": true,
  "warnings": [
    {
      "code": "DESPATCH_TIME_ADJUSTED",
      "field": "örnek",
      "message": "örnek",
      "previous": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/correction-draft/
