# Webhook olayları — Kontör

Zarf ve imza: [events-index.md](../events-index.md)

### `credit.loaded`

- Ad: Kontör yüklendi
- Ne zaman: Firmanızın hesabına kontör yüklendiğinde ya da aktarıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Yükleme türü Değerler: `ROOT_LOAD`, `TRANSFER_IN`, `ADJUSTMENT`, `ALLOWANCE_GRANT` |
| `quantity` | `string \| null` | hayır | Miktar |
| `expiresOn` | `string \| null` | hayır | Son kullanma günü |
| `rollover` | `boolean \| null` | hayır | Devredebilir |
| `balance` | `string \| null` | hayır | Bakiye |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.loaded",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "TRANSFER_IN",
    "quantity": "500.0000",
    "expiresOn": null,
    "rollover": false,
    "balance": "512.5000",
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.balance_low`

- Ad: Kontör bakiyesi düşük duruma geçti
- Ne zaman: Kontör bakiyesi düşük bakiye eşiğinin altına ilk indiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Bakiye |
| `threshold` | `string \| null` | hayır | Eşik |
| `mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.balance_low",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "42.5000",
    "threshold": "50.0000",
    "mode": null,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.depleted`

- Ad: Kontör bitti
- Ne zaman: Harcanabilir kontör bakiyesi sıfıra ya da altına indiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Bakiye |
| `mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.depleted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "-0.2500",
    "mode": null,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.locked`

- Ad: Hesap kontör nedeniyle kilitlendi
- Ne zaman: Hesap kontör nedeniyle kilitlendiğinde (ör. eksi bakiye, gecikmiş ödeme, elle kilit).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `balance` | `string \| null` | hayır | Bakiye |
| `overage` | `string \| null` | hayır | Aşım |
| `mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.locked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "reasons": [
      "NEGATIVE_BALANCE"
    ],
    "balance": "-10.2500",
    "overage": null,
    "mode": null,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.unlocked`

- Ad: Kontör kilidi kalktı
- Ne zaman: Kontör nedeniyle kilitlenen hesabın kilidi kalktığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `balance` | `string \| null` | hayır | Bakiye |
| `mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.unlocked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "reasons": [],
    "balance": "489.7500",
    "mode": null,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.frozen`

- Ad: Süresi dolan kontör donduruldu
- Ne zaman: Süresi dolan devredilebilir kontör dondurulduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `quantity` | `string \| null` | hayır | Miktar |
| `lots` | `string[]` | hayır | Partiler |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.frozen",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "quantity": "120.0000",
    "lots": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.unfrozen`

- Ad: Donmuş kontör çözüldü
- Ne zaman: Dondurulmuş kontör yeni yüklemeyle yeniden kullanılabilir olduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `quantity` | `string \| null` | hayır | Miktar |
| `lots` | `string[]` | hayır | Partiler |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.unfrozen",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "quantity": "120.0000",
    "lots": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.burned`

- Ad: Kontör yandı
- Ne zaman: Süresi dolan kontör yandığında ya da kalan kontör elle yakıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `quantity` | `string \| null` | hayır | Miktar |
| `lots` | `string[]` | hayır | Partiler |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.burned",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "quantity": "35.0000",
    "lots": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.expiring`

- Ad: Kontörün süresi doluyor
- Ne zaman: Bir kontör partisinin süresinin dolmasına 30 ya da 7 gün kaldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `expiresOn` | `string \| null` | hayır | Son kullanma günü |
| `quantity` | `string \| null` | hayır | Miktar |
| `daysLeft` | `integer \| null` | hayır | Kalan gün |
| `rollover` | `boolean \| null` | hayır | Devredebilir |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.expiring",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "expiresOn": "2026-11-30",
    "quantity": "200.0000",
    "daysLeft": 7,
    "rollover": true,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.partial_access_changed`

- Ad: Kısmi erişim açıldı / kapandı
- Ne zaman: Kilitli hesapta gelen ve giden kutusuna kısmi erişim açıldığında ya da kapandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `enabled` | `boolean \| null` | hayır | Kısmi erişim açık |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.partial_access_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "enabled": true,
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.overage_closed`

- Ad: Abonelik aşımı dönem sonunda kapandı
- Ne zaman: Abonelik dönemi kapanırken dönemdeki kontör aşımı ödenecek döküme çevrildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `accountId` | `string` | hayır | Hesap kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `periodRef` | `string \| null` | hayır | Dönem |
| `quantity` | `string \| null` | hayır | Miktar |
| `account` | `object` | hayır | Kontör hesabı |
| `account.id` | `string` | hayır | Hesap kimliği |
| `account.balance` | `string \| null` | hayır | Bakiye |
| `account.deficit` | `string \| null` | hayır | Açık (eksi bakiye) |
| `account.frozen` | `string \| null` | hayır | Donmuş kontör |
| `account.locked` | `boolean` | hayır | Kilitli |
| `account.reasons` | `string[]` | hayır | Kilit gerekçeleri Değerler: `NEGATIVE_BALANCE`, `OVERAGE_CAP`, `PAYMENT_OVERDUE`, `MANUAL` |
| `account.partialAccess` | `boolean` | hayır | Kısmi erişim |
| `account.lowState` | `string \| null` | hayır | Bakiye durumu Değerler: `NORMAL`, `LOW`, `DEPLETED` |
| `account.mode` | `string \| null` | hayır | Hesap kipi Değerler: `WHOLESALE`, `SUBSCRIPTION` |
| `account.floor` | `string \| null` | hayır | Kilit tabanı |
| `account.dealer` | `object \| null` | hayır | Bayiniz |
| `account.dealer.displayName` | `string \| null` | hayır | Görünen ad |
| `account.dealer.phone` | `string \| null` | hayır | Telefon |
| `account.dealer.email` | `string \| null` | hayır | E-posta |
| `account.role` | `string \| null` | hayır | Kanal rolü Değerler: `OWNER`, `DEALER`, `CUSTOMER` |
| `account.franchiseType` | `string \| null` | hayır | Franchise türü Değerler: `WHOLESALE`, `SUBSCRIPTION` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.overage_closed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "accountId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "periodRef": "2026-10",
    "quantity": "18.2500",
    "account": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `credit.customer_locked`

- Ad: Müşterinin hesabı kontör nedeniyle kilitlendi
- Ne zaman: Doğrudan müşterinizin hesabı kontör nedeniyle kilitlendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `customerTenantId` | `string` | hayır | Müşteri kimliği (takma) |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Bakiye |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.customer_locked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "customerTenantId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "-12.5000"
  }
}
```

### `credit.customer_low`

- Ad: Müşterinin kontörü azaldı ya da bitti
- Ne zaman: Doğrudan müşterinizin kontörü azaldığında ya da bittiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `customerTenantId` | `string` | hayır | Müşteri kimliği (takma) |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Bakiye |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "credit.customer_low",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "customerTenantId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "-12.5000"
  }
}
```
