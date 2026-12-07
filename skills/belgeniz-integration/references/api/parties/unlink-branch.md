# Cari şube ilişkisini kaldır

`DELETE /v1/parties/{id}/branch-links/{branchId}`

- İşlem kimliği: `deletePartiesByIdBranchLinksByBranchId`
- Alan: Cariler
- Kademe: İleri
- Gereken izin: `party:branch_link`
- Ortam: Test ve canlı
- Sayfa: /api/parties/unlink-branch/

Carinin şubeyle ilişkisini kaldırır; ilişki yoksa değişiklik yapmaz.

O şubede carinin belgesi, tahsilat/tediyesi ya da şube kaydı (not, kişi, adres, limit…) varsa ilişki kaldırılmaz: 409 gövdesinde sayılar döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Cari kimliği (UUID). |
| `branchId` | path | `string` | evet | Şube kimliği (UUID). |
| `scope` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kaldırıldı (`removed: false` = ilişki yoktu). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Şube kapsamı istendi ama etkin şube belirlenemedi: anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- COMPANY_SCOPE_FORBIDDEN (403) — Firma geneli kapsam için yetki yok. Ne yapmalı: Şube kapsamında isteyin ya da anahtara firma yönetimi yetkisi verin. Bu uçta: `scope=company` anahtarda `company:manage` ister (firmanın tek etkin şubesi varsa istisna).
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Şube firmada yok (kimlik UUID değilse de aynı yanıt).
- PARTY_NOT_FOUND (404) — Cari bulunamadı. Ne yapmalı: Cari kimliğini cari listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir cari yok (kimlik UUID değilse de aynı yanıt).
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Yazımın şubesi pasif; pasif şubede yalnız okuma yapılabilir.
- PARTY_BRANCH_IN_USE (409) — Cari şubede kullanılıyor. Ne yapmalı: İlişkiyi koruyun ya da önce şubedeki şube kayıtlarını kaldırın; belgeli ve hareketli ilişki kaldırılamaz.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `party_id` | `string` | evet | — |
| `branch_id` | `string` | evet | — |
| `removed` | `boolean` | evet | — |

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/parties/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/branch-links/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "party_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "removed": true
}
```

Sayfa: https://docs.belgeniz.com/api/parties/unlink-branch/
