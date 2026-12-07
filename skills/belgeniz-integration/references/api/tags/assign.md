# Belge etiketlerini değiştir

`POST /v1/documents/tags`

- İşlem kimliği: `postDocumentsTags`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: `document:organize`
- Ortam: Test ve canlı
- Sayfa: /api/tags/assign/

Belgelere toplu olarak etiket ekler ve/veya kaldırır.

İşlem bütündür. `updated` istekteki tekil belge sayısıdır. Eklenen ya da kaldırılan her etiket için `document.tags_changed` webhook olayı üretilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | Belgelerin kimlikleri (1–500). |
| `add` | `string[]` | hayır | Eklenecek etiketlerin kimlikleri (en çok 20). |
| `remove` | `string[]` | hayır | Kaldırılacak etiketlerin kimlikleri (en çok 20). |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İşlenen belge sayısı. |

## Hatalar

- CROSS_BRANCH (400) — Kayıt başka şubeye ait. Ne yapmalı: Firma geneli bir etiket kullanın ya da kaydı önce etiketin şubesiyle ilişkilendirin. Bu uçta: Şubeye özel etiket yalnız o şubenin belgelerine eklenebilir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor ya da `add` ve `remove` ikisi de boş.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimliklerden en az biri yok ya da anahtarın şubelerinden görünmüyor; `reason` eksik belge sayısını verir.
- TAG_NOT_FOUND (404) — Etiket bulunamadı. Ne yapmalı: Etiket kimliklerini etiket listesinden alın; şubeye özel etiket için o şubeyi `X-Branch` başlığıyla seçin. Bu uçta: `add` içindeki bir etiket yok ya da görünmüyor. `remove` içindeki görünmeyen kimlik sessizce atlanır.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `updated` | `integer` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/tags" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ]
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "updated": 1
}
```

Sayfa: https://docs.belgeniz.com/api/tags/assign/
