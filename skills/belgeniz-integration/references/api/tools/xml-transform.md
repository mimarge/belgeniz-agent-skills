# XML belgeyi HTML'e dönüştür

`POST /v1/document-tools/xml/transform`

- İşlem kimliği: `postDocumentToolsXmlTransform`
- Alan: Belge araçları
- Kademe: Temel
- Gereken izin: `document:tools`
- Ortam: Test ve canlı
- Sayfa: /api/tools/xml-transform/

UBL XML'i (base64) görünüm şablonuyla HTML'e çizer; görünüm şablonu gömülü belge kendi görünümüyle çizilir.

HTML JSON içinde `html` alanında döner. Belge doğrulanmaz; doğrulama için XML doğrulama ucunu kullanın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `payloadBase64` | `string` | evet | UBL XML'in base64 kodlaması. |
| `templateId` | `string` | hayır | Görünüm şablonu kimliği; yalnız imzasız ve görünüm şablonu gömülü olmayan belgede verilebilir. |
| `document` | `any` | hayır | Verilemez: JSON belge için JSON uçlarını kullanın. |
| `documentType` | `any` | hayır | Verilemez: XML'de belge türü belgenin kendisinden okunur. |
| `liability` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED; kanal alıcının GİB sicilinden çözülür. |
| `to` | `string ("html")` | evet | Çıktı: `html`. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Çizilmiş HTML. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: İsteğin şubesi belirsiz (şablon ve JSON uçlarında gönderici varsayılanı bu şubeden okunur): anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- EMPTY_PAYLOAD (400) — Belge içeriği boş. Ne yapmalı: Belgenin UBL XML içeriğini Base64 olarak `payloadBase64` alanına ya da belge JSON'unu `document` alanına koyun.
- INVALID_TEMPLATE_ID (400) — Şablon kimliği geçersiz. Ne yapmalı: Şablon kimliğini portaldaki şablon listesinden alın. Bu uçta: Şablon kimliği yalnız görünüm şablonu seçmek içindir; verilmezse gönderimde gömülecek varsayılan şablon kullanılır.
- MALFORMED_XML (400) — Belge XML'i bozuk. Ne yapmalı: Belgenin geçerli bir UBL-TR XML olduğunu denetleyip isteği yineleyin. Bu uçta: UBL kökü yoksa ya da belge okunamıyorsa döner.
- PARAM_NOT_APPLICABLE (400) — Alan bu uçta geçerli değil. Ne yapmalı: Alanı gövdeden çıkarın. Bu uçta: XML uçlarında belge türü belgenin kendisinden okunur; `documentType` verilirse döner.
- PARAM_REMOVED (400) — Alan kaldırıldı. Ne yapmalı: Kaldırılan alanı gövdeden çıkarın. Bu uçta: Emekli `liability` alanı verildi; kanal alıcının GİB sicilinden çözülür.
- PAYLOAD_AMBIGUOUS (400) — Belge biçimi belirsiz ya da uçla uyuşmuyor. Ne yapmalı: Belgeyi tek biçimde gönderin: XML için `payloadBase64`, JSON için `document` alanı; uç tek biçim kabul ediyorsa o biçimi kullanın. Bu uçta: Bu uç XML alır; gövdede `document` varsa döner.
- TEMPLATE_CHOICE_NOT_APPLICABLE (400) — Şablon seçimi bu belgede kullanılamaz. Ne yapmalı: `templateId` alanını kaldırın. Bu uçta: İmzalı ya da görünüm şablonu gömülü belgede `templateId` verilirse döner.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde nesne değilse ya da `to` değeri geçersizse döner.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- PREVIEW_UNSUPPORTED_DOCTYPE (422) — Belge türü önizlenemiyor. Ne yapmalı: Senaryo ve tip kodunu gönderilecek belge türüne göre düzeltin.
- RENDER_FALLBACK (422) — Belge seçilen şablonla çizilemedi. Ne yapmalı: Şablonun belge türüne uygun olduğunu denetleyin ya da başka bir şablon seçin.
- TEMPLATE_DEFAULT_NOT_SET (422) — Varsayılan görünüm şablonu tanımlı değil. Ne yapmalı: Portalda görünüm şablonları ekranından belge türünün varsayılan şablonunu seçin ya da istekte şablon kimliği verin. Bu uçta: Yalnız `templateId` verilmediğinde döner.
- TEMPLATE_NOT_COMPILABLE (422) — Görünüm şablonu derlenemedi. Ne yapmalı: Şablonun tasarımını düzeltin ya da başka bir şablon seçin.
- TEMPLATE_NOT_FOUND (422) — Şablon bulunamadı. Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin. Bu uçta: `templateId` ne şubenin ne de firmanın etkin şablonları arasında.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Dört araç ucu firma başına dakikada 30 isteklik ortak bir kovayı paylaşır; `Retry-After` 60 saniyedir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Şablon bağlamı okunamadı; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Şablon defteri bu kurulumda tanımlı değil ya da erişilemez; HTML çizilemez.
- RENDER_UNAVAILABLE (503) — Belge görüntüsü geçici olarak üretilemiyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (9): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `html` | `string` | evet | Belgenin görünüm şablonuyla çizilmiş HTML'i (JSON içinde döner). |
| `resolved` | `object` | hayır | Gönderimde çözülen bağlam. Kanal alıcının GİB sicilinden çıkar (kayıtlı ve açık → e-Fatura, aksi e-Arşiv ve profil EARSIVFATURA); sicile ulaşılamayan araç çağrısında profil/tercih varsayılır (`channelSource: assumed`). Seri ve şablon kanala bağlıdır; verilen kanala uymuyorsa kanalın varsayılanı seçilir ve `notes` ile bildirilir. |
| `resolved.documentType` | `string` | evet | Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `resolved.profile` | `string` | evet | Çözülen profil (ör. TICARIFATURA, EARSIVFATURA, TEMELIRSALIYE). |
| `resolved.channel` | `string` | evet | Değerler: `EFATURA`, `EARSIV`, `EIRSALIYE`, `ESMM`, `EMM` |
| `resolved.channelSource` | `string` | evet | `registry`: sicil sorgusundan; `assumed`: sicil yok/erişilemez, varsayım. Değerler: `registry`, `assumed` |
| `resolved.notes` | `object[]` | evet | Bilgi notları (ör. profil e-Arşiv'e çevrildi; seri ya da şablon kanalın varsayılanıyla değiştirildi — ör. SERIES_REPLACED_FOR_CHANNEL). |
| `resolved.notes.code` | `string` | evet | — |
| `resolved.notes.message` | `string` | evet | — |
| `resolved.series` | `object` | hayır | Seçilen seri (yalnız numarasız belge). |
| `resolved.series.prefix` | `string` | evet | — |
| `resolved.series.id` | `string \| null` | evet | — |
| `resolved.series.source` | `string` | evet | Değerler: `given`, `channelDefault` |
| `resolved.template` | `object` | hayır | Gömülen görünüm şablonu. |
| `resolved.template.id` | `string` | evet | — |
| `resolved.template.source` | `string` | evet | Değerler: `given`, `channelDefault` |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/document-tools/xml/transform" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "payloadBase64": "PD94bWwgdmVyc2lvbj0iMS4wIj8+",
    "to": "html"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "html": "örnek",
  "resolved": {
    "documentType": "FATURA",
    "profile": "örnek",
    "channel": "EFATURA",
    "channelSource": "registry",
    "notes": [
      {
        "code": "örnek",
        "message": "örnek"
      }
    ],
    "series": {
      "prefix": "örnek",
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "given"
    },
    "template": {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "source": "given"
    }
  }
}
```

Sayfa: https://docs.belgeniz.com/api/tools/xml-transform/
