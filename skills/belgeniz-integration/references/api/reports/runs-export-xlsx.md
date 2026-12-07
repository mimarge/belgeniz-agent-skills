# Rapor kaydını Excel indir

`GET /v1/report-runs/{id}/export.xlsx`

- İşlem kimliği: `getReportRunsByIdExportXlsx`
- Alan: Raporlar
- Kademe: İleri
- Gereken izin: `analytics:view`
- Ortam: Test ve canlı
- Sayfa: /api/reports/runs-export-xlsx/

Biten bir rapor kaydını Excel (xlsx) dosyası olarak döner.

Çıktı kaydın anlık görüntüsünden üretilir (veri yeniden çekilmez); ilk istekte üretilip saklanır, sonraki istekler saklanan dosyayı döner. Yalnız `SUCCEEDED` kayıttan çıktı alınır. Kayıt yalnız onu üreten anahtara ve `analytics:manage` sahibine görünür; kaydın veri ailelerinin görme izinleri de gerekir. Görülemeyen kayıt 404 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Rapor kaydının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Excel dosyası. |

## Hatalar

- REPORT_RUN_NOT_FOUND (404) — Rapor kaydı bulunamadı. Ne yapmalı: Kimliği rapor kayıtları listesinden alıp isteği yineleyin. Bu uçta: Kayıt yok, kimlik UUID değil, süresi dolup silinmiş ya da anahtar bu kaydı göremiyor.
- REPORT_RUN_FAILED (409) — Rapor kaydı başarısız. Ne yapmalı: Raporu yeniden üretin ve yeni kaydın çıktısını isteyin. Bu uçta: Kayıt başarısız bitti (`FAILED`); çıktı alınamaz. Raporu yeniden üretin.
- REPORT_RUN_NOT_FINISHED (409) — Rapor henüz üretiliyor. Ne yapmalı: Kaydın durumunu okuyun; tamamlanınca isteği yineleyin. Bu uçta: Kayıt hâlâ üretiliyor (`RUNNING`); bitince yineleyin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/report-runs/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/export.xlsx" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/reports/runs-export-xlsx/
