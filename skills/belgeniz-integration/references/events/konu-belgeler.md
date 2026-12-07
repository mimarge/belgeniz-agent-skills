# Webhook olayları — Belgeler

Zarf ve imza: [events-index.md](../events-index.md)

### `document.received`

- Ad: Gelen belge alındı
- Ne zaman: Firmanıza yeni bir e-Fatura, e-İrsaliye ya da başka bir belge ulaştığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.received",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "in",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {}
  }
}
```

### `document.created`

- Ad: Giden belge oluşturuldu
- Ne zaman: Firmanızdan giden yeni bir belge sisteme kaydedildiğinde (gönderim süreci başlarken).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {}
  }
}
```

### `document.status_changed`

- Ad: Belge durumu değişti
- Ne zaman: Gelen ya da giden bir belgenin durumu değiştiğinde (ör. imzalandı, teslim edildi).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `RECEIVED`, `AWAITING_NUMBERING`, `AWAITING_SIGNATURE`, `PROCESSING`, `SENT`, `SENT_TO_GIB`, `SENT_TO_RECEIVER`, `DELIVERED`, `REPORTED`, `FAILED`, `SEND_FAILED`, `CANCELLED` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `RECEIVED`, `AWAITING_NUMBERING`, `AWAITING_SIGNATURE`, `PROCESSING`, `SENT`, `SENT_TO_GIB`, `SENT_TO_RECEIVER`, `DELIVERED`, `REPORTED`, `FAILED`, `SEND_FAILED`, `CANCELLED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.status_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "from": "SENT_TO_RECEIVER",
    "to": "DELIVERED"
  }
}
```

### `document.earsiv_issued`

- Ad: e-Arşiv faturası düzenlendi
- Ne zaman: Bir e-Arşiv faturası düzenlenip işleme alındığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.earsiv_issued",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "earsiv",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {}
  }
}
```

### `document.delivered`

- Ad: Giden belge teslim edildi
- Ne zaman: Giden bir belge alıcısına teslim edildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.delivered",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {}
  }
}
```

### `document.send_failed`

- Ad: Giden belge gönderilemedi
- Ne zaman: Giden bir belgenin gönderimi başarısız olduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `to` | `string \| null` | hayır | Hata durumu Değerler: `FAILED`, `SEND_FAILED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.send_failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "to": "SEND_FAILED"
  }
}
```

### `document.reply_changed`

- Ad: Yanıt geldi / verildi
- Ne zaman: Bir belgeye kabul ya da ret yanıtı geldiğinde veya siz yanıt verdiğinizde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki yanıt durumu Değerler: `NONE`, `AWAITING`, `REPLY_IN_PROGRESS`, `ACCEPTED`, `REJECTED`, `RETURNED`, `PARTIAL`, `DEEMED_ACCEPTED` |
| `to` | `string \| null` | hayır | Yeni yanıt durumu Değerler: `NONE`, `AWAITING`, `REPLY_IN_PROGRESS`, `ACCEPTED`, `REJECTED`, `RETURNED`, `PARTIAL`, `DEEMED_ACCEPTED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.reply_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "from": null,
    "to": "REJECTED"
  }
}
```

### `document.marks_changed`

- Ad: Belge işaretleri değişti
- Ne zaman: Bir belgenin okundu, yazdırıldı ya da arşivlendi gibi işaretleri değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `mark` | `string \| null` | hayır | İşaret Değerler: `read`, `printed`, `archived`, `erp` |
| `value` | `string \| null` | hayır | Değişim Değerler: `set`, `unset` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.marks_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "in",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "mark": "read",
    "value": "set",
    "actorUserId": null
  }
}
```

### `document.folder_changed`

- Ad: Belge klasörü değişti
- Ne zaman: Bir belge bir klasöre taşındığında ya da klasörden çıkarıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `fromFolderId` | `string \| null` | hayır | Önceki klasör |
| `toFolderId` | `string \| null` | hayır | Yeni klasör |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.folder_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "in",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "fromFolderId": null,
    "toFolderId": null
  }
}
```

### `document.tags_changed`

- Ad: Belge etiketleri değişti
- Ne zaman: Bir belgeye etiket eklendiğinde ya da belgeden etiket kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `tagId` | `string \| null` | hayır | Etiket |
| `change` | `string \| null` | hayır | Değişim Değerler: `added`, `removed` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.tags_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "in",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "tagId": null,
    "change": "added"
  }
}
```

### `document.linked`

- Ad: İade / irsaliye bağı kuruldu
- Ne zaman: Bir belgeyle iade faturası ya da irsaliye arasında bağ kurulduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `linkKind` | `string \| null` | hayır | Bağ türü Değerler: `return`, `despatch-link` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.linked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "linkKind": "return"
  }
}
```

### `document.cancellation_changed`

- Ad: GİB iptal talebi değişti
- Ne zaman: Bir belgenin GİB iptal talebinin durumu değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki iptal talebi durumu Değerler: `OPEN`, `APPROVED`, `REJECTED`, `EXPIRED`, `UNKNOWN` |
| `to` | `string \| null` | hayır | Yeni iptal talebi durumu Değerler: `OPEN`, `APPROVED`, `REJECTED`, `EXPIRED`, `UNKNOWN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.cancellation_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "from": null,
    "to": "APPROVED"
  }
}
```

### `document.lock_changed`

- Ad: Belge kilitlendi / kilidi açıldı
- Ne zaman: Bir belge kilitlendiğinde ya da kilidi açıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `to` | `string \| null` | hayır | Kilit durumu Değerler: `locked`, `unlocked` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.lock_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "in",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "to": "locked",
    "actorUserId": null
  }
}
```

### `document.partially_paid`

- Ad: Belge kısmen ödendi
- Ne zaman: Bir belge kısmen ödenmiş duruma geçtiğinde (ödeme eklenince ya da silinince).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki ödeme durumu Değerler: `unpaid`, `partial`, `paid` |
| `to` | `string \| null` | hayır | Yeni ödeme durumu Değerler: `unpaid`, `partial`, `paid` |
| `remaining` | `string \| null` | hayır | Kalan tutar |
| `currency` | `string \| null` | hayır | Para birimi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.partially_paid",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "from": "unpaid",
    "to": "partial",
    "remaining": "60.00",
    "currency": "TRY"
  }
}
```

### `document.fully_paid`

- Ad: Belge tamamen ödendi
- Ne zaman: Bir belgenin ödemesi tamamlanıp belge tamamen ödendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `documentId` | `string` | hayır | Belge kimliği |
| `direction` | `string \| null` | hayır | Yön Değerler: `in`, `out` |
| `type` | `string \| null` | hayır | Belge türü Değerler: `efatura`, `earsiv`, `eirsaliye`, `esmm`, `emm` |
| `branchId` | `string \| null` | hayır | Şube |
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
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki ödeme durumu Değerler: `unpaid`, `partial`, `paid` |
| `to` | `string \| null` | hayır | Yeni ödeme durumu Değerler: `unpaid`, `partial`, `paid` |
| `currency` | `string \| null` | hayır | Para birimi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "document.fully_paid",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "documentId": "00000000-0000-4000-8000-000000000000",
    "direction": "out",
    "type": "efatura",
    "branchId": null,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "event": {},
    "from": "partial",
    "to": "paid",
    "currency": "TRY"
  }
}
```
