# Webhook olayları — Cari hareketleri ve ödemeler

Zarf ve imza: [events-index.md](../events-index.md)

### `party.transaction_recorded`

- Ad: Tahsilat / tediye kaydedildi
- Ne zaman: Bir cariye tahsilat ya da tediye (ödeme) kaydedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `transactionId` | `string` | hayır | Hareket kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `partyId` | `string \| null` | hayır | Cari |
| `type` | `string \| null` | hayır | Hareket türü Değerler: `COLLECTION`, `PAYMENT` |
| `method` | `string \| null` | hayır | Ödeme şekli Değerler: `CASH`, `CHECK`, `BILL` |
| `amount` | `string \| null` | hayır | Tutar |
| `currency` | `string \| null` | hayır | Para birimi |
| `exchangeRate` | `string \| null` | hayır | Kur |
| `transactionDate` | `string \| null` | hayır | İşlem tarihi |
| `dueDate` | `string \| null` | hayır | Vade tarihi |
| `documentIds` | `string[]` | hayır | Bağlı belgeler |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |
| `transaction` | `object` | hayır | Cari hareketi |
| `transaction.id` | `string` | hayır | Hareket kimliği |
| `transaction.partyId` | `string \| null` | hayır | Cari |
| `transaction.branchId` | `string \| null` | hayır | Şube |
| `transaction.type` | `string \| null` | hayır | Hareket türü Değerler: `COLLECTION`, `PAYMENT` |
| `transaction.method` | `string \| null` | hayır | Ödeme şekli Değerler: `CASH`, `CHECK`, `BILL` |
| `transaction.amount` | `string \| null` | hayır | Tutar |
| `transaction.currency` | `string \| null` | hayır | Para birimi |
| `transaction.exchangeRate` | `string \| null` | hayır | Kur |
| `transaction.transactionDate` | `string \| null` | hayır | İşlem tarihi |
| `transaction.dueDate` | `string \| null` | hayır | Vade tarihi |
| `transaction.documentIds` | `string[]` | hayır | Bağlı belgeler |
| `transaction.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.transaction_recorded",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "transactionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "partyId": "00000000-0000-4000-8000-000000000000",
    "type": "COLLECTION",
    "method": "CASH",
    "amount": "120.00",
    "currency": "TRY",
    "exchangeRate": null,
    "transactionDate": "2026-10-06",
    "dueDate": null,
    "documentIds": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "transaction": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.transaction_deleted`

- Ad: Tahsilat / tediye silindi
- Ne zaman: Kayıtlı bir tahsilat ya da tediye silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `transactionId` | `string` | hayır | Hareket kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `partyId` | `string \| null` | hayır | Cari |
| `type` | `string \| null` | hayır | Hareket türü Değerler: `COLLECTION`, `PAYMENT` |
| `method` | `string \| null` | hayır | Ödeme şekli Değerler: `CASH`, `CHECK`, `BILL` |
| `amount` | `string \| null` | hayır | Tutar |
| `currency` | `string \| null` | hayır | Para birimi |
| `exchangeRate` | `string \| null` | hayır | Kur |
| `transactionDate` | `string \| null` | hayır | İşlem tarihi |
| `dueDate` | `string \| null` | hayır | Vade tarihi |
| `documentIds` | `string[]` | hayır | Bağlı belgeler |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |
| `transaction` | `object` | hayır | Cari hareketi |
| `transaction.id` | `string` | hayır | Hareket kimliği |
| `transaction.partyId` | `string \| null` | hayır | Cari |
| `transaction.branchId` | `string \| null` | hayır | Şube |
| `transaction.type` | `string \| null` | hayır | Hareket türü Değerler: `COLLECTION`, `PAYMENT` |
| `transaction.method` | `string \| null` | hayır | Ödeme şekli Değerler: `CASH`, `CHECK`, `BILL` |
| `transaction.amount` | `string \| null` | hayır | Tutar |
| `transaction.currency` | `string \| null` | hayır | Para birimi |
| `transaction.exchangeRate` | `string \| null` | hayır | Kur |
| `transaction.transactionDate` | `string \| null` | hayır | İşlem tarihi |
| `transaction.dueDate` | `string \| null` | hayır | Vade tarihi |
| `transaction.documentIds` | `string[]` | hayır | Bağlı belgeler |
| `transaction.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.transaction_deleted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "transactionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "partyId": "00000000-0000-4000-8000-000000000000",
    "type": "COLLECTION",
    "method": "CASH",
    "amount": "120.00",
    "currency": "TRY",
    "exchangeRate": null,
    "transactionDate": "2026-10-06",
    "dueDate": null,
    "documentIds": [],
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "transaction": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.payment_reversed`

- Ad: Belge iptaliyle ödeme tahsisi geri alındı
- Ne zaman: Bir belge GİB’de iptal edilince o belgeye yapılan ödeme tahsisi geri alındığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `transactionId` | `string` | hayır | Hareket kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `partyId` | `string \| null` | hayır | Cari |
| `documentId` | `string \| null` | hayır | Belge kimliği |
| `amount` | `string \| null` | hayır | Geri alınan tutar |
| `currency` | `string \| null` | hayır | Para birimi |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |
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
| `transaction` | `object` | hayır | Cari hareketi |
| `transaction.id` | `string` | hayır | Hareket kimliği |
| `transaction.partyId` | `string \| null` | hayır | Cari |
| `transaction.branchId` | `string \| null` | hayır | Şube |
| `transaction.type` | `string \| null` | hayır | Hareket türü Değerler: `COLLECTION`, `PAYMENT` |
| `transaction.method` | `string \| null` | hayır | Ödeme şekli Değerler: `CASH`, `CHECK`, `BILL` |
| `transaction.amount` | `string \| null` | hayır | Tutar |
| `transaction.currency` | `string \| null` | hayır | Para birimi |
| `transaction.exchangeRate` | `string \| null` | hayır | Kur |
| `transaction.transactionDate` | `string \| null` | hayır | İşlem tarihi |
| `transaction.dueDate` | `string \| null` | hayır | Vade tarihi |
| `transaction.documentIds` | `string[]` | hayır | Bağlı belgeler |
| `transaction.deleted` | `boolean` | hayır | Silindi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.payment_reversed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "transactionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "partyId": "00000000-0000-4000-8000-000000000000",
    "documentId": "00000000-0000-4000-8000-000000000000",
    "amount": "60.00",
    "currency": "TRY",
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "transaction": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```
