# Belgeleri klasöre taşı

`POST /v1/documents/assign-folder`

- İşlem kimliği: `postDocumentsAssignFolder`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: `document:organize`
- Ortam: Test ve canlı
- Sayfa: /api/folders/assign/

Belgeleri toplu olarak bir klasöre taşır ya da klasörden çıkarır.

İşlem bütündür: belgelerden biri bulunamaz ya da kurala uymazsa hiçbiri taşınmaz. Firma geneli klasöre her şubenin belgesi girer. Her taşınan belge için `document.folder_changed` webhook olayı üretilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | evet | Taşınacak belgelerin kimlikleri (1–500). |
| `folder_id` | `string \| null` | evet | Hedef klasör; `null` belgeleri klasörden çıkarır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taşınan belge sayısı. |

## Hatalar

- CROSS_BRANCH (400) — Kayıt başka şubeye ait. Ne yapmalı: Firma geneli bir etiket kullanın ya da kaydı önce etiketin şubesiyle ilişkilendirin. Bu uçta: Şubeye özel klasöre yalnız o şubenin belgeleri taşınabilir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor (eksik ya da fazla alan, uzunluk, biçim).
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimliklerden en az biri yok ya da anahtarın şubelerinden görünmüyor; `reason` eksik belge sayısını verir. Hiçbir belge taşınmaz.
- FOLDER_NOT_FOUND (404) — Klasör bulunamadı. Ne yapmalı: Klasör kimliğini klasör listesinden alıp isteği yineleyin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Hedef şube klasörünün şubesi pasif.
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
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/assign-folder" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ],
    "folder_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "updated": 1
}
```

Sayfa: https://docs.belgeniz.com/api/folders/assign/
