# Cariyi güncelle

`PATCH /v1/parties/{id}`

- İşlem kimliği: `patchPartiesById`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/parties/update/

Carinin unvan, vergi dairesi, iletişim, kredi limiti, tercih edilen etiket ve varsayılan e-Fatura profilini günceller.

Gönderilmeyen alan değişmez; null değer temizler. Kredi limiti ve tercih edilen etiket şubeye aittir (şube kapsamından yazılır; firma geneli kapsamda limit için `credit_limit_branch_id` verin). `preferred_einvoice_profile` ana kayıt alanıdır: yalnız `scope=company` ile yazılır, boş ya da null Otomatik'e döndürür. Kapsam verilmeyen yazım ŞUBE katmanına gider (etkin şubenin kendi değerleri); carinin ana kaydına yazmak için `scope=company` ve anahtarda `company:manage` gerekir. Kapsam (`scope`): `branch` etkin şubenin katmanı (`X-Branch`, yoksa anahtarın varsayılan ya da tek şubesi), `company` firma geneli ana kayıt. `scope=company` anahtarda `company:manage` ister; firmanın tek etkin şubesi varsa firma geneli o şubedir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (listede `id`, UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `name` | `string \| null` | hayır | — |
| `tax_office` | `string \| null` | hayır | — |
| `email` | `string \| null` | hayır | — |
| `phone` | `string \| null` | hayır | — |
| `credit_limit` | `string \| null` | hayır | — |
| `credit_limit_branch_id` | `string` | hayır | — |
| `preferred_receiver_alias` | `string \| null` | hayır | — |
| `preferred_einvoice_profile` | `string \| null` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncellendi. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı (yazımda kapsamsız istek de şube kapsamıdır) istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- CREDIT_LIMIT_BRANCH_MISMATCH (400) — Kredi limitinin şubesi kapsamla uyuşmuyor. Ne yapmalı: Limitin şubesini kapsamdaki şubeyle aynı verin ya da alanı kaldırın.
- CREDIT_LIMIT_BRANCH_ONLY (400) — Kredi limitinin şubesi belirtilmedi. Ne yapmalı: Limiti şube kapsamından yazın ya da limitin şubesini istekte verin.
- PREFERRED_ALIAS_BRANCH_ONLY (400) — Tercih edilen etiket şubeye aittir. Ne yapmalı: Tercih edilen etiketi şube kapsamından yazın.
- PREFERRED_PROFILE_MASTER_ONLY (400) — Varsayılan profil carinin ana kaydına aittir. Ne yapmalı: Profili firma geneli kapsamla ve firma yönetimi yetkili bir anahtarla yazın. Bu uçta: `preferred_einvoice_profile` carinin ana kaydına aittir: `scope=company` ve anahtarda `company:manage` ile yazın (kapsamsız yazım şube katmanıdır).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `credit_limit_branch_id` firmada yok ya da anahtarın erişemediği bir şube.
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi (etkin şube) pasif; pasif şubede yalnız okuma yapılabilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ok` | `boolean (true)` | evet | — |
| `target` | `object` | evet | Yazımın gittiği katman: `master` ana kayıt, `branch` şube katmanı. |
| `target.layer` | `string` | evet | Değerler: `branch`, `master` |
| `target.branch_id` | `string \| null` | evet | — |
| `target.align_branch_id` | `string \| null` | evet | — |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "ok": true,
  "target": {
    "layer": "branch",
    "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
    "align_branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/parties/update/
