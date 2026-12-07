# Taslakları listele

`GET /v1/edocuments/drafts`

- İşlem kimliği: `getEdocumentsDrafts`
- Alan: Taslaklar
- Kademe: Temel
- Gereken izin: `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/list/

Taslakları listeler (varsayılan yalnız açık taslaklar; süzgeç, sıralama, imleç ya da sayfa ile sayfalama).

Belge tarihi penceresi verilmezse son 3 yıl taranır. `status=all` açık, dönüşmüş ve iptal taslakları getirir; örnek belgeler yalnız `status=sample` ile listelenir. `assignee=me` API anahtarında boş liste döner (anahtar bir kişi olmadığından kendine atanmış taslağı yoktur). `branch_scope=active` (varsayılan) yalnız etkin şubeyi, `branch_scope=all` anahtarın erişebildiği bütün şubeleri tarar; `all` ile `branchId` birlikte verilemez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `status` | query | `string` | hayır | — |
| `type` | query | `string` | hayır | — |
| `documentType` | query | `string` | hayır | — |
| `profile` | query | `string` | hayır | — |
| `invoice_type` | query | `string` | hayır | — |
| `issued_from` | query | `string` | hayır | — |
| `issued_to` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `customer_vkn` | query | `string` | hayır | — |
| `amount_from` | query | `string` | hayır | — |
| `amount_to` | query | `string` | hayır | — |
| `currency` | query | `string` | hayır | — |
| `sort` | query | `string` | hayır | — |
| `order` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `page` | query | `integer` | hayır | — |
| `branchId` | query | `string` | hayır | — |
| `updated_before` | query | `string` | hayır | — |
| `issue_date_before` | query | `string` | hayır | — |
| `branch_scope` | query | `string` | hayır | — |
| `assignee` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taslak sayfası (öğelerde `document` gövdesi yok). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- PAGE_TOO_DEEP (400) — Sayfa çok derin. Ne yapmalı: Derin sayfalar için imleçle sayfalamayı kullanın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: verilen `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Verilen `branchId` firmada yok.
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
| `data.drafts` | `object[]` | evet | — |
| `data.drafts.id` | `string` | evet | — |
| `data.drafts.branchId` | `string` | evet | — |
| `data.drafts.lock` | `object \| null` | evet | Kilit bilgisi (document-gate.ts lockInfoOf); kilitsizse null. |
| `data.drafts.lock.lockedAt` | `string` | hayır | — |
| `data.drafts.lock.lockedBy` | `object` | hayır | — |
| `data.drafts.lock.lockedBy.id` | `string` | evet | — |
| `data.drafts.lock.lockedBy.name` | `string \| null` | evet | — |
| `data.drafts.assigneeUserId` | `string \| null` | evet | — |
| `data.drafts.assigneeName` | `string \| null` | evet | — |
| `data.drafts.tags` | `object[]` | evet | — |
| `data.drafts.tags.id` | `string` | evet | — |
| `data.drafts.tags.name` | `string` | evet | — |
| `data.drafts.tags.color` | `string` | evet | — |
| `data.drafts.documentType` | `string` | evet | Taslağın belge türü. Belge türü: FATURA \| IRSALIYE \| SMM \| MM (isteğe bağlı). Verilmezse `document.profile`dan çözülür (fatura profilleri → FATURA; TEMELIRSALIYE/HKSIRSALIYE/IDISIRSALIYE → IRSALIYE; EARSIVBELGE → gövde anahtarından: `supplier` → SMM, `issuer`/`producer` → MM). Profil de yoksa FATURA. Tür ile profil çelişirse 400 DOCUMENT_TYPE_CONFLICT; tanınmayan değer (eski EFATURA/EARSIV/… adları dahil) de 400 ile reddedilir (kodlar ucun hata listesinde). Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `data.drafts.channel` | `string \| null` | evet | Gönderim kanalı; yalnız gönderilmiş (CONVERTED) taslakta dolu (gerçek belgenin kanalı), aksi hâlde null. Kanal gönderimde alıcının GİB sicilinden çözülür. |
| `data.drafts.uuid` | `string` | evet | Taslağın ETTN değeri (küçük harf). |
| `data.drafts.serieId` | `string \| null` | evet | — |
| `data.drafts.seriePrefix` | `string \| null` | evet | — |
| `data.drafts.templateId` | `string \| null` | evet | — |
| `data.drafts.label` | `string \| null` | evet | — |
| `data.drafts.version` | `integer` | evet | — |
| `data.drafts.status` | `string` | evet | OPEN \| SAMPLE \| CONVERTED \| DISCARDED |
| `data.drafts.convertedDocumentId` | `string \| null` | evet | — |
| `data.drafts.sourceSample` | `object \| null` | evet | Taslağın üretildiği örnek belge (yoksa null). |
| `data.drafts.sourceSample.id` | `string` | hayır | — |
| `data.drafts.sourceSample.exists` | `boolean` | hayır | — |
| `data.drafts.sourceSample.label` | `string \| null` | hayır | — |
| `data.drafts.createdBy` | `string` | evet | — |
| `data.drafts.updatedBy` | `string` | evet | — |
| `data.drafts.createdAt` | `string` | evet | — |
| `data.drafts.updatedAt` | `string` | evet | — |
| `data.drafts.customerName` | `string \| null` | evet | — |
| `data.drafts.customerVkn` | `string \| null` | evet | — |
| `data.drafts.payableTotal` | `string \| null` | evet | — |
| `data.drafts.currencyCode` | `string \| null` | evet | — |
| `data.drafts.profile` | `string \| null` | evet | — |
| `data.drafts.invoiceType` | `string \| null` | evet | — |
| `data.drafts.issueDate` | `string \| null` | evet | Belge tarihi (ISO gün). |
| `data.drafts.sendable` | `object` | evet | Türev: taslak bu hâliyle gönderilebilir mi (draft-sendability.ts); gönderilemezse tek cümlelik sebep. |
| `data.drafts.sendable.ok` | `boolean` | evet | — |
| `data.drafts.sendable.reason` | `string \| null` | evet | — |
| `data.page` | `object` | evet | — |
| `data.page.limit` | `integer` | evet | — |
| `data.page.page` | `integer` | evet | — |
| `data.page.hasMore` | `boolean` | evet | — |
| `data.page.nextCursor` | `string \| null` | evet | — |
| `data.page.total` | `object` | evet | — |
| `data.page.total.value` | `integer` | evet | — |
| `data.page.total.relation` | `string` | evet | Değerler: `eq`, `gte` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/edocuments/drafts" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "data": {
    "drafts": [
      {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "lock": {},
        "assigneeUserId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "assigneeName": "örnek",
        "tags": [],
        "documentType": "FATURA",
        "channel": "EFATURA",
        "uuid": "örnek",
        "serieId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "seriePrefix": "örnek",
        "templateId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
      }
    ],
    "page": {
      "limit": 1,
      "page": 1,
      "hasMore": true,
      "nextCursor": "örnek",
      "total": {
        "value": 1,
        "relation": "eq"
      }
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/list/
