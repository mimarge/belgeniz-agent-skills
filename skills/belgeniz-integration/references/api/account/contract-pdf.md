# Sözleşme PDF'ini indir

`GET /v1/contracts/{id}/pdf`

- İşlem kimliği: `getContractsByIdPdf`
- Alan: Hesap ve kontör
- Kademe: İleri
- Gereken izin: `contract:view`
- Ortam: Test ve canlı
- Sayfa: /api/account/contract-pdf/

Karşılıklı imzalı sözleşmenin son PDF'ini imzalı baytlarıyla birebir döner.

Dosya depodan bütünlük denetimiyle okunur; dönen baytların SHA-256 özeti listedeki `sha256` ile aynıdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Sözleşmenin kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İmzalı sözleşme PDF'i. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Kimlik UUID değil, sözleşme yok ya da başka bir firmaya ait.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin. Bu uçta: Kayıt deposu meşgul; `Retry-After` süresi sonunda yeniden deneyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: PDF depodan okunamadı: sözleşme kaydı var ancak dosyanın depo kaydı bulunamadı ya da depo okuması başarısız oldu (depoya erişilemedi veya dosya bütünlük denetimini geçmedi). Depo kaydı eksikse yeniden deneme sonucu değiştirmez; geçici bir depo hatasında bir süre sonra yeniden deneyebilirsiniz. Sorun sürerse destekle iletişime geçin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/contracts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/pdf" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/account/contract-pdf/
