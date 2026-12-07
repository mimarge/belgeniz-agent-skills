# Logo dosyasını indir

`GET /v1/branding/logo/{id}/content`

- İşlem kimliği: `getBrandingLogoByIdContent`
- Alan: Marka
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branding/logo-content/

Logonun saklanan baytlarını döner.

Kimlik içeriğe bağlıdır (yeni yükleme yeni kimlik alır); yanıt bir yıl önbelleğe alınabilir. `ETag` logonun `sha256` değeridir; `If-None-Match` eşleşirse gövdesiz 304 döner. SVG yanıtı betik ve dış istekleri kapatan bir güvenlik politikasıyla sunulur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Logo kimliği (`GET /v1/branding/logo` yanıtındaki `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |
| `If-None-Match` | header | `string` | hayır | Önceki yanıtın `ETag` değeri; eşleşirse gövdesiz 304 döner. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Logo dosyası. |

## Hatalar

- LOGO_NOT_FOUND (404) — Logo bulunamadı. Ne yapmalı: Güncel logo kimliğini ve düzeyini logo görünümünden okuyup isteği yineleyin. Bu uçta: Bu kimlikte görebildiğiniz bir logo yok (başka firmanın ya da erişilemeyen şubenin logosu dahil).
- LOGO_NO_LONGER_SAFE (409) — Logo bugünkü güvenlik kurallarından geçmiyor. Ne yapmalı: Logoyu kurallara uyan yeni bir dosyayla değiştirin. Bu uçta: Saklanan dosya her sunumda bugünkü kurallarla yeniden taranır; geçmezse sunulmaz.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Kayıt okunamadı, dosyanın depo kaydı yok, dosya okunamadı ya da bütünlük doğrulamasından geçmedi.

Ortak hatalar (10): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branding/logo/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/content" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

Sayfa: https://docs.belgeniz.com/api/branding/logo-content/
