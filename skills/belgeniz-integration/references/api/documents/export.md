# Belgeyi dışa aktar

`GET /v1/documents/{id}/export`

- İşlem kimliği: `getDocumentsByIdExport`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/export/

Belgeyi XML (saklı UBL, olduğu gibi), HTML ya da PDF olarak döner. HTML ve PDF, belgenin şablonuyla üretilir; firmanın filigran kuralları uygulanır. Belge anahtarın etkin şubesinde olmalıdır (`branch_scope=all` bu süzgeci kaldırır).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `format` | query | `string` | hayır | Çıktı biçimi; varsayılan `html`. |
| `branch_scope` | query | `string` | hayır | `all`: belge anahtarın etkin şubesinde olmasa da indirilir (görme izni yine gerekir). |
| `require_signed` | query | `string` | hayır | `1` ve `format=xml`: giden e-Arşiv ailesi belgede yalnız imzalı XML döner. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belge istenen biçimde. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Yol kimliği UUID değilse ya da `format` xml, html, pdf dışındaysa döner.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge anahtarın etkin şubesinde değilse de döner; başka şubedeki belge için `branch_scope=all` verin.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- DOCUMENT_NOT_SIGNED (409) — Belgenin imzalı XML'i yok. Ne yapmalı: Belgenin durumunu portalda denetleyin; imzalı XML şartı olmadan indirmek için bu şartı kaldırın. Bu uçta: Yalnız `format=xml&require_signed=1` ile giden e-Arşiv ailesi belgelerde döner.
- DOCUMENT_NOT_SIGNED_YET (409) — Belgenin imzası sürüyor. Ne yapmalı: Belgenin imzası tamamlanınca isteği yineleyin. Bu uçta: Yalnız `format=xml&require_signed=1` ile giden e-Arşiv ailesi belgelerde döner.
- NO_SOURCE (409) — Belgenin saklı XML'i yok. Ne yapmalı: Belgenin durumunu denetleyin; gönderimi tamamlanmamış belgenin XML'i henüz saklanmamış olabilir.
- EXPORT_PDF_FAILED (502) — PDF üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirin; sorun sürerse destekle iletişime geçin. Bu uçta: Yalnız `format=pdf` isteğinde döner.
- EXPORT_TRANSFORM_FAILED (502) — Belge görüntüsü üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirmeyi deneyin; sorun sürerse destekle iletişime geçin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Saklama kaydı hiç yoksa yeniden deneme sonucu değiştirmez.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/export" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/documents/export/
