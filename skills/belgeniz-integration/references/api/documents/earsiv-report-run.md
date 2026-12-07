# e-Arşiv rapor koşumu başlat

`POST /v1/earsiv/report-runs`

- İşlem kimliği: `postEarsivReportRuns`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `gib_report:manage`
- Ortam: Test ve canlı
- Sayfa: /api/documents/earsiv-report-run/

Son güne kadar raporlanmamış e-Arşiv, e-MM ve e-SMM belgeleri için rapor paketlerini üretip iletime verir.

e-Arşiv raporu firma geneli bir işlemdir: bu uç yalnız bütün şubelere erişimi olan anahtarla çağrılabilir; tek ya da birkaç şubeyle sınırlı anahtar 403 alır. 202, raporun üretilip GİB'e iletim iş akışına verildiği anlamına gelir; iletim eşzamansızdır ve geçici olarak bekletilebilir. İlerleme `batchState` alanından izlenir: null ya da 0 oluşturuldu, 10 kuyrukta, 15 işleniyor, 30 raporlandı, 150 ve üstü GİB reddi. Raporlanacak belge ve yarım kalmış iletim yoksa 204 döner (gövdesiz).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `upto_day` | `string` | hayır | Raporlanacak son gün (YYYY-AA-GG, dahil). Verilmezse dün (İstanbul saatine göre). |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 202 | Rapor paketleri üretildi ya da yarım iletimler yeniden başlatıldı. |
| 204 | Raporlanacak belge yok; yarım kalmış iletim de yok. |

## Hatalar

- INVALID_UPTO_DAY (400) — Rapor son günü geçersiz. Ne yapmalı: Son günü YYYY-AA-GG biçiminde gönderin ya da alanı göndermeyin; verilmezse dün (İstanbul) kullanılır. Bu uçta: `upto_day` YYYY-AA-GG değil ya da takvimde olmayan bir gün.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtar bütün şubelere erişemiyor; e-Arşiv raporu firma geneli işlemdir.
- REPORT_RUN_IN_PROGRESS (409) — Rapor koşumu zaten sürüyor. Ne yapmalı: Süren koşumun bitmesini bekleyin; ilerlemeyi rapor paketi listesinden izleyin ve gerekirse sonra yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- REPORT_GENERATE_FAILED (503) — Rapor paketi üretilemedi. Ne yapmalı: Kısa bir süre bekleyip koşumu yineleyin; sorun sürerse destekle iletişime geçin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- WORKFLOW_UNAVAILABLE (503) — Yanıt işlemi geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: Rapor koşumu başlatılamadı; hiçbir paket oluşmadı.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `uptoDay` | `string` | evet | Koşumun son günü (YYYY-AA-GG). |
| `batches` | `object[]` | evet | Bu koşumda oluşan rapor paketleri. |
| `batches.type` | `string` | evet | Rapor türü: e-Arşiv fatura, e-MM ya da e-SMM. Değerler: `EARSIV`, `EMM`, `ESMM` |
| `batches.batchId` | `string` | evet | Oluşan rapor paketinin kimliği. |
| `batches.reportNo` | `string` | evet | Rapor numarası. |
| `batches.docCount` | `integer` | evet | Pakete giren belge sayısı. |
| `batches.cancelCount` | `integer` | evet | Pakette bildirilen iptal sayısı. |
| `batches.workflowId` | `string` | evet | İletim iş akışının kimliği. |
| `reopened` | `object[]` | evet | Daha önce oluşup iletimi yarım kalan ve yeniden iletime verilen paketler. |
| `reopened.batchId` | `string` | evet | — |
| `reopened.workflowId` | `string` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/earsiv/report-runs" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 202`

```json
{
  "uptoDay": "örnek",
  "batches": [
    {
      "type": "EARSIV",
      "batchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "reportNo": "örnek",
      "docCount": 1,
      "cancelCount": 1,
      "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    }
  ],
  "reopened": [
    {
      "batchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "workflowId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/documents/earsiv-report-run/
