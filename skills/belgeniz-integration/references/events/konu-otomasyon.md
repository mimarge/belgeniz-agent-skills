# Webhook olayları — Otomasyon

Zarf ve imza: [events-index.md](../events-index.md)

### `automation.run_failed`

- Ad: Otomasyon koşusu başarısız oldu
- Ne zaman: Bir otomasyon koşusu hatayla ya da süre aşımıyla bittiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `runId` | `string` | hayır | Koşu kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `flowId` | `string` | hayır | Akış |
| `flowKey` | `string \| null` | hayır | Akış anahtarı |
| `flowName` | `string \| null` | hayır | Akış adı |
| `flowSystem` | `boolean` | hayır | Sistem akışı |
| `status` | `string \| null` | hayır | Koşu durumu Değerler: `FAILED`, `TIMED_OUT` |
| `errorCode` | `string \| null` | hayır | Hata kodu |
| `triggerKey` | `string \| null` | hayır | Tetik |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "automation.run_failed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "runId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "flowId": "00000000-0000-4000-8000-000000000000",
    "flowKey": "ornek-akis",
    "flowName": "Örnek akış",
    "flowSystem": false,
    "status": "FAILED",
    "errorCode": "ORNEK_HATA",
    "triggerKey": "document.received"
  }
}
```

### `automation.run_blocked`

- Ad: Otomasyon koşusu engellendi
- Ne zaman: Bir koşu firma erişimi, kapalı özellik ya da kontör kilidi nedeniyle engellendiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `runId` | `string` | hayır | Koşu kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `flowId` | `string` | hayır | Akış |
| `flowKey` | `string \| null` | hayır | Akış anahtarı |
| `flowName` | `string \| null` | hayır | Akış adı |
| `flowSystem` | `boolean` | hayır | Sistem akışı |
| `status` | `string \| null` | hayır | Koşu durumu Değerler: `BLOCKED` |
| `errorCode` | `string \| null` | hayır | Hata kodu |
| `triggerKey` | `string \| null` | hayır | Tetik |
| `blockedReason` | `string \| null` | hayır | Engel gerekçesi Değerler: `access_suspended`, `feature_disabled`, `credit_locked`, `publisher_revoked` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "automation.run_blocked",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "runId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "flowId": "00000000-0000-4000-8000-000000000000",
    "flowKey": "ornek-akis",
    "flowName": "Örnek akış",
    "flowSystem": false,
    "status": "BLOCKED",
    "errorCode": null,
    "triggerKey": "document.received",
    "blockedReason": "access_suspended"
  }
}
```

### `automation.flow_health_changed`

- Ad: Akış sağlığı değişti
- Ne zaman: Bir akışın sağlık durumu değiştiğinde (ör. soğumaya alındı, sahipsiz kaldı).

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `flowId` | `string` | hayır | Akış |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `flowKey` | `string \| null` | hayır | Akış anahtarı |
| `flowName` | `string \| null` | hayır | Akış adı |
| `flowSystem` | `boolean` | hayır | Sistem akışı |
| `from` | `string \| null` | hayır | Önceki sağlık durumu Değerler: `ok`, `ownerless`, `throttled`, `cooldown` |
| `to` | `string \| null` | hayır | Yeni sağlık durumu Değerler: `ok`, `ownerless`, `throttled`, `cooldown` |
| `cooldownUntil` | `string \| null` | hayır | Soğuma bitişi |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "automation.flow_health_changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "flowId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "flowKey": "ornek-akis",
    "flowName": "Örnek akış",
    "flowSystem": false,
    "from": "ok",
    "to": "cooldown",
    "cooldownUntil": null
  }
}
```

### `automation.scan_truncated`

- Ad: Tarama sınırı aşıldı
- Ne zaman: Bir taramada eşleşen kayıt sayısı üst sınırı aştığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `flowId` | `string` | hayır | Akış |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `flowKey` | `string \| null` | hayır | Akış anahtarı |
| `flowName` | `string \| null` | hayır | Akış adı |
| `flowSystem` | `boolean` | hayır | Sistem akışı |
| `matched` | `integer \| null` | hayır | Eşleşen kayıt sayısı |
| `firedAt` | `string \| null` | hayır | Tarama zamanı |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "automation.scan_truncated",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "flowId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "flowKey": "ornek-akis",
    "flowName": "Örnek akış",
    "flowSystem": false,
    "matched": 5000,
    "firedAt": "2026-01-15T09:30:00.000Z"
  }
}
```
