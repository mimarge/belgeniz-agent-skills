# Webhook olayları — Kullanıcılar, şubeler ve API anahtarları

Zarf ve imza: [events-index.md](../events-index.md)

### `apikey.created`

- Ad: API anahtarı oluşturuldu
- Ne zaman: Yeni bir API anahtarı oluşturulduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `apiKeyId` | `string` | hayır | API anahtarı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `expiresAt` | `string \| null` | hayır | Son kullanma zamanı |
| `permissionCount` | `integer \| null` | hayır | İzin sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "apikey.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "apiKeyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "expiresAt": null,
    "permissionCount": 2
  }
}
```

### `apikey.revoked`

- Ad: API anahtarı iptal edildi
- Ne zaman: Bir API anahtarı iptal edildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `apiKeyId` | `string` | hayır | API anahtarı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `expiresAt` | `string \| null` | hayır | Son kullanma zamanı |
| `permissionCount` | `integer \| null` | hayır | İzin sayısı |
| `reason` | `string \| null` | hayır | Otomatik kapatma nedeni Değerler: `unused_90d` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "apikey.revoked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "apiKeyId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "expiresAt": "2026-12-31T00:00:00.000Z",
    "permissionCount": 2,
    "reason": null
  }
}
```

### `user.created`

- Ad: Kullanıcı oluşturuldu
- Ne zaman: Firmaya yeni bir kullanıcı eklendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `userId` | `string` | hayır | Kullanıcı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Kullanıcı türü Değerler: `human` |
| `isMain` | `boolean \| null` | hayır | Ana kullanıcı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "user.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "userId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "human",
    "isMain": false
  }
}
```

### `user.role_changed`

- Ad: Kullanıcının rolü değişti
- Ne zaman: Bir kullanıcıya rol verildiğinde ya da kullanıcının rolü geri alındığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `userId` | `string` | hayır | Kullanıcı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `roleId` | `string \| null` | hayır | Rol |
| `change` | `string \| null` | hayır | Değişim Değerler: `added`, `removed` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "user.role_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "userId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "roleId": null,
    "change": "added"
  }
}
```

### `user.branch_access_changed`

- Ad: Kullanıcının şube erişimi değişti
- Ne zaman: Bir kullanıcıya şube erişimi verildiğinde ya da erişimi kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `userId` | `string` | hayır | Kullanıcı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `change` | `string \| null` | hayır | Değişim Değerler: `added`, `removed` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "user.branch_access_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "userId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "change": "added"
  }
}
```

### `branch.created`

- Ad: Şube oluşturuldu
- Ne zaman: Yeni bir şube açıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subjectBranchId` | `string` | hayır | İlgili şube |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `isMain` | `boolean \| null` | hayır | Ana şube |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "branch.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subjectBranchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "isMain": false
  }
}
```

### `branch.status_changed`

- Ad: Şube etkinleştirildi / pasifleştirildi
- Ne zaman: Bir şube etkinleştirildiğinde ya da pasifleştirildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subjectBranchId` | `string` | hayır | İlgili şube |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki durum Değerler: `active`, `inactive` |
| `to` | `string \| null` | hayır | Yeni durum Değerler: `active`, `inactive` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "branch.status_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subjectBranchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "from": "active",
    "to": "inactive"
  }
}
```

### `tenant.access_suspended`

- Ad: Firma erişimi askıya alındı
- Ne zaman: Firmanızın sisteme erişimi askıya alındığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subjectTenantId` | `string` | hayır | Firma kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "tenant.access_suspended",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subjectTenantId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {}
  }
}
```

### `tenant.access_restored`

- Ad: Firma erişimi yeniden açıldı
- Ne zaman: Askıya alınan firma erişimi yeniden açıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subjectTenantId` | `string` | hayır | Firma kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "tenant.access_restored",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subjectTenantId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {}
  }
}
```
