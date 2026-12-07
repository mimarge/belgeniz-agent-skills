# Tek taslağı getir

`GET /v1/edocuments/drafts/{id}`

- İşlem kimliği: `getEdocumentsDraftsById`
- Alan: Taslaklar
- Kademe: Temel
- Gereken izin: `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/get/

Tek taslağı gövdesiyle döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Taslağın kimliği (UUID). |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taslak. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
- DRAFT_NOT_FOUND (404) — Taslak bulunamadı. Ne yapmalı: Taslak kimliğini taslak listesinden alın ve doğru şubeyi seçin. Bu uçta: Taslak anahtarın erişebildiği başka bir şubedeyse 409 döner.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Taslak var, ancak anahtarın bu belge türünü görme izni yok.
- DRAFT_OTHER_BRANCH (409) — Taslak başka bir şubede. Ne yapmalı: İsteği yanıttaki şube kimliğiyle (`X-Branch` başlığı ya da `branchId`) yineleyin. Bu uçta: Taslağın şubesi yanıt gövdesindeki `branchId` alanında yazar.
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
curl "https://api-sandbox.belgeniz.com/v1/edocuments/drafts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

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

Sayfa: https://docs.belgeniz.com/api/drafts/get/
