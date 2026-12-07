# Logo yerleşimini güncelle

`PATCH /v1/branding/logo/placement`

- İşlem kimliği: `patchBrandingLogoPlacement`
- Alan: Marka
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branding/logo-placement/

Logonun belgedeki ölçeğini ve kaymasını değiştirir.

Görsel, kimlik ve içerik adresi değişmez. Alanı null göndermek o alanı varsayılana döndürür; üçünü null göndermek yerleşimi sıfırlar. Düzey izni: firma logosu için `branding:manage_company`, şube logosu için `branding:manage`. Portal kullanıcılarında şube izni hedef şubede aranır; API anahtarının izinleri bütün şubelerinde aynıdır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `level` | query | `string` | evet | Hangi düzeyin logosu: `company` (firma) ya da `branch` (şube). |
| `branchId` | query | `string` | hayır | `level=branch` için hedef şube; verilmezse isteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `scale` | `number \| null` | evet | Ölçek; null varsayılan. |
| `offsetX` | `integer \| null` | evet | Yatay kayma (tam sayı piksel); null varsayılan. |
| `offsetY` | `integer \| null` | evet | Dikey kayma (tam sayı piksel); null varsayılan. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel logo. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `level` eksik ya da `company`/`branch` değil, `branchId` geçersiz uzunlukta ya da tanınmayan bir sorgu parametresi gönderildi.
- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `level=branch`: hedef şube belirlenemedi (`branchId` ve `X-Branch` yok, anahtarın varsayılan ya da tek şubesi yok).
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Yerleşim geçersiz: üç alan da gönderilmeli (sayı ya da null); ölçek 0.5–1, yatay -16…240, dikey -24…24 piksel (tam sayı). Bu denetim sorgu parametrelerinden önce çalışır.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtarda düzeyin izni yok: `level=company` için `branding:manage_company`, `level=branch` için `branding:manage`.
- LOGO_NOT_FOUND (404) — Logo bulunamadı. Ne yapmalı: Güncel logo kimliğini ve düzeyini logo görünümünden okuyup isteği yineleyin. Bu uçta: Bu düzeyde logo yok; yerleşim logonun özelliğidir, logosuz kaydedilmez.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `level=branch`: `branchId` geçerli bir şube kimliği değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: `level=branch`: hedef şube pasif; pasif şubenin logosu değiştirilemez.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Logo kaydı güncellenemedi.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Logo kimliği; içerik değişince (yeni yükleme) yeni kimlik verilir. |
| `level` | `string` | evet | `company`: firma logosu, `branch`: şube logosu. Değerler: `company`, `branch` |
| `branchId` | `string \| null` | evet | Şube logosunun şubesi; firma logosunda null. |
| `contentType` | `string` | evet | İçerikten belirlenen tür. Değerler: `image/png`, `image/svg+xml`, `image/webp` |
| `width` | `integer` | evet | Piksel genişlik (SVG'de kök elemandan). |
| `height` | `integer` | evet | — |
| `byteSize` | `integer` | evet | Saklanan dosyanın bayt boyutu (PNG yeniden kodlandığı için yüklenenden farklı olabilir). |
| `sha256` | `string` | evet | Saklanan baytların SHA-256 özeti (64 onaltılık); içerik ucunun `ETag` değeri. |
| `placement` | `object` | evet | Belgedeki yerleşim; kaydedilmemiş alan varsayılan değerle döner. |
| `placement.scale` | `number` | evet | Ölçek (0.5–1). |
| `placement.offsetX` | `integer` | evet | Yatay kayma (piksel). |
| `placement.offsetY` | `integer` | evet | Dikey kayma (piksel). |
| `createdAt` | `string` | evet | Yükleme anı (ISO 8601). |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/branding/logo/placement?level=company" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "scale": 1,
    "offsetX": 1,
    "offsetY": 1
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "level": "company",
  "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "contentType": "image/png",
  "width": 1,
  "height": 1,
  "byteSize": 1,
  "sha256": "örnek",
  "placement": {
    "scale": 1,
    "offsetX": 1,
    "offsetY": 1
  },
  "createdAt": "2026-12-01T09:00:00Z"
}
```

Sayfa: https://docs.belgeniz.com/api/branding/logo-placement/
