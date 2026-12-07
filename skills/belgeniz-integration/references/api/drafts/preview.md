# Taslağı önizle

`GET /v1/edocuments/drafts/{id}/preview`

- İşlem kimliği: `getEdocumentsDraftsByIdPreview`
- Alan: Taslaklar
- Kademe: Temel
- Gereken izin: `draft:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/preview/

Taslaktan belge numarası yer tutucusuyla UBL kurar, taslağın şablonuyla (yoksa türün varsayılanıyla) HTML ya da PDF olarak çizer. Firmanın taslak filigranı uygulanır. Eksik taslak çizilemez; doğrulama yapılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Taslağın kimliği (UUID). |
| `format` | query | `string` | hayır | — |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taslak görüntüsü. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Anahtarın birden çok şubesi var, varsayılan şubesi yok; `branchId` ya da `X-Branch` verilmedi.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: `format` html ya da pdf değilse döner.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Sorgudaki `branchId` anahtarın şubelerinden biri değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Sorgudaki `branchId` firmada bir şube değil.
- DRAFT_NOT_FOUND (404) — Taslak bulunamadı. Ne yapmalı: Taslak kimliğini taslak listesinden alın ve doğru şubeyi seçin. Bu uçta: Kimlik bozuksa ya da taslak anahtarın erişebildiği hiçbir şubede yoksa döner.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Taslak var, ancak anahtarın bu belge türünde taslak görme izni yok.
- DRAFT_OTHER_BRANCH (409) — Taslak başka bir şubede. Ne yapmalı: İsteği yanıttaki şube kimliğiyle (`X-Branch` başlığı ya da `branchId`) yineleyin. Bu uçta: Taslak etkin şubede değil ama anahtarın erişebildiği başka bir şubede; `branchId` ile o şubeyi verin.
- DRAFT_NOT_RENDERABLE (422) — Taslak henüz görüntülenemiyor. Ne yapmalı: Taslağı tamamlayıp kaydedin, sonra isteği yineleyin.
- DRAFT_TEMPLATE_EMBED_FAILED (422) — Şablon taslağa gömülemedi. Ne yapmalı: Destekle iletişime geçin.
- TEMPLATE_DEFAULT_NOT_SET (422) — Varsayılan görünüm şablonu tanımlı değil. Ne yapmalı: Portalda görünüm şablonları ekranından belge türünün varsayılan şablonunu seçin ya da istekte şablon kimliği verin. Bu uçta: Taslakta şablon seçili değilse döner.
- TEMPLATE_NOT_FOUND (422) — Şablon bulunamadı. Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin. Bu uçta: Taslağa kayıtlı şablon ne şubenin ne de firmanın etkin şablonları arasında.
- DRAFT_PREVIEW_PDF_FAILED (502) — Taslağın PDF'i üretilemedi. Ne yapmalı: HTML biçimini deneyin; sorun sürerse destekle iletişime geçin.
- DRAFT_PREVIEW_TRANSFORM_FAILED (502) — Taslak görüntüsü üretilemedi. Ne yapmalı: Taslağın şablonunu denetleyin; sorun sürerse destekle iletişime geçin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Şablon bağlamı ya da taslak okunamadı; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/edocuments/drafts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/preview" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/drafts/preview/
