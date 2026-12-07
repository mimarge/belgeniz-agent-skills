# Webhook olayları — Ayarlar

Zarf ve imza: [events-index.md](../events-index.md)

### `connection.unhealthy`

- Ad: Bağlantı art arda başarısız (sorunlu)
- Ne zaman: E-posta bağlantınız ya da bir web kancası aboneliğiniz art arda başarısız olduğunda.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `connectionId` | `string` | hayır | Bağlantı |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `connectorId` | `string \| null` | hayır | Bağlayıcı |
| `consecutiveFailures` | `integer \| null` | hayır | Art arda hata sayısı |
| `lastErrorCode` | `string \| null` | hayır | Son hata kodu |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "connection.unhealthy",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "connectionId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "connectorId": "smtp",
    "consecutiveFailures": 5,
    "lastErrorCode": "SMTP_AUTH_FAILED"
  }
}
```

### `template.published`

- Ad: İleti şablonunun yeni sürümü kaydedildi
- Ne zaman: Bir ileti şablonunun yeni sürümü kaydedildiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `templateId` | `string` | hayır | Şablon katmanı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `versionId` | `string \| null` | hayır | Sürüm kimliği |
| `versionNo` | `integer \| null` | hayır | Sürüm no |
| `templateKey` | `string \| null` | hayır | Şablon anahtarı |
| `channel` | `string \| null` | hayır | Kanal Değerler: `email`, `in_app`, `sms` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "template.published",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "templateId": "00000000-0000-4000-8000-000000000000",
    "branchId": "00000000-0000-4000-8000-000000000000",
    "branchIds": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "origin": "system",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "versionId": "00000000-0000-4000-8000-000000000000",
    "versionNo": 2,
    "templateKey": "share-document",
    "channel": "email"
  }
}
```

### `metadata.folder_deleted`

- Ad: Klasör silindi
- Ne zaman: Bir klasör silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `folderId` | `string` | hayır | Silinen klasörün kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `scope` | `string \| null` | hayır | Düzey Değerler: `company`, `branch` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "metadata.folder_deleted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "folderId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "scope": "company"
  }
}
```

### `metadata.tag_deleted`

- Ad: Etiket silindi
- Ne zaman: Bir etiket silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `tagId` | `string` | hayır | Silinen etiketin kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `scope` | `string \| null` | hayır | Düzey Değerler: `company`, `branch` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "metadata.tag_deleted",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "tagId": "00000000-0000-4000-8000-000000000000",
    "branchId": "00000000-0000-4000-8000-000000000000",
    "branchIds": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "scope": "branch"
  }
}
```

### `routing_rule.changed`

- Ad: Yönlendirme kuralı değişti
- Ne zaman: Bir belge yönlendirme kuralı oluşturulduğunda, değiştiğinde ya da silindiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `routingRuleId` | `string` | hayır | Kural kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `change` | `string \| null` | hayır | Değişim Değerler: `created`, `updated`, `deleted` |
| `enabled` | `boolean \| null` | hayır | Etkin |
| `priority` | `integer \| null` | hayır | Öncelik |
| `changedFields` | `string[]` | hayır | Değişen alanlar Değerler: `enabled`, `priority`, `targetBranchId`, `name`, `condition` |
| `before` | `object` | hayır | Önceki değerler |
| `after` | `object` | hayır | Yeni değerler |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "routing_rule.changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "routingRuleId": "00000000-0000-4000-8000-000000000000",
    "branchId": "00000000-0000-4000-8000-000000000000",
    "branchIds": [
      "00000000-0000-4000-8000-000000000000"
    ],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "change": "updated",
    "enabled": false,
    "priority": 10,
    "changedFields": [
      "enabled"
    ],
    "before": {
      "enabled": true
    },
    "after": {
      "enabled": false
    }
  }
}
```

### `settings.changed`

- Ad: Firma / şube kullanım tercihi değişti
- Ne zaman: Firma ya da şube kullanım tercihi değiştirildiğinde ya da kaldırıldığında.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `preferenceId` | `string` | hayır | Tercih kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `key` | `string \| null` | hayır | Tercih |
| `layer` | `string \| null` | hayır | Katman Değerler: `tenant`, `branch` |
| `change` | `string \| null` | hayır | Değişim Değerler: `set`, `cleared` |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "settings.changed",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "preferenceId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "key": "mailbox.split_invoices",
    "layer": "tenant",
    "change": "set"
  }
}
```
