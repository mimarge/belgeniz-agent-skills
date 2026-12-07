# Etiketi güncelle

`PATCH /v1/tags/{id}`

- İşlem kimliği: `patchTagsById`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: `metadata:manage` ya da `metadata:manage_company`
- Ortam: Test ve canlı
- Sayfa: /api/tags/update/

Etiketin adını ya da rengini değiştirir.

Etiketin düzeyi (firma ya da şube) sonradan değişmez.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Etiketin kimliği (UUID). Biçimi bozuk kimlik bulunamayan kayıt gibi yanıtlanır. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | Yeni ad (1–40 karakter). |
| `color` | `string` | hayır | Yeni renk, `#RRGGBB` biçiminde. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel etiket. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor (eksik ya da fazla alan, uzunluk, biçim).
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma geneli tanımı açmak, değiştirmek ya da silmek için anahtarda `metadata:manage_company` izni gerekir.
- TAG_NOT_FOUND (404) — Etiket bulunamadı. Ne yapmalı: Etiket kimliklerini etiket listesinden alın; şubeye özel etiket için o şubeyi `X-Branch` başlığıyla seçin.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Şube düzeyindeki tanımın şubesi pasif; firma geneli tanımlarda uygulanmaz.
- TAG_EXISTS (409) — Bu adla etiket zaten var. Ne yapmalı: Başka bir ad seçin ya da mevcut etiketi kullanın. Bu uçta: Firma etiketi adı firmanın tamamında, şube etiketi adı firma etiketleri ve o şubede tekildir.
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
| `id` | `string` | evet | — |
| `name` | `string` | evet | — |
| `color` | `string` | evet | `#RRGGBB`. |
| `branch_id` | `string \| null` | evet | — |
| `level` | `string` | evet | `company` = firma geneli tanım (bütün şubelerde görünür), `branch` = şubeye özel. Değerler: `company`, `branch` |
| `editable` | `boolean` | evet | Anahtarın bu tanımı değiştirme ya da silme yetkisi var mı. |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/tags/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{}'
```
Örnek gövde şemadan üretilemedi; alanlar için yukarıdaki İstek gövdesi tablosuna bakın.

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "name": "örnek",
  "color": "örnek",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "level": "company",
  "editable": true
}
```

Sayfa: https://docs.belgeniz.com/api/tags/update/
