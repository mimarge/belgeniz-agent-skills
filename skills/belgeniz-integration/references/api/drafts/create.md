# Taslak oluştur

`POST /v1/edocuments/drafts`

- İşlem kimliği: `postEdocumentsDrafts`
- Alan: Taslaklar
- Kademe: Temel
- Gereken izin: `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/create/

Yeni taslak (ya da `status: SAMPLE` ile örnek belge) oluşturur. Tür (FATURA | IRSALIYE | SMM | MM): verilen `documentType`, yoksa gövdedeki profilden çözülen tür, o da yoksa FATURA. `liability` kaldırıldı (400 PARAM_REMOVED); kanal gönderimde alıcının GİB sicilinden çözülür. Gövdedeki geçerli `document.uuid` ETTN olarak korunur (örnekte sunucu üretir); geçersizse yenisi üretilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentType` | `string` | hayır | — |
| `document` | `object` | evet | — |
| `senderAlias` | `string` | hayır | — |
| `receiverAlias` | `string` | hayır | — |
| `serieId` | `string \| null` | hayır | — |
| `templateId` | `string \| null` | hayır | — |
| `seriePrefix` | `string \| null` | hayır | — |
| `label` | `string \| null` | hayır | — |
| `branchId` | `string` | hayır | — |
| `status` | `string` | hayır | Değerler: `OPEN`, `SAMPLE` |
| `sourceSampleId` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 201 | Taslak oluşturuldu. |

## Hatalar

- ALIAS_CONFLICT (400) — Posta kutusu etiketi iki yerde farklı verildi. Ne yapmalı: Etiketi yalnız bir yerde verin ya da iki yerde aynı yazın; hatalı alan gövdedeki `field` alanında yazar. Bu uçta: Üst düzey `senderAlias`/`receiverAlias` ile gövdedeki taraf etiketi farklı; yalnız birini verin.
- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- DOCUMENT_TYPE_CONFLICT (400) — Belge türü profille uyuşmuyor. Ne yapmalı: Belge türünü profile uygun verin ya da `documentType` alanını çıkarıp türü profilden belirletin. Bu uçta: Belge türü ile gövdedeki profil (e-SMM/e-MM'de taraf alanı) farklı aileyi gösteriyor.
- DOCUMENT_TYPE_INVALID (400) — Belge türü geçersiz. Ne yapmalı: Belge türünü uç belgesindeki değerlerden biriyle gönderin ya da alanı çıkarın. Bu uçta: Belge türü `FATURA`, `IRSALIYE`, `SMM` ya da `MM` olmalı; verilmezse türü profil ve gövde belirler.
- DOCUMENT_TYPE_UNDETERMINED (400) — Belge türü belirlenemedi. Ne yapmalı: Belge türünü `documentType` alanında açıkça verin ya da gövdede türü belirleyen taraf alanlarından yalnız birini doldurun. Bu uçta: `EARSIVBELGE` profilinde tür gövdeden çıkarılamadı: `supplier` ya da `issuer` alanından yalnız biri olmalı.
- PARAM_REMOVED (400) — Alan kaldırıldı. Ne yapmalı: Kaldırılan alanı gövdeden çıkarın. Bu uçta: Emekli `liability` alanı verildi; kanal gönderimde alıcının GİB sicilinden çözülür.
- SAMPLE_TYPE_NOT_SUPPORTED (400) — Örnek belge bu türde kullanılamaz. Ne yapmalı: Örneği bir fatura türünde oluşturun ya da kaydı olağan taslak olarak tutun.
- SENDER_TAX_ID_MISMATCH (400) — Gönderici vergi numarası firmanınkinden farklı. Ne yapmalı: Gönderici vergi numarası alanını boş bırakın ya da firmanın kendi VKN/TCKN değerini yazın. Bu uçta: Gövdedeki gönderici vergi numarası firmanın vergi numarasından farklı; gönderici her zaman firmanın kendisidir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- BRANCH_CAPABILITY_MISSING (403) — Şubenin bu belge türü için yeteneği yok. Ne yapmalı: Portalda şubenin belge türü yetkilerini düzenleyin ya da yetkili bir şubeyle isteği yineleyin. Bu uçta: Şube bu belge türünü gönderemiyorsa taslağı da oluşturulamaz.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Şube yazım kapısının yanıtı: isteğin etkin şubesi ya da taslağın kendi şubesi pasif.
- DRAFT_UUID_SAMPLE (409) — ETTN bir örnek belgeye ait. Ne yapmalı: Gövdedeki ETTN'i kaldırın ya da yeni bir ETTN verin.
- DRAFT_UUID_TAKEN (409) — Bu ETTN ile belge zaten gönderilmiş. Ne yapmalı: Gönderilmiş belgeyi giden belgelerde bulun ya da yeni bir ETTN ile taslak oluşturun.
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
| `data` | `object` | evet | — |
| `data.id` | `string` | evet | — |
| `data.branchId` | `string` | evet | — |
| `data.lock` | `object \| null` | evet | Kilit bilgisi (document-gate.ts lockInfoOf); kilitsizse null. |
| `data.lock.lockedAt` | `string` | hayır | — |
| `data.lock.lockedBy` | `object` | hayır | — |
| `data.lock.lockedBy.id` | `string` | evet | — |
| `data.lock.lockedBy.name` | `string \| null` | evet | — |
| `data.assigneeUserId` | `string \| null` | evet | — |
| `data.assigneeName` | `string \| null` | evet | — |
| `data.tags` | `object[]` | evet | — |
| `data.tags.id` | `string` | evet | — |
| `data.tags.name` | `string` | evet | — |
| `data.tags.color` | `string` | evet | — |
| `data.documentType` | `string` | evet | Taslağın belge türü. Belge türü: FATURA \| IRSALIYE \| SMM \| MM (isteğe bağlı). Verilmezse `document.profile`dan çözülür (fatura profilleri → FATURA; TEMELIRSALIYE/HKSIRSALIYE/IDISIRSALIYE → IRSALIYE; EARSIVBELGE → gövde anahtarından: `supplier` → SMM, `issuer`/`producer` → MM). Profil de yoksa FATURA. Tür ile profil çelişirse 400 DOCUMENT_TYPE_CONFLICT; tanınmayan değer (eski EFATURA/EARSIV/… adları dahil) de 400 ile reddedilir (kodlar ucun hata listesinde). Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `data.channel` | `string \| null` | evet | Gönderim kanalı; yalnız gönderilmiş (CONVERTED) taslakta dolu (gerçek belgenin kanalı), aksi hâlde null. Kanal gönderimde alıcının GİB sicilinden çözülür. |
| `data.document` | `any` | evet | Taslak gövdesi (JSON; içerik şemayla denetlenmez). |
| `data.uuid` | `string` | evet | Taslağın ETTN değeri (küçük harf). |
| `data.serieId` | `string \| null` | evet | — |
| `data.seriePrefix` | `string \| null` | evet | — |
| `data.templateId` | `string \| null` | evet | — |
| `data.label` | `string \| null` | evet | — |
| `data.version` | `integer` | evet | — |
| `data.status` | `string` | evet | OPEN \| SAMPLE \| CONVERTED \| DISCARDED |
| `data.convertedDocumentId` | `string \| null` | evet | — |
| `data.sourceSample` | `object \| null` | evet | Taslağın üretildiği örnek belge (yoksa null). |
| `data.sourceSample.id` | `string` | hayır | — |
| `data.sourceSample.exists` | `boolean` | hayır | — |
| `data.sourceSample.label` | `string \| null` | hayır | — |
| `data.createdBy` | `string` | evet | — |
| `data.updatedBy` | `string` | evet | — |
| `data.createdAt` | `string` | evet | — |
| `data.updatedAt` | `string` | evet | — |
| `data.customerName` | `string \| null` | evet | — |
| `data.customerVkn` | `string \| null` | evet | — |
| `data.payableTotal` | `string \| null` | evet | — |
| `data.currencyCode` | `string \| null` | evet | — |
| `data.profile` | `string \| null` | evet | — |
| `data.invoiceType` | `string \| null` | evet | — |
| `data.issueDate` | `string \| null` | evet | Belge tarihi (ISO gün). |
| `data.sendable` | `object` | evet | Türev: taslak bu hâliyle gönderilebilir mi (draft-sendability.ts); gönderilemezse tek cümlelik sebep. |
| `data.sendable.ok` | `boolean` | evet | — |
| `data.sendable.reason` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/edocuments/drafts" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "document": {}
  }'
```

## Örnek yanıt

`HTTP 201`

```json
{
  "data": {
    "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "lock": {
      "lockedAt": "2026-12-01T09:00:00Z",
      "lockedBy": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek"
      }
    },
    "assigneeUserId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "assigneeName": "örnek",
    "tags": [
      {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek",
        "color": "örnek"
      }
    ],
    "documentType": "FATURA",
    "channel": "EFATURA",
    "document": "örnek",
    "uuid": "örnek",
    "serieId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "seriePrefix": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/create/
