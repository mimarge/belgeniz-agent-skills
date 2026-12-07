# Belgeleri toplu işaretle

`POST /v1/documents/mark`

- İşlem kimliği: `postDocumentsMark`
- Alan: e-Belgeler
- Kademe: İleri
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/mark/

En çok 500 belgeyi arşivle/arşivden çıkar, ERP'ye aktarıldı işaretle/kaldır ya da okunmadı/yazdırılmadı yap.

Ayrıca `document:mark` izni gerekir. İşlem hepsi-ya-hiçtir: bir belge bulunamazsa ya da şubesi pasifse hiçbiri işaretlenmez. `unread` ve `unprinted` yalnız `scope: "all"` ile verilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `branch_scope` | query | `string` | hayır | `all`: belgeler anahtarın etkin şubesinde olmasa da işlenir. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ids` | `string[]` | hayır | İşaretlenecek belgelerin iç kimlikleri (1–500). |
| `mark` | `string` | hayır | Değerler: `unread`, `unprinted` |
| `scope` | `string ("all")` | hayır | Anahtarda kullanıcı yoktur; okunmadı/yazdırılmadı işareti yalnız herkes için kaldırılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İşaretlenen belge sayısı. |

## Hatalar

- USER_REQUIRED (400) — İşlem kullanıcı oturumu ister. Ne yapmalı: Kişisel işaretleri uygulamadan kullanıcı oturumuyla verin. Anahtarla yalnız arşiv ve ERP işaretleri ya da `scope: "all"` ile işaret temizliği yapılabilir. Bu uçta: Okundu/yazdırıldı işareti ya da yalnız kendim kapsamı kullanıcı ister; anahtarda kullanıcı yoktur.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Doğrulama ayrıntısı gövdedeki `issues` dizisindedir.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtarda `document:mark` izni yok.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Kimliklerden biri bulunamadı ya da görünmüyor; hiçbir belge işaretlenmez.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Etkin şube ya da belgelerden birinin şubesi pasif; hiçbir belge işaretlenmez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.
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
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/mark" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "ids": [
      "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
    ],
    "mark": "archive"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "updated": 1
}
```

Sayfa: https://docs.belgeniz.com/api/documents/mark/
