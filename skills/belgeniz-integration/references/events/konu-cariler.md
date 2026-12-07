# Webhook olayları — Cariler

Zarf ve imza: [events-index.md](../events-index.md)

### `party.created`

- Ad: Cari oluşturuldu
- Ne zaman: Yeni bir cari oluşturulduğunda; elle girilen ve belgeden doğan cariler dahil.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `isValidIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `hasParent` | `boolean \| null` | hayır | Ana cariye bağlı |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "identityScheme": "VKN",
    "isValidIdentity": true,
    "hasParent": false,
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.updated`

- Ad: Cari bilgisi değişti
- Ne zaman: Bir carinin ünvanı, iletişim bilgisi, vergi dairesi ya da kredi limiti değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `changedFields` | `string[]` | hayır | Değişen alanlar Değerler: `name`, `email`, `phone`, `taxOffice`, `creditLimit`, `preferredReceiverAlias` |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.updated",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "changedFields": [
      "creditLimit"
    ],
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.imported`

- Ad: Cari içe aktarma tamamlandı
- Ne zaman: Bir cari içe aktarma işlemi tamamlandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `event` | `object` | hayır | Olay ayrıntısı |
| `total` | `integer \| null` | hayır | Toplam satır |
| `created` | `integer \| null` | hayır | Yeni açılan |
| `linked` | `integer \| null` | hayır | Şubeye açılan |
| `existing` | `integer \| null` | hayır | Zaten olan |
| `failed` | `integer \| null` | hayır | Hatalı satır |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.imported",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "batchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "event": {},
    "total": 10,
    "created": 7,
    "linked": 1,
    "existing": 1,
    "failed": 1
  }
}
```

### `party.branch_linked`

- Ad: Cari şubeye açıldı
- Ne zaman: Bir cari bir şubede kullanıma açıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `linkedBranchId` | `string \| null` | hayır | İlişkinin şubesi |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.branch_linked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "linkedBranchId": "00000000-0000-4000-8000-000000000000",
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.branch_unlinked`

- Ad: Carinin şube ilişkisi kaldırıldı
- Ne zaman: Bir carinin bir şubeyle ilişkisi kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `linkedBranchId` | `string \| null` | hayır | İlişkinin şubesi |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.branch_unlinked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "linkedBranchId": "00000000-0000-4000-8000-000000000000",
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.note_added`

- Ad: Cariye not eklendi
- Ne zaman: Bir cariye not eklendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `noteId` | `string \| null` | hayır | Not kimliği |
| `noteBranchId` | `string \| null` | hayır | Notun şubesi |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.note_added",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "noteId": "00000000-0000-4000-8000-000000000000",
    "noteBranchId": null,
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.contact_changed`

- Ad: Cari iletişim kişisi değişti
- Ne zaman: Bir carinin iletişim kişisi eklendiğinde, değiştiğinde ya da silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `contactId` | `string \| null` | hayır | Kişi kimliği |
| `change` | `string \| null` | hayır | Değişim Değerler: `added`, `updated`, `removed` |
| `contactBranchId` | `string \| null` | hayır | Kişinin şubesi |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.contact_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "contactId": "00000000-0000-4000-8000-000000000000",
    "change": "added",
    "contactBranchId": null,
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `party.preferred_alias_set`

- Ad: Carinin tercih edilen e-Fatura etiketi değişti
- Ne zaman: Bir carinin tercih edilen e-Fatura etiketi seçildiğinde ya da kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `partyId` | `string` | hayır | Cari |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `aliasBranchId` | `string \| null` | hayır | Etiketin şubesi |
| `cleared` | `boolean \| null` | hayır | Tercih kaldırıldı |
| `party` | `object` | hayır | Cari kartı |
| `party.id` | `string` | hayır | Cari kimliği |
| `party.name` | `string \| null` | hayır | Ünvan / ad |
| `party.identityScheme` | `string \| null` | hayır | Kimlik türü Değerler: `VKN`, `TCKN`, `PARTYTYPE`, `PASSPORT`, `NONE` |
| `party.validIdentity` | `boolean \| null` | hayır | Kimlik geçerli |
| `party.hasEmail` | `boolean` | hayır | E-postası var |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "party.preferred_alias_set",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "partyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "aliasBranchId": "00000000-0000-4000-8000-000000000000",
    "cleared": false,
    "party": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```
