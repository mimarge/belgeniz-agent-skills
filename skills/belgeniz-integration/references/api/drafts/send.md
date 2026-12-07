# Taslağı gönder

`POST /v1/edocuments/drafts/{id}/send`

- İşlem kimliği: `postEdocumentsDraftsByIdSend`
- Alan: Taslaklar
- Kademe: Temel
- Gereken izin: `invoice:send`, `despatch:send`, `smm:send` ya da `mm:send`
- Ortam: Test ve canlı
- Sayfa: /api/drafts/send/

Taslağı belge olarak gönderir ve taslağı belgeye bağlar (OPEN → CONVERTED). Seri ve şablon taslaktan gelir; değiştirmek için önce taslağı güncelleyin.

Gönderim, belge gönderim ucunun (`POST /v1/documents`, /api/documents/send/) kurallarıyla aynı kimlik ve izinlerle yapılır; o ucun hata yanıtları bu uçtan durum, gövde ve `Retry-After` başlığıyla aynen döner. Belge alınıp bağlama tamamlanamazsa yanıt 202 ve `converted: false` olur: aynı çağrıyı yinelemek belgeyi yeniden göndermez, bağlamayı tamamlar. Taslak bu çağrıdan önce gönderilmişse 200 ve `alreadySent: true` döner. Şube sırası: sorgudaki `branchId`, `X-Branch` başlığı, anahtarın varsayılan şubesi; hiçbiri yoksa taslağın kendi şubesi kullanılır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Taslağın kimliği (UUID). |
| `branchId` | query | `string` | hayır | Taslağın şubesi; verilmezse etkin şube, o da yoksa taslağın kendi şubesi. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `version` | `integer` | hayır | İyimser kilit: verilirse taslağın güncel sürümü olmalı. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Taslak daha önce gönderilmişti; yeni gönderim yapılmadı. |
| 202 | Belge gönderildi (`converted` taslağın belgeye bağlanıp bağlanmadığını söyler). |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- AGENT_FORBIDDEN (403) — İşlem ajan bağlantısına kapalı. Ne yapmalı: İşlemi portaldan ya da bir API anahtarıyla kendiniz yapın.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarda taslağın belge ailesi için gereken izin yok.
- DRAFT_NOT_FOUND (404) — Taslak bulunamadı. Ne yapmalı: Taslak kimliğini taslak listesinden alın ve doğru şubeyi seçin. Bu uçta: Taslak anahtarın erişebildiği başka bir şubedeyse 409 döner.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Taslak var, ancak anahtarın bu belge türünü görme izni yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin.
- DRAFT_CHANGED (409) — Taslak verilen sürümden sonra değişti. Ne yapmalı: Taslağı yeniden okuyun, içeriği denetleyin ve güncel sürümle gönderin. Bu uçta: Yalnız gövdede `version` verildiğinde denetlenir.
- DRAFT_OTHER_BRANCH (409) — Taslak başka bir şubede. Ne yapmalı: İsteği yanıttaki şube kimliğiyle (`X-Branch` başlığı ya da `branchId`) yineleyin. Bu uçta: Taslağın şubesi yanıt gövdesindeki `branchId` alanında yazar.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- DRAFT_BODY_UNBUILDABLE (422) — Taslaktan belge kurulamadı. Ne yapmalı: Taslağı `issues` dizisindeki alanlara göre güncelleyip gönderimi yineleyin.
- DRAFT_NOT_SENDABLE (422) — Taslak gönderilebilir durumda değil. Ne yapmalı: Taslağı sebebe göre güncelleyip gönderimi yineleyin. Bu uçta: Açık taslakta gövde `issues` dizisini de taşır (kurulum sorunu yoksa boş).
- INTERNAL_ERROR (500) — Beklenmeyen sunucu hatası. Ne yapmalı: Kaynağın durumunu okuyup gerekiyorsa isteği yineleyin; sürerse destekle iletişime geçin.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ettn` | `string` | evet | — |
| `draftId` | `string` | evet | — |
| `converted` | `boolean (true)` | evet | — |
| `alreadySent` | `boolean (true)` | evet | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/edocuments/drafts/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/send" \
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
  "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "draftId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "converted": true,
  "alreadySent": true
}
```

Sayfa: https://docs.belgeniz.com/api/drafts/send/
