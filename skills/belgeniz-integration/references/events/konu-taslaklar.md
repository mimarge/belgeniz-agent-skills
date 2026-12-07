# Webhook olayları — Taslaklar

Zarf ve imza: [events-index.md](../events-index.md)

### `draft.created`

- Ad: Taslak oluşturuldu
- Ne zaman: Yeni bir belge taslağı oluşturulduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `draftId` | `string` | hayır | Taslak kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `profile` | `string \| null` | hayır | Profil |
| `invoiceType` | `string \| null` | hayır | Fatura tipi |
| `payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `currencyCode` | `string \| null` | hayır | Para birimi |
| `draft` | `object` | hayır | Taslak |
| `draft.id` | `string` | hayır | Taslak kimliği |
| `draft.documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `draft.status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `draft.profile` | `string \| null` | hayır | Profil |
| `draft.invoiceType` | `string \| null` | hayır | Fatura tipi |
| `draft.payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `draft.currencyCode` | `string \| null` | hayır | Para birimi |
| `draft.issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `draft.createdAt` | `string \| null` | hayır | Oluşturma zamanı |
| `draft.updatedAt` | `string \| null` | hayır | Son düzenleme zamanı |
| `draft.locked` | `boolean` | hayır | Kilitli |
| `draft.assigneeUserId` | `string \| null` | hayır | Atanan kişi |
| `draft.createdBy` | `string \| null` | hayır | Hazırlayan |
| `draft.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "draft.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "draftId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "documentType": "efatura",
    "status": "OPEN",
    "profile": "TICARIFATURA",
    "invoiceType": "SATIS",
    "payableTotal": "1180.00",
    "currencyCode": "TRY",
    "draft": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `draft.converted`

- Ad: Taslak belgeye dönüştü (gönderildi)
- Ne zaman: Bir taslaktan belge oluşturulup gönderildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `draftId` | `string` | hayır | Taslak kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `profile` | `string \| null` | hayır | Profil |
| `invoiceType` | `string \| null` | hayır | Fatura tipi |
| `documentId` | `string \| null` | hayır | Belge kimliği |
| `createdBy` | `string \| null` | hayır | Hazırlayan |
| `byCreator` | `boolean` | hayır | Hazırlayan gönderdi |
| `document` | `object` | hayır | Belge |
| `document.id` | `string` | hayır | Belge kimliği |
| `document.ettn` | `string` | hayır | ETTN |
| `document.number` | `string \| null` | hayır | Belge numarası |
| `document.type` | `any` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `document.direction` | `any` | hayır | Yön Değerler: `in`, `out` |
| `document.status` | `string` | hayır | Durum Değerler: `RECEIVED`, `AWAITING_NUMBERING`, `AWAITING_SIGNATURE`, `PROCESSING`, `SENT`, `SENT_TO_GIB`, `SENT_TO_RECEIVER`, `DELIVERED`, `REPORTED`, `FAILED`, `SEND_FAILED`, `CANCELLED` |
| `document.issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `document.total` | `string \| null` | hayır | Tutar |
| `document.currency` | `string \| null` | hayır | Para birimi |
| `document.counterparty` | `object` | hayır | Karşı taraf |
| `document.counterparty.name` | `string \| null` | hayır | Ünvan / ad |
| `document.counterparty.vkn` | `string \| null` | hayır | VKN / TCKN |
| `document.branchId` | `string` | hayır | Şube |
| `document.folderId` | `string \| null` | hayır | Klasör |
| `document.tags` | `string[]` | hayır | Etiketler |
| `document.profile` | `string \| null` | hayır | Profil |
| `document.marks` | `object` | hayır | İşaretler |
| `document.marks.readBy` | `any` | hayır | Okundu Değerler: `any`, `none` |
| `document.marks.printedBy` | `any` | hayır | Yazdırıldı Değerler: `any`, `none` |
| `document.marks.archived` | `boolean` | hayır | Arşivde |
| `document.marks.erp` | `boolean` | hayır | ERP’ye aktarıldı |
| `document.replyStatus` | `string \| null` | hayır | Yanıt durumu Değerler: `NONE`, `AWAITING`, `REPLY_IN_PROGRESS`, `ACCEPTED`, `REJECTED`, `RETURNED`, `PARTIAL`, `DEEMED_ACCEPTED` |
| `document.replyReason` | `string \| null` | hayır | Yanıt gerekçesi |
| `document.replyCutoff` | `string \| null` | hayır | Yanıt son günü |
| `document.locked` | `boolean` | hayır | Kilitli |
| `document.replyDeadline` | `string \| null` | hayır | Yanıt son günü (liste) |
| `document.lines` | `any[]` | hayır | Belge satırları |
| `draft` | `object` | hayır | Taslak |
| `draft.id` | `string` | hayır | Taslak kimliği |
| `draft.documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `draft.status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `draft.profile` | `string \| null` | hayır | Profil |
| `draft.invoiceType` | `string \| null` | hayır | Fatura tipi |
| `draft.payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `draft.currencyCode` | `string \| null` | hayır | Para birimi |
| `draft.issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `draft.createdAt` | `string \| null` | hayır | Oluşturma zamanı |
| `draft.updatedAt` | `string \| null` | hayır | Son düzenleme zamanı |
| `draft.locked` | `boolean` | hayır | Kilitli |
| `draft.assigneeUserId` | `string \| null` | hayır | Atanan kişi |
| `draft.createdBy` | `string \| null` | hayır | Hazırlayan |
| `draft.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "draft.converted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "draftId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "documentType": "efatura",
    "profile": "TICARIFATURA",
    "invoiceType": "SATIS",
    "documentId": "00000000-0000-4000-8000-000000000000",
    "createdBy": "00000000-0000-4000-8000-000000000000",
    "byCreator": false,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "draft": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `draft.lock_changed`

- Ad: Taslak kilidi değişti
- Ne zaman: Bir taslak kilitlendiğinde ya da kilidi açıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `draftId` | `string` | hayır | Taslak kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `to` | `string \| null` | hayır | Kilit durumu Değerler: `locked`, `unlocked` |
| `draft` | `object` | hayır | Taslak |
| `draft.id` | `string` | hayır | Taslak kimliği |
| `draft.documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `draft.status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `draft.profile` | `string \| null` | hayır | Profil |
| `draft.invoiceType` | `string \| null` | hayır | Fatura tipi |
| `draft.payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `draft.currencyCode` | `string \| null` | hayır | Para birimi |
| `draft.issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `draft.createdAt` | `string \| null` | hayır | Oluşturma zamanı |
| `draft.updatedAt` | `string \| null` | hayır | Son düzenleme zamanı |
| `draft.locked` | `boolean` | hayır | Kilitli |
| `draft.assigneeUserId` | `string \| null` | hayır | Atanan kişi |
| `draft.createdBy` | `string \| null` | hayır | Hazırlayan |
| `draft.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "draft.lock_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "draftId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "to": "locked",
    "draft": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `draft.deleted`

- Ad: Taslak silindi
- Ne zaman: Bir taslak silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `draftId` | `string` | hayır | Taslak kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `profile` | `string \| null` | hayır | Profil |
| `invoiceType` | `string \| null` | hayır | Fatura tipi |
| `payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `currencyCode` | `string \| null` | hayır | Para birimi |
| `issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `createdAt` | `string \| null` | hayır | Oluşturma zamanı |
| `updatedAt` | `string \| null` | hayır | Son düzenleme zamanı |
| `createdBy` | `string \| null` | hayır | Hazırlayan |
| `assigneeUserId` | `string \| null` | hayır | Atanan kişi |
| `draft` | `object` | hayır | Taslak |
| `draft.id` | `string` | hayır | Taslak kimliği |
| `draft.documentType` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `draft.status` | `string \| null` | hayır | Durum Değerler: `OPEN`, `CONVERTED`, `DISCARDED`, `SAMPLE` |
| `draft.profile` | `string \| null` | hayır | Profil |
| `draft.invoiceType` | `string \| null` | hayır | Fatura tipi |
| `draft.payableTotal` | `string \| null` | hayır | Ödenecek tutar |
| `draft.currencyCode` | `string \| null` | hayır | Para birimi |
| `draft.issueDate` | `string \| null` | hayır | Düzenleme tarihi |
| `draft.createdAt` | `string \| null` | hayır | Oluşturma zamanı |
| `draft.updatedAt` | `string \| null` | hayır | Son düzenleme zamanı |
| `draft.locked` | `boolean` | hayır | Kilitli |
| `draft.assigneeUserId` | `string \| null` | hayır | Atanan kişi |
| `draft.createdBy` | `string \| null` | hayır | Hazırlayan |
| `draft.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "draft.deleted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "draftId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "documentType": "efatura",
    "status": "OPEN",
    "profile": "TICARIFATURA",
    "invoiceType": "SATIS",
    "payableTotal": "1180.00",
    "currencyCode": "TRY",
    "issueDate": "2026-10-01",
    "createdAt": "2026-10-01T09:00:00.000Z",
    "updatedAt": "2026-10-02T09:00:00.000Z",
    "createdBy": null,
    "assigneeUserId": null,
    "draft": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```
