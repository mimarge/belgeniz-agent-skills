# JSON belgeyi dönüştür

`POST /v1/document-tools/json/transform`

- İşlem kimliği: `postDocumentToolsJsonTransform`
- Alan: Belge araçları
- Kademe: Temel
- Gereken izin: `document:tools`
- Ortam: Test ve canlı
- Sayfa: /api/tools/json-transform/

JSON belgeyi imzasız UBL XML'e ya da görünüm şablonuyla HTML'e dönüştürür; belge kaydedilmez, numara alınmaz.

Çıktı JSON içinde döner: `to=xml` için `xml`, `to=html` için `html` alanı. Belge kurulamazsa sorun listesiyle 400 döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `document` | `object` | evet | Belge, basit JSON katmanında (taslak gövdesiyle aynı biçim); `lines` en çok 500 kalem. `uuid` gönderimdeki gibi zorunludur. |
| `documentType` | `string` | hayır | Belge türü: FATURA \| IRSALIYE \| SMM \| MM (isteğe bağlı). Verilmezse `document.profile`dan çözülür (fatura profilleri → FATURA; TEMELIRSALIYE/HKSIRSALIYE/IDISIRSALIYE → IRSALIYE; EARSIVBELGE → gövde anahtarından: `supplier` → SMM, `issuer`/`producer` → MM). Profil de yoksa FATURA. Tür ile profil çelişirse 400 DOCUMENT_TYPE_CONFLICT; tanınmayan değer (eski EFATURA/EARSIV/… adları dahil) de 400 ile reddedilir (kodlar ucun hata listesinde). Değerler: `FATURA`, `IRSALIYE`, `SMM`, `MM` |
| `liability` | `any` | hayır | EMEKLİ — gönderilirse 400 PARAM_REMOVED; kanal alıcının GİB sicilinden çözülür (araçta sicile ulaşılamazsa varsayılır). |
| `seriesPrefix` | `string` | hayır | Seri öneki (1–3 harf/rakam; seri kimliği DEĞİL). Yalnız bilgi amaçlı seri uyumu: numara üretilmez, sonuç `resolved.series`te; biçim dışıysa 400 SERIES_PREFIX_INVALID. |
| `templateId` | `string` | hayır | Görünüm şablonu kimliği (harf, rakam, `_` ve `-`; en çok 100). Verilmezse gönderimdeki varsayılan şablon kullanılır. |
| `payloadBase64` | `any` | hayır | Verilemez: XML belge için XML uçlarını kullanın. |
| `to` | `string` | evet | Çıktı: `xml` (imzasız UBL) ya da `html` (görünüm şablonuyla). Değerler: `xml`, `html` |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Dönüştürülmüş belge. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: İsteğin şubesi belirsiz (şablon ve JSON uçlarında gönderici varsayılanı bu şubeden okunur): anahtarın birden çok şubesi var, varsayılan şubesi yok ve `X-Branch` verilmedi.
- DOCUMENT_INVALID (400) — JSON belge kurulamadı. Ne yapmalı: Listelenen alanları düzeltip isteği yeniden gönderin. Bu uçta: Gövdedeki `issues` dizisi sorunlu alanları yoluyla listeler.
- DOCUMENT_TYPE_CONFLICT (400) — Belge türü profille uyuşmuyor. Ne yapmalı: Belge türünü profile uygun verin ya da `documentType` alanını çıkarıp türü profilden belirletin.
- DOCUMENT_TYPE_INVALID (400) — Belge türü geçersiz. Ne yapmalı: Belge türünü uç belgesindeki değerlerden biriyle gönderin ya da alanı çıkarın. Bu uçta: Belge türü `FATURA`, `IRSALIYE`, `SMM` ya da `MM` olmalı; verilmezse türü profil ve gövde belirler.
- DOCUMENT_TYPE_UNDETERMINED (400) — Belge türü belirlenemedi. Ne yapmalı: Belge türünü `documentType` alanında açıkça verin ya da gövdede türü belirleyen taraf alanlarından yalnız birini doldurun.
- INVALID_DOCUMENT (400) — Belge nesnesi geçersiz. Ne yapmalı: Belgeyi `document` alanında JSON nesnesi olarak gönderin.
- INVALID_TEMPLATE_ID (400) — Şablon kimliği geçersiz. Ne yapmalı: Şablon kimliğini portaldaki şablon listesinden alın. Bu uçta: Şablon kimliği yalnız görünüm şablonu seçmek içindir; verilmezse gönderimde gömülecek varsayılan şablon kullanılır.
- INVOICE_TYPE_NOT_ALLOWED_FOR_EARCHIVE (400) — Fatura tipi e-Arşiv kanalında kullanılamaz. Ne yapmalı: Fatura tipini e-Arşiv'de geçerli bir tiple değiştirin ya da alıcının sicil kaydını denetleyin. Bu uçta: Alıcı e-Fatura sicilinde kayıtlı olmadığı için kanal e-Arşiv çözüldü; belgenin fatura tipi bu kanalda kesilemez.
- PARAM_REMOVED (400) — Alan kaldırıldı. Ne yapmalı: Kaldırılan alanı gövdeden çıkarın. Bu uçta: Emekli `liability` alanı verildi; kanal alıcının GİB sicilinden çözülür.
- PAYLOAD_AMBIGUOUS (400) — Belge biçimi belirsiz ya da uçla uyuşmuyor. Ne yapmalı: Belgeyi tek biçimde gönderin: XML için `payloadBase64`, JSON için `document` alanı; uç tek biçim kabul ediyorsa o biçimi kullanın. Bu uçta: Bu uç JSON belge alır; gövdede `payloadBase64` varsa döner.
- PROFILE_INVALID (400) — Profil tanınmıyor. Ne yapmalı: Profili GİB profil listesindeki değerlerden biriyle yazın ya da alanı çıkarıp profili sistemin çözmesine bırakın. Bu uçta: Gövdedeki `document.profile` tanınan bir GİB profili değil.
- SENDER_INVALID (400) — Gönderici bilgisi geçersiz. Ne yapmalı: Gönderici alanını nesne olarak verin ya da alanı çıkarıp gönderici bilgilerini şubeden doldurtun.
- SENDER_TAX_ID_MISMATCH (400) — Gönderici vergi numarası firmanınkinden farklı. Ne yapmalı: Gönderici vergi numarası alanını boş bırakın ya da firmanın kendi VKN/TCKN değerini yazın. Bu uçta: Gövdedeki gönderici vergi numarası firmanın vergi numarasından farklı; gönderici her zaman firmanın kendisidir.
- SERIES_PREFIX_INVALID (400) — Seri öneği biçimi geçersiz. Ne yapmalı: Serinin öneğini (ör. ABC) verin. Bu uçta: Seri öneki 1–3 karakter büyük harf ya da rakam olmalı; seri kimliği değil önek verilir.
- SICIL_QUERY_REJECTED (400) — Sicil sorgusu reddedildi. Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- TYPE_MISMATCH (400) — Belge türü tutarsız. Ne yapmalı: UBL kökünü, `cbc:ProfileID` ve tip kodunu birbiriyle tutarlı yazın; JSON gövdede `documentType` ve profil alanlarını uyumlu verin. Bu uçta: Belgenin içeriği verilen `documentType` ile uyuşmuyor.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde nesne değilse, `to` değeri geçersizse ya da belge 500 kalemden fazlaysa döner.
- BRANCH_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube seçimini denetleyin ve isteği erişiminiz olan etkin bir şubeyle yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- RENDER_FALLBACK (422) — Belge seçilen şablonla çizilemedi. Ne yapmalı: Şablonun belge türüne uygun olduğunu denetleyin ya da başka bir şablon seçin.
- TEMPLATE_DEFAULT_NOT_SET (422) — Varsayılan görünüm şablonu tanımlı değil. Ne yapmalı: Portalda görünüm şablonları ekranından belge türünün varsayılan şablonunu seçin ya da istekte şablon kimliği verin. Bu uçta: Yalnız `templateId` verilmediğinde döner.
- TEMPLATE_NOT_COMPILABLE (422) — Görünüm şablonu derlenemedi. Ne yapmalı: Şablonun tasarımını düzeltin ya da başka bir şablon seçin.
- TEMPLATE_NOT_FOUND (422) — Şablon bulunamadı. Ne yapmalı: Şablonu portaldaki şablon listesinden yeniden seçin. Bu uçta: `templateId` ne şubenin ne de firmanın etkin şablonları arasında.
- RATE_LIMITED (429) — Hız sınırı aşıldı. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyin ve istek sıklığını azaltın. Bu uçta: Dört araç ucu firma başına dakikada 30 isteklik ortak bir kovayı paylaşır; `Retry-After` 60 saniyedir.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Şablon bağlamı okunamadı; `Retry-After` başlığı taşımaz.
- GIB_USERLIST_UNAVAILABLE (503) — GİB sicil sorgusu geçici olarak yapılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Şablon defteri bu kurulumda tanımlı değil ya da erişilemez; HTML çizilemez.
- RENDER_UNAVAILABLE (503) — Belge görüntüsü geçici olarak üretilemiyor. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (9): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `xml` | `string` | hayır | İmzasız UBL XML. |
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
| `html` | `string` | hayır | Belgenin görünüm şablonuyla çizilmiş HTML'i (JSON içinde döner). |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/document-tools/json/transform" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "document": {},
    "to": "xml"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "xml": "örnek",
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

Sayfa: https://docs.belgeniz.com/api/tools/json-transform/
