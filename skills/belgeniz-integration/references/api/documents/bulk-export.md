# Belgeleri toplu dışa aktar

`POST /v1/documents/export`

- İşlem kimliği: `postDocumentsExport`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `document:export`
- Ortam: Test ve canlı
- Sayfa: /api/documents/bulk-export/

Seçilen belgeleri tek dosyada döner: XML ya da PDF içeren ZIP, birleştirilmiş tek PDF ya da belge veya kalem bazlı Excel. Sıra istekteki sırayı izler. PDF biçimlerinde tek istekte en çok 50, diğerlerinde 500 belge işlenir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `branch_scope` | query | `string` | hayır | `all`: belgeler anahtarın etkin şubesinde olmasa da işlenir. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | — |
| `format` | `string` | evet | Değerler: `xml-zip`, `pdf-zip`, `pdf-merge`, `excel-documents`, `excel-lines` |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Paket dosyası. |

## Hatalar

- EXPORT_TOO_MANY (400) — Tek istekte çok fazla belge istendi. Ne yapmalı: Belge listesini en çok 50 belgelik parçalara bölüp her parçayı ayrı istekle gönderin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymazsa döner; gövdede `issues[]` (alan yolu ve ileti) vardır.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Listedeki bir belge bile bulunamaz ya da görünmezse bütün istek reddedilir; dışa aktarma sessizce eksilmez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- EXPORT_PDF_FAILED (502) — PDF üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirin; sorun sürerse destekle iletişime geçin. Bu uçta: Yalnız `pdf-merge` biçiminde döner.
- EXPORT_TRANSFORM_FAILED (502) — Belge görüntüsü üretilemedi. Ne yapmalı: Belgeyi XML biçiminde indirmeyi deneyin; sorun sürerse destekle iletişime geçin. Bu uçta: Listedeki bir belgenin saklı XML'i yoksa ya da okunamazsa da döner; gövdedeki `reason` belgeyi adlandırır.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/export" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ],
    "format": "xml-zip"
  }'
```

Sayfa: https://docs.belgeniz.com/api/documents/bulk-export/
