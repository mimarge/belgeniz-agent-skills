# e-Arşiv rapor paketini indir

`GET /v1/earsiv/report-batches/{id}/export`

- İşlem kimliği: `getEarsivReportBatchesByIdExport`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `gib_report:manage`
- Ortam: Test ve canlı
- Sayfa: /api/documents/earsiv-batch-export/

Rapor paketinin imzalı XML'ini ya da HTML veya PDF görünümünü döner.

e-Arşiv raporu firma geneli bir işlemdir: bu uç yalnız bütün şubelere erişimi olan anahtarla çağrılabilir; tek ya da birkaç şubeyle sınırlı anahtar 403 alır. Rapor alıcıların kimlik ve ad bilgilerini içerir. XML her zaman indirilebilir; HTML ve PDF görünümü 5 MB'tan büyük raporda üretilmez (413, XML olarak indirin). HTML satır içi döner; XML ve PDF ek dosya adı taşır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Rapor paketinin kimliği (UUID). |
| `format` | query | `string` | hayır | Çıktı biçimi; varsayılan `xml`. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rapor XML'i (`application/xml`), HTML görünümü (`text/html`) ya da PDF'i (`application/pdf`). |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Paket kimliği UUID değil ya da `format` xml, html, pdf dışında.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtar bütün şubelere erişemiyor; e-Arşiv raporu firma geneli işlemdir.
- REPORT_BATCH_NOT_FOUND (404) — Rapor paketi bulunamadı. Ne yapmalı: Paket kimliğini rapor paketi listesinden alın.
- NO_SOURCE (409) — Belgenin saklı XML'i yok. Ne yapmalı: Belgenin durumunu denetleyin; gönderimi tamamlanmamış belgenin XML'i henüz saklanmamış olabilir. Bu uçta: Paketin imzalı rapor XML'i henüz yok.
- REPORT_TOO_LARGE_FOR_HTML (413) — Rapor görüntülenemeyecek kadar büyük. Ne yapmalı: Raporu XML olarak indirin.
- EXPORT_PDF_FAILED (502) — PDF üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirin; sorun sürerse destekle iletişime geçin.
- EXPORT_TRANSFORM_FAILED (502) — Belge görüntüsü üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirmeyi deneyin; sorun sürerse destekle iletişime geçin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Rapor XML'i depodan okunamadı (depo kaydı yok, depoya erişilemedi ya da dosya bütünlük denetimini geçmedi).

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/earsiv/report-batches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/export" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/documents/earsiv-batch-export/
