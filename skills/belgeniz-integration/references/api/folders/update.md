# Klasörü güncelle

`PATCH /v1/folders/{id}`

- İşlem kimliği: `patchFoldersById`
- Alan: Klasör ve etiketler
- Kademe: İleri
- Gereken izin: `metadata:manage` ya da `metadata:manage_company`
- Ortam: Test ve canlı
- Sayfa: /api/folders/update/

Klasörün adını, üstünü ya da sırasını değiştirir.

Klasörün düzeyi (firma ya da şube) sonradan değişmez; yeni üst aynı düzeyde olmalıdır. Taşınan alt ağaçla birlikte derinlik en çok 3 düzeydir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Klasörün kimliği (UUID). Biçimi bozuk kimlik bulunamayan kayıt gibi yanıtlanır. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string` | hayır | Yeni ad (1–60 karakter). |
| `parent_id` | `string \| null` | hayır | Yeni üst klasör; `null` klasörü köke taşır. |
| `display_order` | `integer` | hayır | Kardeşler arasındaki sıra (0–9999). |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel klasör. |

## Hatalar

- FOLDER_CYCLE (400) — Klasör kendi altına taşınamaz. Ne yapmalı: Klasörün kendi alt ağacında olmayan bir üst klasör seçin ya da klasörü köke taşıyın.
- FOLDER_SCOPE_MISMATCH (400) — Firma ve şube klasörü iç içe olamaz. Ne yapmalı: Üst klasörle aynı düzeyde bir klasör açın ya da düzeyi uyan başka bir üst klasör seçin.
- FOLDER_TOO_DEEP (400) — Klasör derinlik sınırı aşıldı. Ne yapmalı: Daha üst düzeyde bir klasör seçin ya da ağacı sadeleştirip isteği yineleyin. Bu uçta: Klasör ağacı en çok 3 düzeydir.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor (eksik ya da fazla alan, uzunluk, biçim).
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: Firma geneli tanımı açmak, değiştirmek ya da silmek için anahtarda `metadata:manage_company` izni gerekir.
- FOLDER_NOT_FOUND (404) — Klasör bulunamadı. Ne yapmalı: Klasör kimliğini klasör listesinden alıp isteği yineleyin. Bu uçta: Klasör ya da `parent_id` ile verilen yeni üst klasör yok veya görünmüyor.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Şube düzeyindeki tanımın şubesi pasif; firma geneli tanımlarda uygulanmaz.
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
| `parent_id` | `string \| null` | evet | Üst klasör; kökte null. |
| `display_order` | `integer` | evet | — |
| `branch_id` | `string \| null` | evet | Şube klasöründe şube kimliği; firma klasöründe null. |
| `level` | `string` | evet | `company` = firma geneli tanım (bütün şubelerde görünür), `branch` = şubeye özel. Değerler: `company`, `branch` |
| `editable` | `boolean` | evet | Anahtarın bu tanımı değiştirme ya da silme yetkisi var mı. |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/folders/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "parent_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "display_order": 1,
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "level": "company",
  "editable": true
}
```

Sayfa: https://docs.belgeniz.com/api/folders/update/
