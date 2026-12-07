# Belgeyi doğrula ve önizle

`POST /v1/documents/preview`

- İşlem kimliği: `postDocumentsPreview`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/documents/preview/

Gönderilecek UBL'i (base64) kaydetmeden doğrular ve geçerliyse görünüm şablonuyla HTML'e çizer. Geçersiz belge 200 ile `valid=false` ve ihlal listesi döner; geçerli belge `valid=true` ve HTML döner. Şablon verilmezse gönderimde gömülecek varsayılan şablon kullanılır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payloadBase64` | `string` | evet | — |
| `templateId` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Doğrulama sonucu; geçerliyse HTML. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: Anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi; şablon hangi şubeden okunacağını bilemez.
- MALFORMED_PAYLOAD (400) — Gövdedeki base64 çözülemedi. Ne yapmalı: UBL XML'in baytlarını base64 ile kodlayıp gönderin.
- MALFORMED_XML (400) — Belge XML'i bozuk. Ne yapmalı: Belgenin geçerli bir UBL-TR XML olduğunu denetleyip isteği yineleyin. Bu uçta: UBL kökü yoksa, belge ayrıştırılamıyorsa ya da doğrulama servisi isteği reddederse döner.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: `payloadBase64` eksik, boş ya da sınırı aşıyorsa ya da gövdede tanımsız alan varsa döner.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- PREVIEW_UNSUPPORTED_DOCTYPE (422) — Belge türü önizlenemiyor. Ne yapmalı: Senaryo ve tip kodunu gönderilecek belge türüne göre düzeltin.
- RENDER_FALLBACK (422) — Belge seçilen şablonla çizilemedi. Ne yapmalı: Şablonun belge türüne uygun olduğunu denetleyin ya da başka bir şablon seçin.
- TEMPLATE_DEFAULT_NOT_SET (422) — Varsayılan görünüm şablonu tanımlı değil. Ne yapmalı: Portalda görünüm şablonları ekranından belge türünün varsayılan şablonunu seçin ya da istekte şablon kimliği verin. Bu uçta: Yalnız `templateId` verilmediğinde döner.
- TEMPLATE_NOT_COMPILABLE (422) — Görünüm şablonu derlenemedi. Ne yapmalı: Şablonun tasarımını düzeltin ya da başka bir şablon seçin.
- TEMPLATE_NOT_FOUND (422) — Şablon bulunamadı. Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin. Bu uçta: `templateId` ne şubenin ne de firmanın etkin şablonları arasında.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Şablon bağlamı okunamadı; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin.
- RENDER_UNAVAILABLE (503) — Belge görüntüsü geçici olarak üretilemiyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- VALIDATE_UNAVAILABLE (503) — Doğrulama geçici olarak yapılamıyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `data` | `object` | evet | Geçersiz belge hata değil, ucun asıl yanıtıdır: `valid=false` ve ihlaller. |
| `data.valid` | `boolean (false)` | hayır | — |
| `data.htmlContent` | `string` | hayır | Belgenin şablonla çizilmiş HTML'i (betikler ayıklanmış). |
| `data.durationMs` | `integer` | hayır | — |
| `data.outputSize` | `integer` | hayır | HTML'in bayt boyutu. |
| `data.validSchema` | `boolean` | hayır | — |
| `data.validSchematron` | `boolean` | hayır | — |
| `data.schemaErrors` | `string[]` | hayır | XSD ihlalleri. |
| `data.schematronErrors` | `object[]` | hayır | Şematron kural ihlalleri. |
| `data.schematronErrors.ruleId` | `string` | hayır | — |
| `data.schematronErrors.test` | `string` | hayır | — |
| `data.schematronErrors.message` | `string` | hayır | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/preview" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "payloadBase64": "PD94bWwgdmVyc2lvbj0iMS4wIj8+"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "data": {
    "valid": true,
    "htmlContent": "örnek",
    "durationMs": 120,
    "outputSize": 1
  }
}
```

Sayfa: https://docs.belgeniz.com/api/documents/preview/
