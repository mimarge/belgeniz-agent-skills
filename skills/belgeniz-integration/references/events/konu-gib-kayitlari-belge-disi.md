# Webhook olayları — GİB kayıtları (belge dışı)

Zarf ve imza: [events-index.md](../events-index.md)

### `earsiv_report.failed`

- Ad: e-Arşiv raporu GİB’de başarısız oldu
- Ne zaman: Bir e-Arşiv raporu GİB’de başarısız sonuç aldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reportBatchId` | `string` | hayır | Rapor partisi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `periodDate` | `string \| null` | hayır | Rapor günü |
| `type` | `string \| null` | hayır | Belge türü Değerler: `EARSIV`, `ESMM`, `EMM` |
| `state` | `integer \| null` | hayır | GİB durum kodu |
| `documentCount` | `integer \| null` | hayır | Belge sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "earsiv_report.failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "reportBatchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "periodDate": "2026-10-05",
    "type": "EARSIV",
    "state": 150,
    "documentCount": 3
  }
}
```

### `earsiv_report.reported`

- Ad: e-Arşiv raporu GİB’e bildirildi
- Ne zaman: Bir e-Arşiv raporu GİB’e başarıyla bildirildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reportBatchId` | `string` | hayır | Rapor partisi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `periodDate` | `string \| null` | hayır | Rapor günü |
| `type` | `string \| null` | hayır | Belge türü Değerler: `EARSIV`, `ESMM`, `EMM` |
| `state` | `integer \| null` | hayır | GİB durum kodu |
| `documentCount` | `integer \| null` | hayır | Belge sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "earsiv_report.reported",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "reportBatchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "periodDate": "2026-10-05",
    "type": "EARSIV",
    "state": 30,
    "documentCount": 3
  }
}
```

### `hr_account.status_changed`

- Ad: e-Belge aktivasyon başvurusunun durumu değişti
- Ne zaman: Bir e-Belge aktivasyon başvurusu oluşturulduğunda ya da durumu değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `operationId` | `string` | hayır | Başvuru kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `operation` | `string \| null` | hayır | İşlem Değerler: `PROCESS_USERACCOUNT`, `CANCEL_USERACCOUNT` |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `DRAFT`, `OE_SIGNED`, `PENDING_CUSTOMER_SIGN`, `CUSTOMER_SIGNED`, `ENVELOPED`, `SUBMITTED`, `ACCEPTED_BY_GIB`, `REGISTERED`, `REJECTED`, `EXPIRED`, `LOCAL_CANCELLED`, `DEREGISTERED` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `DRAFT`, `OE_SIGNED`, `PENDING_CUSTOMER_SIGN`, `CUSTOMER_SIGNED`, `ENVELOPED`, `SUBMITTED`, `ACCEPTED_BY_GIB`, `REGISTERED`, `REJECTED`, `EXPIRED`, `LOCAL_CANCELLED`, `DEREGISTERED` |
| `userOptionCode` | `integer \| null` | hayır | Kullanıcı seçeneği kodu |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "hr_account.status_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "operationId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "operation": "PROCESS_USERACCOUNT",
    "from": "DRAFT",
    "to": "PENDING_CUSTOMER_SIGN",
    "userOptionCode": 1
  }
}
```

### `seal_consent.revoked`

- Ad: Mali mühür muvafakatı kaldırıldı
- Ne zaman: Firmanın mali mühür muvafakatı kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `consentId` | `string` | hayır | Muvafakat kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Muvafakat türü Değerler: `seal` |
| `serviceScope` | `string \| null` | hayır | Hizmet kapsamı Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` |
| `documentType` | `string \| null` | hayır | Belge türü Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "seal_consent.revoked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "consentId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "seal",
    "serviceScope": "EFATURA",
    "documentType": "EFATURA"
  }
}
```

### `account_consent.revoked`

- Ad: Hesap gönderim izni kaldırıldı
- Ne zaman: Bir hesabın belge gönderim izni (muvafakatı) kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `consentId` | `string` | hayır | Muvafakat kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Muvafakat türü Değerler: `account` |
| `userOptionCode` | `integer \| null` | hayır | Kullanıcı seçeneği kodu |
| `roleCode` | `string \| null` | hayır | Rol Değerler: `GB`, `PK` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "account_consent.revoked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "consentId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "account",
    "userOptionCode": 1,
    "roleCode": "PK"
  }
}
```
