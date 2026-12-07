# Webhook olayları — Güvenlik

Zarf ve imza: [events-index.md](../events-index.md)

### `security.account_locked`

- Ad: Hesap art arda hatalı girişle kilitlendi
- Ne zaman: Bir kullanıcı hesabı art arda hatalı giriş denemesiyle kilitlendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `userId` | `string` | hayır | Kullanıcı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `lockedUntil` | `string \| null` | hayır | Kilit bitişi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "security.account_locked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "userId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "lockedUntil": null
  }
}
```

### `security.token_reuse_detected`

- Ad: İptal edilmiş oturum jetonu yeniden kullanıldı
- Ne zaman: Daha önce kapatılmış bir oturum jetonu yeniden kullanıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `userId` | `string` | hayır | Kullanıcı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `revokedSessions` | `integer \| null` | hayır | Kapatılan oturum sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "security.token_reuse_detected",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "userId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "revokedSessions": 2
  }
}
```

### `security.login_failed_burst`

- Ad: Kısa sürede çok sayıda hatalı giriş
- Ne zaman: Firmanızda 10 dakika içinde 20 hatalı giriş denemesi olduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `windowId` | `string` | hayır | Pencere kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `windowStart` | `string \| null` | hayır | Pencere başlangıcı |
| `failures` | `integer \| null` | hayır | Hatalı giriş sayısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "security.login_failed_burst",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "windowId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "windowStart": "2026-10-06T08:00:00.000Z",
    "failures": 20
  }
}
```
