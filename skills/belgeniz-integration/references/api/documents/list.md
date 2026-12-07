# Belgeleri listele

`GET /v1/documents`

- İşlem kimliği: `getDocuments`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/list/

Belgeleri listeler (giden/gelen; süzgeç, sıralama, imleç ya da sayfa ile sayfalama).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `direction` | query | `string` | hayır | — |
| `type` | query | `string[]` | evet | — |
| `issued_from` | query | `string` | hayır | — |
| `issued_to` | query | `string` | hayır | — |
| `status` | query | `string[]` | hayır | — |
| `reply_status` | query | `string[]` | hayır | — |
| `reply_deadline` | query | `string` | hayır | — |
| `gib_cancellation` | query | `string[]` | hayır | — |
| `return_state` | query | `string[]` | hayır | — |
| `despatch_invoice` | query | `string[]` | hayır | — |
| `profile` | query | `string` | hayır | — |
| `q` | query | `string` | hayır | — |
| `number` | query | `string` | hayır | — |
| `ettn` | query | `string` | hayır | — |
| `counterparty_vkn` | query | `string` | hayır | — |
| `read` | query | `string` | hayır | Okunma süzgeci: any = herhangi bir kullanıcı okumuş, none = kimse okumamış, me / not_me = isteği yapan kullanıcı okumuş / okumamış. me ve not_me kullanıcı oturumu ister; API anahtarıyla 400 VALIDATION_ERROR. |
| `printed` | query | `string` | hayır | Yazdırılma süzgeci: any = herhangi bir kullanıcı yazdırmış, none = kimse yazdırmamış, me / not_me = isteği yapan kullanıcı yazdırmış / yazdırmamış. me ve not_me kullanıcı oturumu ister; API anahtarıyla 400 VALIDATION_ERROR. |
| `archived` | query | `string` | hayır | — |
| `erp` | query | `string` | hayır | — |
| `folder` | query | `string` | hayır | — |
| `party` | query | `string` | hayır | — |
| `foldered` | query | `string` | hayır | — |
| `tags` | query | `string` | hayır | — |
| `amount_from` | query | `string` | hayır | — |
| `amount_to` | query | `string` | hayır | — |
| `currency` | query | `string` | hayır | — |
| `match` | query | `string` | hayır | — |
| `sort` | query | `string` | hayır | — |
| `order` | query | `string` | hayır | — |
| `limit` | query | `integer` | hayır | — |
| `cursor` | query | `string` | hayır | — |
| `page` | query | `integer` | hayır | — |
| `view` | query | `string` | hayır | — |
| `total` | query | `string` | hayır | — |
| `branch_scope` | query | `string` | hayır | — |
| `exclude_branches` | query | `string` | hayır | — |
| `branches` | query | `string` | hayır | — |
| `ids` | query | `string` | hayır | — |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belge sayfası. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Yalnız şube dökümü istendiğinde ve etkin şube belirlenemediğinde döner.
- CURSOR_INVALID (400) — Sayfalama imleci geçersiz. Ne yapmalı: İmleci önceki sayfanın yanıtından aynen alın ya da ilk sayfadan başlayın.
- PAGE_TOO_DEEP (400) — Sayfa çok derin. Ne yapmalı: Derin sayfalar için imleçle sayfalamayı kullanın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma geneli döküm anahtarda firma yönetimi yetkisi ister.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Belge listesi okumaları firma başına dakikalık kotayla sınırlıdır.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- READ_POOL_BUSY (503) — Okuma kapasitesi geçici olarak dolu. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Yalnız döküm (`scope`) istendiğinde oluşabilir.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.lock` | `object \| null` | evet | Belge kilidi (kilitsizse null). |
| `items.lock.locked_at` | `string` | hayır | — |
| `items.lock.locked_by` | `object` | hayır | — |
| `items.lock.locked_by.id` | `string` | evet | — |
| `items.lock.locked_by.name` | `string \| null` | evet | — |
| `items.id` | `string` | evet | — |
| `items.ettn` | `string` | evet | — |
| `items.number` | `string \| null` | evet | — |
| `items.type` | `string` | evet | Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `items.direction` | `string` | evet | Değerler: `in`, `out` |
| `items.profile` | `string \| null` | evet | — |
| `items.issue_date` | `string \| null` | evet | YYYY-MM-DD. |
| `items.created_at` | `string` | evet | — |
| `items.delivered_at` | `string \| null` | evet | — |
| `items.counterparty` | `object` | evet | — |
| `items.counterparty.vkn` | `string \| null` | evet | — |
| `items.counterparty.title` | `string \| null` | evet | — |
| `items.counterparty.party_id` | `string \| null` | evet | — |
| `items.amount` | `object` | evet | — |
| `items.amount.payable` | `string \| null` | evet | — |
| `items.amount.currency` | `string \| null` | evet | — |
| `items.amount.paid` | `string \| null` | evet | — |
| `items.amount.vat_total` | `string \| null` | evet | — |
| `items.amount.tax_total` | `string \| null` | evet | — |
| `items.status` | `object` | evet | — |
| `items.status.code` | `string` | evet | — |
| `items.status.label` | `string` | evet | — |
| `items.status.summary` | `string` | evet | Üç değerli özet: bekliyor / başarılı / başarısız. Giden belgede "başarılı" ancak GİB zarfı kapandığında (1300) döner; alıcıya iletilmiş ama zarfı henüz kapanmamış belge "bekliyor" sayılır. Değerler: `pending`, `successful`, `failed` |
| `items.status.description` | `string` | evet | — |
| `items.status.gib` | `object \| null` | evet | — |
| `items.status.gib.envelope_id` | `string` | hayır | — |
| `items.status.gib.envelope_status` | `string` | hayır | — |
| `items.status.gib.envelope_status_label` | `string` | hayır | — |
| `items.status.gib.code` | `integer \| null` | hayır | GİB durum kodu. |
| `items.status.gib.description` | `string \| null` | hayır | — |
| `items.status.gib.attempt` | `integer \| null` | hayır | — |
| `items.status.gib.sender_alias` | `string \| null` | hayır | — |
| `items.status.gib.receiver_alias` | `string \| null` | hayır | — |
| `items.status.timeline` | `object` | evet | — |
| `items.status.timeline.created_at` | `string` | evet | — |
| `items.status.timeline.delivered_at` | `string \| null` | evet | — |
| `items.report` | `object \| null` | evet | e-Arşiv rapor düzlemi (raporlanmamışsa null). |
| `items.report.kind` | `string` | hayır | Değerler: `ISSUE`, `CANCEL` |
| `items.report.batch_id` | `string` | hayır | — |
| `items.report.report_no` | `string` | hayır | — |
| `items.report.section_no` | `integer \| null` | hayır | — |
| `items.report.period_date` | `string` | hayır | — |
| `items.report.state` | `integer \| null` | hayır | — |
| `items.report.state_label` | `string` | hayır | — |
| `items.report.summary` | `string` | hayır | Üç değerli özet: bekliyor / başarılı / başarısız. Giden belgede "başarılı" ancak GİB zarfı kapandığında (1300) döner; alıcıya iletilmiş ama zarfı henüz kapanmamış belge "bekliyor" sayılır. Değerler: `pending`, `successful`, `failed` |
| `items.reply` | `object \| null` | evet | Yanıt düzlemi (düzlem kapalı ve yanıt yoksa null). |
| `items.reply.status` | `string` | hayır | — |
| `items.reply.label` | `string` | hayır | — |
| `items.reply.reason` | `string \| null` | hayır | — |
| `items.reply.deadline` | `string \| null` | hayır | — |
| `items.reply.derived` | `boolean` | hayır | — |
| `items.reply.commercial` | `boolean` | hayır | — |
| `items.reply.envelope` | `object \| null` | hayır | — |
| `items.reply.envelope.envelope_id` | `string` | hayır | — |
| `items.reply.envelope.envelope_status` | `string` | hayır | — |
| `items.reply.envelope.envelope_status_label` | `string` | hayır | — |
| `items.reply.envelope.code` | `integer \| null` | hayır | — |
| `items.reply.envelope.description` | `string \| null` | hayır | — |
| `items.reply.envelope.sent_at` | `string \| null` | hayır | — |
| `items.reply.envelope.created_at` | `string \| null` | hayır | — |
| `items.reply.envelope.sender_alias` | `string \| null` | hayır | — |
| `items.reply.envelope.receiver_alias` | `string \| null` | hayır | — |
| `items.reply.envelope.decision` | `string \| null` | hayır | — |
| `items.reply.cancellable` | `boolean` | hayır | — |
| `items.gib_cancellation` | `object \| null` | evet | En güncel GİB iptal portalı talebi (yoksa null). |
| `items.gib_cancellation.state` | `string` | hayır | — |
| `items.gib_cancellation.role` | `string \| null` | hayır | — |
| `items.gib_cancellation.requested_at` | `string \| null` | hayır | — |
| `items.customs` | `object \| null` | evet | İhracat gümrük (GTB) onayı düzlemi — yalnız GTB'ye yönlenen GİDEN belgede (IHRACAT, YOLCUBERABERFATURA, alıcısı GTB olan OZELFATURA); öteki belgelerde null. |
| `items.customs.status` | `string` | hayır | Gümrük (GTB) onayının durumu: henüz gönderilmedi, gümrüğe iletiliyor, gümrük onayı bekleniyor, onaylandı ya da reddedildi. Değerlerin anlamı sözleşme belgesindedir. Değerler: `NOT_SENT`, `IN_TRANSIT`, `AWAITING`, `ACCEPTED`, `REJECTED` |
| `items.customs.refNo` | `string \| null` | hayır | GTB referans numarası (GTB yanıtındaki ham metin). |
| `items.customs.gcbRegistrationNo` | `string \| null` | hayır | GÇB tescil numarası (ham metin). |
| `items.customs.actualExportDate` | `string \| null` | hayır | Fiili ihracat tarihi — GTB'nin gönderdiği HAM metin, biçim garantisi yok. |
| `items.customs.reason` | `string \| null` | hayır | Ret gerekçesi; yalnız REJECTED'da dolu olabilir. |
| `items.marks` | `object` | evet | — |
| `items.marks.read_by` | `string[]` | evet | — |
| `items.marks.printed_by` | `string[]` | evet | — |
| `items.marks.archived` | `boolean` | evet | — |
| `items.marks.erp` | `boolean` | evet | — |
| `items.folder` | `object \| null` | evet | — |
| `items.folder.id` | `string` | hayır | — |
| `items.folder.name` | `string` | hayır | — |
| `items.tags` | `object[]` | evet | — |
| `items.tags.id` | `string` | evet | — |
| `items.tags.name` | `string` | evet | — |
| `items.tags.color` | `string` | evet | — |
| `items.branch_resolved_by` | `string \| null` | evet | — |
| `items.branch_id` | `string` | evet | — |
| `items.series_branch` | `object \| null` | evet | — |
| `items.series_branch.id` | `string` | hayır | — |
| `items.series_branch.name` | `string` | hayır | — |
| `items.return_summary` | `object \| null` | evet | — |
| `items.return_summary.returns` | `object \| null` | hayır | — |
| `items.return_summary.returns.state` | `string` | hayır | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `items.return_summary.returns.state_label` | `string` | hayır | — |
| `items.return_summary.returns.count` | `integer` | hayır | — |
| `items.return_summary.returned_by` | `object \| null` | hayır | — |
| `items.return_summary.returned_by.state` | `string` | hayır | Değerler: `RETURNED`, `IN_PROGRESS`, `DEAD` |
| `items.return_summary.returned_by.state_label` | `string` | hayır | — |
| `items.return_summary.returned_by.count` | `integer` | hayır | — |
| `items.despatch_invoice` | `object \| null` | evet | — |
| `items.despatch_invoice.state` | `string` | hayır | Değerler: `INVOICED`, `IN_PROGRESS`, `DEAD` |
| `items.despatch_invoice.state_label` | `string` | hayır | — |
| `items.despatch_invoice.count` | `integer` | hayır | — |
| `items.doc` | `any` | hayır | Yalnız `view=full`: belge JSON gövdesi (yoksa null). |
| `page` | `object` | evet | — |
| `page.limit` | `integer` | evet | — |
| `page.has_more` | `boolean` | evet | — |
| `page.next_cursor` | `string` | hayır | — |
| `page.page` | `integer` | hayır | — |
| `page.total` | `object` | hayır | — |
| `page.total.kind` | `string` | evet | Değerler: `estimate`, `exact` |
| `page.total.value` | `number` | evet | — |
| `foldered` | `object` | hayır | — |
| `foldered.total` | `integer` | evet | — |
| `foldered.folders` | `object[]` | evet | — |
| `foldered.folders.id` | `string` | evet | — |
| `foldered.folders.name` | `string` | evet | — |
| `foldered.folders.count` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents?type=efatura" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "lock": {
        "locked_at": "2026-12-01T09:00:00Z",
        "locked_by": {}
      },
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "number": "örnek",
      "type": "efatura",
      "direction": "in",
      "profile": "örnek",
      "issue_date": "örnek",
      "created_at": "2026-12-01T09:00:00Z",
      "delivered_at": "2026-12-01T09:00:00Z",
      "counterparty": {
        "vkn": "örnek",
        "title": "örnek",
        "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
      },
      "amount": {
        "payable": "örnek",
        "currency": "TRY",
        "paid": "örnek",
        "vat_total": "örnek",
        "tax_total": "örnek"
      }
    }
  ],
  "page": {
    "limit": 1,
    "has_more": true,
    "next_cursor": "örnek",
    "page": 1,
    "total": {
      "kind": "estimate",
      "value": 1
    }
  },
  "foldered": {
    "total": 1,
    "folders": [
      {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "name": "örnek",
        "count": 1
      }
    ]
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/list/
