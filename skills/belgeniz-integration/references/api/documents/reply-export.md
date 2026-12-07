# Yanıt belgesini dışa aktar

`GET /v1/documents/{id}/replies/{uuid}/export`

- İşlem kimliği: `getDocumentsByIdRepliesByUuidExport`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/reply-export/

Belgeye ait bir yanıt belgesini (e-İrsaliye yanıtı ya da ticari fatura yanıtı; giden ya da gelen) XML, HTML ya da PDF olarak döner. Görüntü sistemin varsayılan şablonuyla üretilir; filigran uygulanmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `uuid` | path | `string` | evet | Yanıt belgesinin kendi UUID'si (belgenin yanıt belgeleri listesinden). |
| `format` | query | `string` | hayır | Çıktı biçimi; varsayılan `html`. |
| `branch_scope` | query | `string` | hayır | `all`: belge anahtarın etkin şubesinde olmasa da okunur (görme izni yine gerekir). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Yanıt belgesi istenen biçimde. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Yol kimliklerinden biri UUID değilse ya da `format` xml, html, pdf dışındaysa döner.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge anahtarın etkin şubesinde değilse de döner; başka şubedeki belge için `branch_scope=all` verin.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- REPLY_NOT_FOUND (404) — Yanıt belgesi bulunamadı. Ne yapmalı: Yanıt kimliğini belgenin yanıt belgeleri listesinden alın.
- EXPORT_PDF_FAILED (502) — PDF üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirin; sorun sürerse destekle iletişime geçin. Bu uçta: Yalnız `format=pdf` isteğinde döner.
- EXPORT_TRANSFORM_FAILED (502) — Belge görüntüsü üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirmeyi deneyin; sorun sürerse destekle iletişime geçin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.
- STORAGE_UNAVAILABLE (503) — Belge deposu geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/replies/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/export" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/documents/reply-export/
