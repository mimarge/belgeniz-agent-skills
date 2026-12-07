# Webhook olayları — Kalemler ve stok

Zarf ve imza: [events-index.md](../events-index.md)

### `item.created`

- Ad: Kalem kartı açıldı
- Ne zaman: Yeni bir kalem kartı açıldığında; elle, belgeden ya da varyant olarak.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `baseUnit` | `string \| null` | hayır | Ana birim |
| `codeConflict` | `boolean` | hayır | Kod çakışması |
| `isVariant` | `boolean` | hayır | Varyant |
| `modelItemId` | `string \| null` | hayır | Model kalem |
| `documentId` | `string \| null` | hayır | Belge kimliği |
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
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "createdFrom": "MANUAL",
    "kind": "STOCK",
    "baseUnit": "C62",
    "codeConflict": false,
    "isVariant": false,
    "modelItemId": null,
    "documentId": null,
    "document": {},
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.updated`

- Ad: Kalem kartı güncellendi
- Ne zaman: Kalem kartının adı, kodu, birimi, KDV’si, satış fiyatı ya da arşiv durumu değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `changedFields` | `string[]` | hayır | Değişen alanlar Değerler: `name`, `code`, `kind`, `baseUnit`, `vatRate`, `salePrice`, `salePriceCurrency`, `archived` |
| `before` | `object` | hayır | Önceki değerler |
| `after` | `object` | hayır | Yeni değerler |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.updated",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "changedFields": [
      "name",
      "salePrice"
    ],
    "before": {
      "name": "Örnek kalem",
      "salePrice": "10.0000"
    },
    "after": {
      "name": "Örnek kalem (yeni)",
      "salePrice": "12.0000"
    },
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.imported`

- Ad: Kalem içe aktarma tamamlandı
- Ne zaman: Bir kalem içe aktarma işlemi tamamlandığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `event` | `object` | hayır | Olay ayrıntısı |
| `total` | `integer` | hayır | Toplam satır |
| `created` | `integer` | hayır | Yeni açılan |
| `exists` | `integer` | hayır | Zaten olan |
| `failed` | `integer` | hayır | Hatalı satır |
| `invalid` | `integer` | hayır | Geçersiz satır |
| `duplicate` | `integer` | hayır | Yinelenen satır |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.imported",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "batchId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "event": {},
    "total": 3,
    "created": 1,
    "exists": 1,
    "failed": 0,
    "invalid": 1,
    "duplicate": 0
  }
}
```

### `item.price_changed`

- Ad: Kalem satış fiyatı değişti
- Ne zaman: Bir kalemin kart ya da şube satış fiyatı değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `scope` | `string \| null` | hayır | Fiyat kapsamı Değerler: `card`, `branch` |
| `from` | `string \| null` | hayır | Önceki fiyat |
| `to` | `string \| null` | hayır | Yeni fiyat |
| `currency` | `string \| null` | hayır | Para birimi |
| `previousCurrency` | `string \| null` | hayır | Önceki para birimi |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.price_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "scope": "card",
    "from": "10.0000",
    "to": "12.0000",
    "currency": "TRY",
    "previousCurrency": "TRY",
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.adjustment_recorded`

- Ad: Stok düzeltmesi girildi (fire / sayım)
- Ne zaman: Bir kalem için fire ya da sayım düzeltmesi girildiğinde, değiştiğinde ya da silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `adjustmentId` | `string \| null` | hayır | Hareket kimliği |
| `kind` | `string \| null` | hayır | Hareket türü Değerler: `OPENING`, `COUNT`, `WASTE`, `OTHER` |
| `quantity` | `string \| null` | hayır | Miktar |
| `unit` | `string \| null` | hayır | Birim |
| `occurredOn` | `string \| null` | hayır | Hareket günü |
| `change` | `string \| null` | hayır | Değişim Değerler: `created`, `updated`, `deleted` |
| `previousQuantity` | `string \| null` | hayır | Önceki miktar |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.adjustment_recorded",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "adjustmentId": null,
    "kind": "COUNT",
    "quantity": "5.0000",
    "unit": "C62",
    "occurredOn": "2026-10-06",
    "change": "created",
    "previousQuantity": null,
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.variants_created`

- Ad: Kalem varyantları üretildi
- Ne zaman: Bir model kalemden varyant kartları üretildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `count` | `integer` | hayır | Üretilen varyant sayısı |
| `variantIds` | `string[]` | hayır | Varyantlar |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.variants_created",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "count": 2,
    "variantIds": [],
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.archived_but_used`

- Ad: Arşivli kalem yeni belgede kullanıldı
- Ne zaman: Arşivlenmiş bir kalem yeni bir belgede kullanıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `documentId` | `string \| null` | hayır | Belge kimliği |
| `lineNo` | `integer` | hayır | Satır no |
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
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.archived_but_used",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "ingest",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "documentId": "00000000-0000-4000-8000-000000000000",
    "lineNo": 2,
    "document": {
      "id": "00000000-0000-4000-8000-000000000000"
    },
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.purchase_price_changed`

- Ad: Kalem alış fiyatı değişti
- Ne zaman: Bir kalemin aynı tedarikçiden alış fiyatı, aynı şubedeki önceki alışa göre değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `from` | `string \| null` | hayır | Önceki alış fiyatı |
| `to` | `string \| null` | hayır | Yeni alış fiyatı |
| `currency` | `string \| null` | hayır | Para birimi |
| `changePercent` | `string \| null` | hayır | Değişim yüzdesi |
| `partyId` | `string \| null` | hayır | Cari |
| `documentId` | `string \| null` | hayır | Belge kimliği |
| `lineNo` | `integer` | hayır | Satır no |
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
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.purchase_price_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "ingest",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "from": "100.000000",
    "to": "112.000000",
    "currency": "TRY",
    "changePercent": "12.00",
    "partyId": null,
    "documentId": null,
    "lineNo": 3,
    "document": {},
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.attributes_changed`

- Ad: Kalem özellikleri değişti
- Ne zaman: Bir kalem kartının özellikleri (ör. renk, beden) değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `attributeKeys` | `string[]` | hayır | Değişen özellikler |
| `count` | `integer` | hayır | Değişen özellik sayısı |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.attributes_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "attributeKeys": [
      "renk"
    ],
    "count": 1,
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```

### `item.conversions_changed`

- Ad: Kalem birim çevrimleri değişti
- Ne zaman: Bir kalemin birim çevrimleri eklendiğinde, silindiğinde ya da değiştiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `itemId` | `string` | hayır | Kalem |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `units` | `string[]` | hayır | Değişen birimler |
| `baseUnit` | `string \| null` | hayır | Ana birim |
| `item` | `object` | hayır | Kalem kartı |
| `item.id` | `string` | hayır | Kalem kimliği |
| `item.code` | `string \| null` | hayır | Kod |
| `item.name` | `string \| null` | hayır | Ad |
| `item.kind` | `string \| null` | hayır | Tür Değerler: `STOCK`, `SERVICE` |
| `item.baseUnit` | `string \| null` | hayır | Ana birim |
| `item.vatRate` | `string \| null` | hayır | KDV oranı |
| `item.salePrice` | `string \| null` | hayır | Satış fiyatı |
| `item.salePriceCurrency` | `string \| null` | hayır | Satış para birimi |
| `item.codeConflict` | `boolean` | hayır | Kod çakışması |
| `item.createdFrom` | `string \| null` | hayır | Açılış kaynağı Değerler: `DOCUMENT`, `MANUAL`, `IMPORT` |
| `item.archived` | `boolean` | hayır | Arşivde |
| `item.archivedAt` | `string \| null` | hayır | Arşivlenme zamanı |
| `item.masterItemId` | `string \| null` | hayır | Ana kalem |
| `item.modelItemId` | `string \| null` | hayır | Model kalem |
| `item.isModel` | `boolean` | hayır | Model kart |
| `item.isVariant` | `boolean` | hayır | Varyant |
| `item.flagged` | `boolean` | hayır | Gözden geçirilecek |
| `item.flaggedAt` | `string \| null` | hayır | İşaretlenme zamanı |
| `item.tagIds` | `string[]` | hayır | Etiketler |
| `item.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.balance.actual` | `string \| null` | hayır | Fiili |
| `item.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.branches` | `object[]` | hayır | Şube stokları |
| `item.branches.branchId` | `string \| null` | hayır | Şube |
| `item.branches.balance` | `object \| null` | hayır | Stok bakiyesi |
| `item.branches.balance.actual` | `string \| null` | hayır | Fiili |
| `item.branches.balance.pendingIn` | `string \| null` | hayır | Bekleyen giriş |
| `item.branches.balance.pendingOut` | `string \| null` | hayır | Bekleyen çıkış |
| `item.branches.balance.available` | `string \| null` | hayır | Kullanılabilir |
| `item.branches.movementCount` | `integer \| null` | hayır | Hareket sayısı |
| `item.minStock` | `object[]` | hayır | Minimum stok |
| `item.minStock.branchId` | `string \| null` | hayır | Şube |
| `item.minStock.minQuantity` | `string \| null` | hayır | Minimum miktar |
| `item.lastSale` | `object \| null` | hayır | Son satış |
| `item.lastSale.unitPrice` | `string \| null` | hayır | Birim fiyat |
| `item.lastSale.unit` | `string \| null` | hayır | Birim |
| `item.lastSale.baseUnitPrice` | `string \| null` | hayır | Ana birim fiyatı |
| `item.lastSale.currency` | `string \| null` | hayır | Para birimi |
| `item.lastSale.date` | `string \| null` | hayır | Tarih |
| `item.lastSale.documentId` | `string \| null` | hayır | Belge kimliği |
| `item.lastSale.documentNumber` | `string \| null` | hayır | Belge numarası |
| `item.lastSale.partyId` | `string \| null` | hayır | Cari |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "item.conversions_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "itemId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "units": [
      "BX"
    ],
    "baseUnit": "C62",
    "item": {
      "id": "00000000-0000-4000-8000-000000000000"
    }
  }
}
```
