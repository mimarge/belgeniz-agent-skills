# Webhook olayları — Satış ve hakediş

Zarf ve imza: [events-index.md](../events-index.md)

### `commerce.card_price_floored`

- Ad: Kart fiyatı tabana çekildi
- Ne zaman: Kart satış fiyatınız üst halkadaki fiyat değişikliği yüzünden tabana çekildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `priceItemId` | `string` | hayır | Fiyat satırı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `packageId` | `string \| null` | hayır | Paket kimliği |
| `priceListId` | `string \| null` | hayır | Fiyat listesi kimliği |
| `oldPrice` | `string \| null` | hayır | Eski fiyat |
| `newPrice` | `string \| null` | hayır | Yeni fiyat |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.card_price_floored",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "priceItemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "packageId": "00000000-0000-4000-8000-000000000000",
    "priceListId": "00000000-0000-4000-8000-000000000000",
    "oldPrice": "5000.00",
    "newPrice": "5055.20"
  }
}
```

### `commerce.sale_completed`

- Ad: Satış tamamlandı
- Ne zaman: Firmanızın alıcı, satıcı ya da hak sahibi olduğu bir satış tamamlandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `saleId` | `string` | hayır | Satış kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Satış türü Değerler: `PACKAGE`, `ORDER`, `OFFER`, `ROOT_STOCK`, `SUBSCRIPTION_PERIOD`, `SUBSCRIPTION_UPGRADE`, `OVERAGE`, `OVERAGE_IMMEDIATE` |
| `channel` | `string \| null` | hayır | Ödeme yolu Değerler: `CARD`, `BANK_TRANSFER`, `ACCOUNT`, `FREE` |
| `role` | `string \| null` | hayır | Firmanın rolü Değerler: `buyer`, `seller`, `beneficiary` |
| `gross` | `string \| null` | hayır | Tutar (KDV dahil) |
| `quantity` | `string \| null` | hayır | Satın alınan kontör |
| `balanceAfter` | `string \| null` | hayır | Teslim sonrası bakiye |
| `cardLabel` | `string \| null` | hayır | Kart |
| `auto` | `boolean \| null` | hayır | Kayıtlı karttan otomatik |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.sale_completed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "saleId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "PACKAGE",
    "channel": "CARD",
    "role": "buyer",
    "gross": "5494.76",
    "quantity": null,
    "balanceAfter": null,
    "cardLabel": null,
    "auto": null
  }
}
```

### `commerce.payment_failed`

- Ad: Kartlı ödeme alınamadı
- Ne zaman: Ödeme formundaki kartlı ödeme reddedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `saleId` | `string` | hayır | Satış kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Satış türü Değerler: `PACKAGE`, `ORDER`, `OFFER`, `ROOT_STOCK`, `SUBSCRIPTION_PERIOD`, `SUBSCRIPTION_UPGRADE`, `OVERAGE`, `OVERAGE_IMMEDIATE` |
| `attemptNo` | `integer \| null` | hayır | Deneme no |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payment_failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "saleId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "PACKAGE",
    "attemptNo": 1
  }
}
```

### `commerce.order_changed`

- Ad: Sipariş, teklif ya da havale siparişi değişti
- Ne zaman: Bir sipariş, teklif ya da havale siparişinin durumu değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `orderId` | `string` | hayır | Sipariş kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `kind` | `string \| null` | hayır | Sipariş türü Değerler: `ORDER`, `OFFER`, `BANK_PURCHASE` |
| `status` | `string \| null` | hayır | Yeni durum Değerler: `SUBMITTED`, `APPROVED`, `OFFERED`, `ACCEPTED`, `AWAITING_PAYMENT`, `PAID`, `FULFILLED`, `REJECTED`, `DECLINED`, `WITHDRAWN`, `CANCELLED`, `EXPIRED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.order_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "orderId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "kind": "ORDER",
    "status": "APPROVED"
  }
}
```

### `commerce.reservation_expired`

- Ad: Stok ayırma süresi doldu
- Ne zaman: Onaylanmış sipariş ya da teklif ödenmeden stok ayırma süresi dolduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `orderId` | `string` | hayır | Sipariş kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.reservation_expired",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "orderId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {}
  }
}
```

### `commerce.refund_requested`

- Ad: İade talebi açıldı ya da onaylandı
- Ne zaman: Bir iade talebi açıldığında ya da onaylandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `refundRequestId` | `string` | hayır | İade talebi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `outcome` | `string \| null` | hayır | Sonuç Değerler: `REQUESTED`, `APPROVED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.refund_requested",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "refundRequestId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "outcome": "APPROVED"
  }
}
```

### `commerce.payout_due`

- Ad: Hakediş ödemesinin vadesi geldi
- Ne zaman: Bir hakediş ödemesinin vade günü geldiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payoutId` | `string` | hayır | Hakediş ödemesi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `dueDate` | `string \| null` | hayır | Vade |
| `amount` | `string \| null` | hayır | Net tutar |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payout_due",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "payoutId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "dueDate": "2026-11-05",
    "amount": "1250.00"
  }
}
```

### `commerce.payout_overdue`

- Ad: Hakediş ödemesi gecikti
- Ne zaman: Vadesi geçmiş ve ödenmemiş bir hakediş için her gün bir kez.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payoutId` | `string` | hayır | Hakediş ödemesi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `dueDate` | `string \| null` | hayır | Vade |
| `amount` | `string \| null` | hayır | Net tutar |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payout_overdue",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "payoutId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "dueDate": "2026-11-05",
    "amount": "1250.00"
  }
}
```

### `commerce.payout_paid_claimed`

- Ad: Hakediş ödendi olarak bildirildi
- Ne zaman: Franchise bir hakediş ödemesini ödendi olarak bildirdiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payoutId` | `string` | hayır | Hakediş ödemesi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `dueDate` | `string \| null` | hayır | Vade |
| `amount` | `string \| null` | hayır | Net tutar |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payout_paid_claimed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "payoutId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "dueDate": "2026-11-05",
    "amount": "1250.00"
  }
}
```

### `commerce.payout_confirmed`

- Ad: Hakediş ödemesinin alındığı onaylandı
- Ne zaman: Hak sahibi hakediş ödemesini aldığını onayladığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payoutId` | `string` | hayır | Hakediş ödemesi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `dueDate` | `string \| null` | hayır | Vade |
| `amount` | `string \| null` | hayır | Net tutar |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payout_confirmed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "payoutId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "dueDate": "2026-11-05",
    "amount": "1250.00"
  }
}
```

### `commerce.payout_disputed`

- Ad: Hakediş ödemesine itiraz edildi
- Ne zaman: Hak sahibi bir hakediş ödemesine itiraz ettiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payoutId` | `string` | hayır | Hakediş ödemesi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `dueDate` | `string \| null` | hayır | Vade |
| `amount` | `string \| null` | hayır | Net tutar |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payout_disputed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "payoutId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "dueDate": "2026-11-05",
    "amount": "1250.00"
  }
}
```

### `commerce.netting_proposed`

- Ad: Mahsup önerildi
- Ne zaman: Karşı taraf karşılıklı alacakların mahsubunu önerdiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `nettingId` | `string` | hayır | Mahsup kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `amount` | `string \| null` | hayır | Mahsup tutarı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.netting_proposed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "nettingId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "amount": "300.00"
  }
}
```

### `commerce.netting_decided`

- Ad: Mahsup önerisi karara bağlandı
- Ne zaman: Bir mahsup önerisi kabul edildiğinde ya da reddedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `nettingId` | `string` | hayır | Mahsup kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `amount` | `string \| null` | hayır | Mahsup tutarı |
| `decision` | `string \| null` | hayır | Karar Değerler: `ACCEPTED`, `REJECTED`, `CANCELLED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.netting_decided",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "nettingId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "amount": "300.00",
    "decision": "ACCEPTED"
  }
}
```

### `commerce.bank_account_changed`

- Ad: Banka hesabı (IBAN) değişti
- Ne zaman: Hakedişlerin ödendiği banka hesabı (IBAN) tanımlandığında ya da değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `bankAccountTenantId` | `string` | hayır | Firma kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `first` | `boolean \| null` | hayır | İlk tanım |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.bank_account_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "bankAccountTenantId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "first": false
  }
}
```

### `commerce.credit_limit_exceeded`

- Ad: Franchise açık hesabı kredi limitini aştı
- Ne zaman: Franchise açık hesabının borcu kredi limitini aştığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `franchiseId` | `string` | hayır | Franchise kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Hesap bakiyesi |
| `limit` | `string \| null` | hayır | Kredi limiti |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.credit_limit_exceeded",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "franchiseId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "-125000.00",
    "limit": "100000.00"
  }
}
```

### `commerce.credit_limit_restored`

- Ad: Franchise açık hesabı kredi limitinin içine döndü
- Ne zaman: Franchise açık hesabının borcu kredi limitinin içine döndüğünde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `franchiseId` | `string` | hayır | Franchise kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `balance` | `string \| null` | hayır | Hesap bakiyesi |
| `limit` | `string \| null` | hayır | Kredi limiti |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.credit_limit_restored",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "franchiseId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "balance": "-80000.00",
    "limit": "100000.00"
  }
}
```

### `commerce.subscription_payment_failed`

- Ad: Abonelik ödemesi alınamadı
- Ne zaman: Abonelik ödemesi kayıtlı karttan alınamadığında; her denemede bir kez.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `attemptNo` | `integer \| null` | hayır | Deneme no |
| `reason` | `string \| null` | hayır | Gerekçe Değerler: `DECLINED`, `PAYMENT_LINK`, `FRAUD`, `CHARGEBACK`, `NO_CARD`, `CARD_INVALID` |
| `cardLabel` | `string \| null` | hayır | Kart |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_payment_failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART",
    "attemptNo": 1,
    "reason": "DECLINED",
    "cardLabel": null
  }
}
```

### `commerce.subscription_started`

- Ad: Abonelik başladı
- Ne zaman: Aboneliğin ilk ödemesi tamamlandığında ya da abonelik ücretsiz atandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `cycle` | `string \| null` | hayır | Dönem Değerler: `MONTHLY`, `YEARLY` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_started",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART",
    "cycle": "MONTHLY"
  }
}
```

### `commerce.subscription_changed`

- Ad: Abonelik planı değişti
- Ne zaman: Abonelik planı yükseltildiğinde, düşürüldüğünde ya da iptali planlandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `change` | `string \| null` | hayır | Değişiklik Değerler: `UPGRADE`, `DOWNGRADE_SCHEDULED`, `DOWNGRADE_CANCELLED`, `DOWNGRADE_APPLIED`, `PRICE_VERSION`, `CANCEL_SCHEDULED`, `RESUMED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "PROFESYONEL",
    "change": "UPGRADE"
  }
}
```

### `commerce.subscription_renewed`

- Ad: Abonelik dönemi yenilendi
- Ne zaman: Aboneliğin yeni dönemi açılıp dönem hakkı verildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `periodStart` | `string \| null` | hayır | Dönem başlangıcı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_renewed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART",
    "periodStart": "2026-11-01"
  }
}
```

### `commerce.subscription_locked`

- Ad: Abonelik ödeme gecikmesiyle kilitlendi
- Ne zaman: Gecikmiş abonelik ödemesi yüzünden hesap kilitlendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_locked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART"
  }
}
```

### `commerce.subscription_unlocked`

- Ad: Abonelik kilidi açıldı
- Ne zaman: Gecikmiş abonelik ödemesi alınıp kilit kalktığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_unlocked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART"
  }
}
```

### `commerce.subscription_ended`

- Ad: Abonelik sona erdi
- Ne zaman: Abonelik dönem sonunda ya da hemen sonlandırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `reason` | `string \| null` | hayır | Gerekçe Değerler: `PERIOD_END`, `ROOT_NOW` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_ended",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART",
    "reason": "PERIOD_END"
  }
}
```

### `commerce.refund_completed`

- Ad: İade talebi sonuçlandı
- Ne zaman: Bir iade talebi sonuçlandığında (iade edildi, reddedildi ya da yapılamadı).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `refundRequestId` | `string` | hayır | İade talebi kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `outcome` | `string \| null` | hayır | Sonuç Değerler: `REJECTED`, `COMPLETED`, `FAILED`, `ABANDONED` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.refund_completed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "refundRequestId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "outcome": "COMPLETED"
  }
}
```

### `commerce.sale_reversed`

- Ad: Satış geri sarıldı
- Ne zaman: Bir satış iade ya da ters ibraz sonucunda geri alındığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `saleId` | `string` | hayır | Satış kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `reason` | `string \| null` | hayır | Gerekçe Değerler: `REFUND`, `CHARGEBACK` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.sale_reversed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "saleId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "reason": "REFUND"
  }
}
```

### `commerce.chargeback_opened`

- Ad: Ters ibraz kaydedildi
- Ne zaman: Kartlı bir satış için ters ibraz kaydedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `chargebackId` | `string` | hayır | Ters ibraz kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `outcome` | `string \| null` | hayır | Sonuç Değerler: `OPEN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.chargeback_opened",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "chargebackId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "outcome": "OPEN"
  }
}
```

### `commerce.chargeback_resolved`

- Ad: Ters ibraz sonuçlandı
- Ne zaman: Bir ters ibraz kazanıldığında ya da kaybedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `chargebackId` | `string` | hayır | Ters ibraz kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `outcome` | `string \| null` | hayır | Sonuç Değerler: `WON`, `LOST` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.chargeback_resolved",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "chargebackId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "outcome": "WON"
  }
}
```

### `commerce.invoice_ready`

- Ad: Ticari fatura taslağı hazır
- Ne zaman: Taslak kipte kesilen bir ticari faturanın taslağı hazır olduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `invoiceId` | `string` | hayır | Ticari fatura kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `purpose` | `string \| null` | hayır | Fatura gerekçesi Değerler: `CARD_SALE`, `BANK_SALE`, `CHAIN_ORDER`, `PAYOUT`, `ROOT_STOCK`, `ROOT_SYSTEM_SHARE`, `RETURN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.invoice_ready",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "invoiceId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "purpose": "CARD_SALE"
  }
}
```

### `commerce.invoice_failed`

- Ad: Ticari fatura kesilemedi
- Ne zaman: Bir ticari fatura kalıcı ya da uzun süren bir hata yüzünden kesilemediğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `invoiceId` | `string` | hayır | Ticari fatura kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `purpose` | `string \| null` | hayır | Fatura gerekçesi Değerler: `CARD_SALE`, `BANK_SALE`, `CHAIN_ORDER`, `PAYOUT`, `ROOT_STOCK`, `ROOT_SYSTEM_SHARE`, `RETURN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.invoice_failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "invoiceId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "purpose": "CARD_SALE"
  }
}
```

### `commerce.invoice_settings_required`

- Ad: Ticari fatura için fatura ayarı gerekiyor
- Ne zaman: Bir ticari fatura, eksik ya da geçersiz fatura serisi yüzünden beklediğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `invoiceId` | `string` | hayır | Ticari fatura kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `purpose` | `string \| null` | hayır | Fatura gerekçesi Değerler: `CARD_SALE`, `BANK_SALE`, `CHAIN_ORDER`, `PAYOUT`, `ROOT_STOCK`, `ROOT_SYSTEM_SHARE`, `RETURN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.invoice_settings_required",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "invoiceId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "purpose": "CHAIN_ORDER"
  }
}
```

### `commerce.invoice_manual_return_required`

- Ad: Ticari fatura elle iade edilmeli
- Ne zaman: Elle kesilen bir zincir faturasının satışı geri alınıp iade belgesi gerektiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `invoiceId` | `string` | hayır | Ticari fatura kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `purpose` | `string \| null` | hayır | Fatura gerekçesi Değerler: `CARD_SALE`, `BANK_SALE`, `CHAIN_ORDER`, `PAYOUT`, `ROOT_STOCK`, `ROOT_SYSTEM_SHARE`, `RETURN` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.invoice_manual_return_required",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "invoiceId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "purpose": "CHAIN_ORDER"
  }
}
```

### `commerce.pos_credential_changed`

- Ad: Sanal POS anahtarı değişti
- Ne zaman: Sanal POS anahtarı kaydedildiğinde ya da sınanıp etkinleştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `posCredentialId` | `string` | hayır | POS anahtarı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `change` | `string \| null` | hayır | Değişiklik Değerler: `SAVED`, `ACTIVATED` |
| `environment` | `string \| null` | hayır | Ortam Değerler: `LIVE`, `SANDBOX` |
| `environmentLabel` | `string \| null` | hayır | Ortamın adı |
| `apiKeyLast4` | `string \| null` | hayır | API anahtarının son 4 karakteri |
| `previousApiKeyLast4` | `string \| null` | hayır | Önceki anahtarın son 4 karakteri |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.pos_credential_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "posCredentialId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "change": "SAVED",
    "environment": "LIVE",
    "environmentLabel": "Canlı",
    "apiKeyLast4": "a1b2",
    "previousApiKeyLast4": "z9y8"
  }
}
```

### `commerce.price_review_opened`

- Ad: Fiyatlarınız gözden geçirilmeli
- Ne zaman: Alış fiyatı ya da komisyon değişince bazı satış fiyatlarınız gözden geçirilmeliyse.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `priceReviewId` | `string` | hayır | Fiyat uyarısı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `reviews` | `integer \| null` | hayır | Toplam satır |
| `netBelowTransfer` | `integer \| null` | hayır | Kart neti havalenin altında |
| `transferBelowPurchase` | `integer \| null` | hayır | Havale alışın altında |
| `autoFloored` | `integer \| null` | hayır | Tabana çekilen |
| `trigger` | `string \| null` | hayır | Değişikliğin türü Değerler: `FRANCHISE_RATE`, `DEALER_TERMS`, `PRICE_WRITE`, `TREE_CHANGE` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.price_review_opened",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "priceReviewId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "reviews": 2,
    "netBelowTransfer": 1,
    "transferBelowPurchase": 1,
    "autoFloored": 1,
    "trigger": "PRICE_WRITE"
  }
}
```

### `commerce.subscription_charge_upcoming`

- Ad: Abonelik ödemesi yaklaşıyor
- Ne zaman: Aylık abonelik ödemesi kayıtlı karttan çekilmeden 3 gün önce.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `subscriptionId` | `string` | hayır | Abonelik kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `planCode` | `string \| null` | hayır | Plan kodu |
| `chargeDate` | `string \| null` | hayır | Çekim günü |
| `amount` | `string \| null` | hayır | Plan ücreti |
| `cardLabel` | `string \| null` | hayır | Kart |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.subscription_charge_upcoming",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "subscriptionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "planCode": "STANDART",
    "chargeDate": "2026-11-01",
    "amount": "1200.00",
    "cardLabel": "Visa …0006"
  }
}
```

### `commerce.payment_method_expiring`

- Ad: Kayıtlı kartın süresi doluyor
- Ne zaman: Kayıtlı bir kartın son kullanma tarihine 30 gün kaldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `paymentMethodId` | `string` | hayır | Kayıtlı kart kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `expireMonth` | `integer \| null` | hayır | Son kullanma ayı |
| `expireYear` | `integer \| null` | hayır | Son kullanma yılı |
| `usedForSubscription` | `boolean \| null` | hayır | Abonelik kartı |
| `cardLabel` | `string \| null` | hayır | Kart |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "commerce.payment_method_expiring",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "paymentMethodId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "expireMonth": 11,
    "expireYear": 2026,
    "usedForSubscription": true,
    "cardLabel": "Visa …0006"
  }
}
```
