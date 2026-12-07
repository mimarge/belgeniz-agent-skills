# Webhook olayları — Raporlar

Zarf ve imza: [events-index.md](../events-index.md)

### `report_run.generated`

- Ad: Rapor üretildi
- Ne zaman: Bir rapor üretimi başarıyla ya da hatayla bittiğinde.

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reportRunId` | `string` | hayır | Rapor kaydı kimliği |
| `branchId` | `string \| null` | hayır | Şube |
| `branchIds` | `string[]` | hayır | Şubeler |
| `origin` | `string \| null` | hayır | Kayıt kökeni Değerler: `user`, `api`, `import`, `ingest`, `robot`, `system` |
| `actorUserId` | `string \| null` | hayır | İşlemi yapan kullanıcı |
| `batchId` | `string \| null` | hayır | Toplu işlem kimliği |
| `event` | `object` | hayır | Olay ayrıntısı |
| `originKind` | `string \| null` | hayır | Üreten Değerler: `USER`, `AUTOMATION`, `AGENT` |
| `status` | `string \| null` | hayır | Durum Değerler: `SUCCEEDED`, `FAILED` |
| `querySetId` | `string \| null` | hayır | Sorgu kümesi |
| `presetKey` | `string \| null` | hayır | Ön tanımlı rapor |

```json
{
  "id": "evt_eba076ae-7380-5f12-b2f8-8ce9efff8c68",
  "type": "report_run.generated",
  "version": 1,
  "createdAt": "2026-01-15T09:30:00.000Z",
  "data": {
    "reportRunId": "00000000-0000-4000-8000-000000000000",
    "branchId": null,
    "branchIds": [],
    "origin": "user",
    "actorUserId": null,
    "batchId": null,
    "event": {},
    "originKind": "USER",
    "status": "SUCCEEDED",
    "querySetId": null,
    "presetKey": "preset:sales_summary"
  }
}
```
