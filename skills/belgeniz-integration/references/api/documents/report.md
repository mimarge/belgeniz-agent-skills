# Belgenin raporlarını getir

`GET /v1/documents/{id}/report`

- İşlem kimliği: `getDocumentsByIdReport`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/report/

Belgenin bağlı olduğu e-Arşiv rapor paketlerini ve her paketin durum geçişlerini döner. Bir belge iki pakette yer alabilir: gönderildiği rapor ve iptalinin bildirildiği rapor; ikisi aynı paketse tek kayıt döner. Henüz bir pakete girmemiş belge 404 alır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belgenin rapor kayıtları, önce gönderim. |

## Hatalar

- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimlik UUID değilse de bu yanıt döner.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- REPORT_NOT_FOUND (404) — Belge henüz bir rapora girmedi. Ne yapmalı: Rapor paketi oluşunca isteği yineleyin; belgenin durumunu belge listesinden izleyin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reports` | `object[]` | evet | — |
| `reports.kind` | `string` | evet | `ISSUE`: belgenin gönderildiği rapor; `CANCEL`: iptalinin bildirildiği rapor. Değerler: `ISSUE`, `CANCEL` |
| `reports.batch` | `object` | evet | — |
| `reports.batch.id` | `string` | evet | — |
| `reports.batch.report_no` | `string` | evet | — |
| `reports.batch.section_no` | `integer \| null` | evet | — |
| `reports.batch.type` | `string` | evet | Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` |
| `reports.batch.period_date` | `string` | evet | Rapor dönemi günü (YYYY-MM-DD). |
| `reports.batch.batch_state` | `integer \| null` | evet | — |
| `reports.batch.state_label` | `string` | evet | — |
| `reports.batch.summary` | `string` | evet | Üç değerli özet: bekliyor / başarılı / başarısız. Değerler: `pending`, `successful`, `failed` |
| `reports.batch.signed_at` | `string \| null` | evet | — |
| `reports.batch.created_at` | `string` | evet | — |
| `reports.history` | `object[]` | evet | Durum geçişleri, eskiden yeniye. |
| `reports.history.state` | `integer` | evet | Rapor paketi durum kodu (ör. 0 oluşturuldu, 10 gönderildi, 30 raporlandı). |
| `reports.history.state_label` | `string` | evet | — |
| `reports.history.note` | `string \| null` | evet | GİB notu; varsa. |
| `reports.history.at` | `string` | evet | Geçişin zamanı (ISO 8601). |
| `reports.document_count` | `integer` | evet | — |
| `reports.cancel_count` | `integer` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/report" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "reports": [
    {
      "kind": "ISSUE",
      "batch": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "report_no": "örnek",
        "section_no": 1,
        "type": "EFATURA",
        "period_date": "örnek",
        "batch_state": 1,
        "state_label": "örnek",
        "summary": "pending",
        "signed_at": "2026-12-01T09:00:00Z",
        "created_at": "2026-12-01T09:00:00Z"
      },
      "history": [
        {}
      ],
      "document_count": 1,
      "cancel_count": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/report/
