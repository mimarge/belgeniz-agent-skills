# Logoyu kaldır

`DELETE /v1/branding/logo`

- İşlem kimliği: `deleteBrandingLogo`
- Alan: Marka
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branding/logo-delete/

Firma ya da şube düzeyindeki logoyu kaldırır.

Şube logosu kaldırılınca belgelerde firma logosu kullanılır. Daha önce gönderilmiş e-postalarda geçen logo dosyası korunur. Düzey izni: firma logosu için `branding:manage_company`, şube logosu için `branding:manage`. Portal kullanıcılarında şube izni hedef şubede aranır; API anahtarının izinleri bütün şubelerinde aynıdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `level` | query | `string` | evet | Hangi düzeyin logosu: `company` (firma) ya da `branch` (şube). |
| `branchId` | query | `string` | hayır | `level=branch` için hedef şube; verilmezse isteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 204 | Kaldırıldı (gövde yok). |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `level` eksik ya da `company`/`branch` değil, `branchId` geçersiz uzunlukta ya da tanınmayan bir sorgu parametresi gönderildi.
- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `level=branch`: hedef şube belirlenemedi (`branchId` ve `X-Branch` yok, anahtarın varsayılan ya da tek şubesi yok).
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtarda düzeyin izni yok: `level=company` için `branding:manage_company`, `level=branch` için `branding:manage`.
- LOGO_NOT_FOUND (404) — Logo bulunamadı. Ne yapmalı: Güncel logo kimliğini ve düzeyini logo görünümünden okuyup isteği yineleyin. Bu uçta: Bu düzeyde kaldırılacak logo yok.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `level=branch`: `branchId` geçerli bir şube kimliği değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: `level=branch`: hedef şube pasif; pasif şubenin logosu değiştirilemez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Logo kaydı silinemedi.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl -X DELETE "https://api-sandbox.belgeniz.com/v1/branding/logo?level=company" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/branding/logo-delete/
