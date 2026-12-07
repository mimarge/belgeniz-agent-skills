# Webhook olayları — Paylaşımlar

Zarf ve imza: [events-index.md](../events-index.md)

### `share.status_changed`

- Ad: Paylaşım durumu değişti
- Ne zaman: Bir paylaşımın durumu değiştiğinde (ör. teslim edildi, açıldı, geri döndü).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `share` | `object` | hayır | Paylaşım kaydı |
| `subjects` | `object[]` | hayır | Paylaşılan kayıtlar |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, `uncertain`, `seen`, `read` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, `uncertain`, `seen`, `read` |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `source` | `string \| null` | hayır | Kaynak Değerler: `provider`, `runner`, `user`, `system`, `recipient` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `branchId` | `string \| null` | hayır | Şube |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.status_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "share": {
      "id": "00000000-0000-4000-8000-000000000000",
      "channel": "email",
      "status": "delivered",
      "source": "provider",
      "originKind": "manual"
    },
    "subjects": [],
    "from": "sent",
    "to": "delivered",
    "channel": "email",
    "source": "provider",
    "originKind": "manual",
    "branchId": null,
    "event": {}
  }
}
```

### `share.bounced`

- Ad: Paylaşım geri döndü
- Ne zaman: Paylaşım e-postası alıcıya ulaşmayıp geri döndüğünde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `share` | `object` | hayır | Paylaşım kaydı |
| `subjects` | `object[]` | hayır | Paylaşılan kayıtlar |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, `uncertain`, `seen`, `read` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `bounced` |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `source` | `string \| null` | hayır | Kaynak Değerler: `provider`, `runner`, `user`, `system`, `recipient` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `branchId` | `string \| null` | hayır | Şube |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.bounced",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "share": {
      "id": "00000000-0000-4000-8000-000000000000",
      "channel": "email",
      "status": "bounced",
      "source": "provider",
      "originKind": "manual"
    },
    "subjects": [],
    "from": "sent",
    "to": "bounced",
    "channel": "email",
    "source": "provider",
    "originKind": "manual",
    "branchId": null,
    "event": {}
  }
}
```

### `share.failed`

- Ad: Paylaşım gönderilemedi
- Ne zaman: Bir paylaşım kalıcı olarak gönderilemediğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `share` | `object` | hayır | Paylaşım kaydı |
| `subjects` | `object[]` | hayır | Paylaşılan kayıtlar |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, `uncertain`, `seen`, `read` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `failed` |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `source` | `string \| null` | hayır | Kaynak Değerler: `provider`, `runner`, `user`, `system`, `recipient` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `branchId` | `string \| null` | hayır | Şube |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "share": {
      "id": "00000000-0000-4000-8000-000000000000",
      "channel": "email",
      "status": "failed",
      "source": "provider",
      "originKind": "manual"
    },
    "subjects": [],
    "from": "sent",
    "to": "failed",
    "channel": "email",
    "source": "provider",
    "originKind": "manual",
    "branchId": null,
    "event": {}
  }
}
```

### `share.created`

- Ad: Paylaşım oluşturuldu
- Ne zaman: Bir alıcı için yeni bir paylaşım oluşturulduğunda; her alıcı için ayrı çalışır.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `subjectTypes` | `string[]` | hayır | Paylaşılan kayıt türleri Değerler: `document`, `party`, `item`, `draft`, `report_run` |
| `subjectCount` | `integer \| null` | hayır | Paylaşılan kayıt sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "channel": "email",
    "originKind": "manual",
    "subjectTypes": [
      "document"
    ],
    "subjectCount": 1
  }
}
```

### `share.subject_shared`

- Ad: Kayıt paylaşıldı
- Ne zaman: Bir belge, cari, kalem, taslak ya da rapor bir alıcıyla paylaşıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `recordType` | `string \| null` | hayır | Kayıt türü Değerler: `document`, `party`, `item`, `draft`, `report_run` |
| `recordId` | `string \| null` | hayır | Kayıt kimliği |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.subject_shared",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "channel": "email",
    "originKind": "manual",
    "recordType": "document",
    "recordId": "00000000-0000-4000-8000-000000000000"
  }
}
```

### `share.complained`

- Ad: Paylaşım spam olarak bildirildi
- Ne zaman: Paylaşım e-postasının alıcısı iletiyi istenmeyen ileti (spam) olarak bildirdiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `shareId` | `string` | hayır | Paylaşım kimliği |
| `share` | `object` | hayır | Paylaşım kaydı |
| `subjects` | `object[]` | hayır | Paylaşılan kayıtlar |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, `uncertain`, `seen`, `read` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `failed` |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `source` | `string \| null` | hayır | Kaynak Değerler: `provider`, `runner`, `user`, `system`, `recipient` |
| `originKind` | `string \| null` | hayır | Paylaşım kökeni Değerler: `manual`, `automation`, `system` |
| `branchId` | `string \| null` | hayır | Şube |
| `event` | `object` | hayır | Olay ayrıntısı |
| `complaint` | `boolean \| null` | hayır | Spam bildirimi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "share.complained",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "shareId": "00000000-0000-4000-8000-000000000000",
    "share": {
      "id": "00000000-0000-4000-8000-000000000000",
      "channel": "email",
      "status": "failed",
      "source": "provider",
      "originKind": "manual"
    },
    "subjects": [],
    "from": "sent",
    "to": "failed",
    "channel": "email",
    "source": "provider",
    "originKind": "manual",
    "branchId": null,
    "event": {},
    "complaint": true
  }
}
```
