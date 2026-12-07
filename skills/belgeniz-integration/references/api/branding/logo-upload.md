# Logo yükle

`PUT /v1/branding/logo`

- İşlem kimliği: `putBrandingLogo`
- Alan: Marka
- Kademe: İleri
- Gereken izin: İzin gerekmez (geçerli anahtar yeter)
- Ortam: Test ve canlı
- Sayfa: /api/branding/logo-upload/

Firma ya da şube logosunu yükler; o düzeyde logo varsa yenisiyle değiştirir.

Gövde JSON'dur, dosya base64 olarak gönderilir (çok parçalı yükleme yoktur). Kabul edilen türler PNG, SVG ve WEBP; tür içerikten belirlenir. Sınırlar: en çok 256 KB; PNG ve WEBP için her kenar 8–4096 piksel; en/boy oranı en çok 20:1. PNG yeniden kodlanarak saklanır, SVG ve WEBP aynen saklanır. Dosya depoya yazılmadan önce taranır; tarama reddinde gövdenin `details.findings[]` alanı bulguları (`code`, `path`, `message`) listeler. Düzey izni: firma logosu için `branding:manage_company`, şube logosu için `branding:manage`. Portal kullanıcılarında şube izni hedef şubede aranır; API anahtarının izinleri bütün şubelerinde aynıdır.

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
| `contentBase64` | `string` | evet | Dosyanın base64 kodlanmış baytları (boşluk yok sayılır). Çözülmüş dosya en çok 256 KB olabilir. |
| `contentType` | `string` | hayır | İsteğe bağlı tür beyanı (`image/png`, `image/svg+xml`, `image/webp`); yalnız içerikle çapraz denetlenir. |
| `placement` | `object` | hayır | Yerleşim; verilmezse yeni logo varsayılan yerleşimle başlar. |
| `placement.scale` | `number \| null` | evet | Ölçek; null varsayılan. |
| `placement.offsetX` | `integer \| null` | evet | Yatay kayma (tam sayı piksel); null varsayılan. |
| `placement.offsetY` | `integer \| null` | evet | Dikey kayma (tam sayı piksel); null varsayılan. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Var olan logo değiştirildi; yeni logo (yeni kimlik). |
| 201 | Bu düzeyin ilk logosu yüklendi. |

## Hatalar

- ASSET_EMPTY (400) — Dosya boş. Ne yapmalı: Dosyanın tamamını base64 olarak gönderip isteği yineleyin. Bu uçta: Çözülen dosya 0 bayt.
- ASSET_ENCODING_INVALID (400) — Dosyanın base64 kodlaması geçersiz. Ne yapmalı: Dosyayı standart base64 alfabesi ve doğru dolguyla yeniden kodlayıp gönderin. Bu uçta: `contentBase64` geçerli, dolgusu doğru bir base64 metni değil.
- ASSET_TOO_LARGE (400) — Dosya boyut sınırını aşıyor. Ne yapmalı: Dosyayı küçültün (kırpın ya da daha düşük çözünürlükle kaydedin) ve yeniden yükleyin. Bu uçta: Dosya 256 KB üst sınırını aşıyor (base64 metni ya da çözülmüş bayt).
- ASSET_TYPE_MISMATCH (400) — Beyan edilen tür dosyanın içeriğiyle uyuşmuyor. Ne yapmalı: Tür beyanını dosyanın gerçek türüne göre düzeltin ya da beyanı göndermeyin. Bu uçta: `contentType` beyanı dosyanın içeriğinden belirlenen türle uyuşmuyor.
- ASSET_TYPE_UNSUPPORTED (400) — Dosya türü desteklenmiyor. Ne yapmalı: Dosyayı desteklenen bir türe (PNG, SVG ya da WEBP) dönüştürüp yeniden yükleyin. Bu uçta: İçerik PNG, SVG ya da WEBP değil; tür dosyanın ilk baytlarından belirlenir.
- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `level` eksik ya da `company`/`branch` değil, `branchId` geçersiz uzunlukta ya da tanınmayan bir sorgu parametresi gönderildi.
- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın. Bu uçta: `level=branch`: hedef şube belirlenemedi (`branchId` ve `X-Branch` yok, anahtarın varsayılan ya da tek şubesi yok).
- LOGO_ANIMATED (400) — Hareketli görsel logo olarak kabul edilmez. Ne yapmalı: Görselin tek kareli (durağan) bir sürümünü yükleyin. Bu uçta: Hareketli PNG ya da WEBP; logo tek kareli olmalıdır.
- LOGO_ASPECT (400) — Logonun en/boy oranı çok yüksek. Ne yapmalı: Logoyu daha dengeli bir oranla kırpıp yeniden yükleyin. Bu uçta: En/boy oranı 20:1'i aşıyor.
- LOGO_DIMENSIONS (400) — Logonun çözünürlüğü sınır dışında. Ne yapmalı: Logoyu sınırlar içindeki bir çözünürlükle kaydedip yeniden yükleyin. Bu uçta: PNG ya da WEBP kenarı 8 pikselden küçük ya da 4096 pikselden büyük; PNG'de ayrıca yeniden kodlama için piksel sayısı çok yüksek.
- PNG_DIMENSIONS (400) — Görselin piksel boyutu çok büyük. Ne yapmalı: Görseli daha düşük bir çözünürlükle kaydedip yeniden yükleyin. Bu uçta: PNG kenarlarından biri 4096 pikseli aşıyor.
- PNG_INVALID (400) — Görsel çözülemedi. Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin. Bu uçta: PNG taramadan geçti ancak yeniden kodlanırken çözülemedi.
- PNG_MALFORMED (400) — Görsel dosyası bozuk. Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin. Bu uçta: PNG başlığı ya da parçaları okunamadı.
- SVG_CSS_IMPORT (400) — Vektör görselin stili dış stil yüklüyor. Ne yapmalı: Stili görselin içine yazın ve içe aktarma satırını kaldırın. Bu uçta: SVG stilinde `@import` var.
- SVG_CSS_SCRIPT (400) — Vektör görselin stilinde yasak ifade var. Ne yapmalı: Stildeki betik ifadelerini ve dış adresleri kaldırıp yeniden yükleyin. Bu uçta: SVG stilinde betik ya da dış adres içeren bir ifade var.
- SVG_DOCTYPE (400) — Vektör görsel belge türü bildirimi içeriyor. Ne yapmalı: Görseli belge türü bildirimi olmadan dışa aktarıp yeniden yükleyin. Bu uçta: SVG bir DOCTYPE ya da varlık bildirimi içeriyor.
- SVG_EVENT_ATTRIBUTE (400) — Vektör görselde olay niteliği var. Ne yapmalı: Olay niteliklerini kaldırıp görseli yeniden yükleyin. Bu uçta: SVG bir `on*` olay niteliği içeriyor.
- SVG_EXTERNAL_REFERENCE (400) — Vektör görsel dış bir kaynağa başvuruyor. Ne yapmalı: Dış kaynakları görselin içine gömün ya da başvuruları kaldırın. Bu uçta: SVG dış bir adrese başvuruyor; yalnız belge içi başvuru ve `data:` görselleri kabul edilir.
- SVG_FORBIDDEN_ELEMENT (400) — Vektör görselde yasak eleman var. Ne yapmalı: Yasak elemanı kaldırıp görseli yeniden yükleyin. Bu uçta: SVG betik, yabancı nesne ya da benzeri yasak bir eleman içeriyor.
- SVG_MALFORMED (400) — Vektör görsel okunamadı. Ne yapmalı: Görseli bir vektör düzenleyicide yeniden dışa aktarıp yükleyin. Bu uçta: SVG iyi biçimli bir XML değil.
- SVG_NO_DIMENSIONS (400) — Vektör görselin boyutu belirlenemedi. Ne yapmalı: Kök elemana piksel cinsinden genişlik ve yükseklik ya da görünüm kutusu ekleyip yeniden yükleyin. Bu uçta: Kök `svg` elemanında piksel cinsinden `width`/`height` ya da `viewBox` yok.
- SVG_ROOT_NOT_SVG (400) — Dosyanın kök elemanı vektör görsel değil. Ne yapmalı: Geçerli bir vektör görsel dosyası yükleyin. Bu uçta: XML kök elemanı `svg` değil.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Gövde şemaya uymuyor: `contentBase64` eksik ya da boş, tanınmayan alan, yerleşim sınır dışı ya da base64 metni üst sınırın çok üstünde. Bu denetim sorgu parametrelerinden önce çalışır.
- WEBP_MALFORMED (400) — WEBP dosyası bozuk. Ne yapmalı: Görseli bir görsel düzenleyicide yeniden kaydedip yükleyin. Bu uçta: WEBP başlığı okunamadı.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Anahtarda düzeyin izni yok: `level=company` için `branding:manage_company`, `level=branch` için `branding:manage`.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: `level=branch`: `branchId` geçerli bir şube kimliği değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: `level=branch`: hedef şube pasif; pasif şubenin logosu değiştirilemez.
- CONFLICT (409) — Kayıt aynı anda değişti. Ne yapmalı: Kaydın güncel hâlini okuyun ve isteği gerekirse değiştirerek yineleyin. Bu uçta: Aynı düzeyin logosu eşzamanlı olarak değiştirildi; logoyu yeniden okuyup isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Dosya depoya ya da logo kaydı kayıt deposuna yazılamadı; yazılan dosya geri alınır.
- LOGO_PROCESSING_BUSY (503) — Logo işleme kapasitesi dolu. Ne yapmalı: Yanıttaki bekleme süresi kadar bekleyip isteği yineleyin. Bu uçta: Yalnız PNG yüklemesinde; `Retry-After` başlığı taşır.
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
curl -X PUT "https://api-sandbox.belgeniz.com/v1/branding/logo?level=company" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "contentBase64": "PD94bWwgdmVyc2lvbj0iMS4wIj8+"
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

Sayfa: https://docs.belgeniz.com/api/branding/logo-upload/
