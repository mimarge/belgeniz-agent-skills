# Şubenin gönderici etiketlerini listele

`GET /v1/branches/{id}/sender-aliases`

- İşlem kimliği: `getBranchesByIdSenderAliases`
- Alan: Şubeler
- Kademe: Gelişmiş
- Gereken izin: `alias:view`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/branches/sender-aliases/

Şubeden seçilen belge ekseninde gönderim yapılabilecek GB etiketlerini, GİB durumlarını ve varsayılan etiketi döner.

Belge gönderiminde (`POST /v1/documents`, /api/documents/send/) etiket üst düzey `senderAlias` alanıyla verilir (JSON gövdede `sender.alias` de geçer; alanlar: /docs/json-documents/). Verilen etiket bu listede değilse gönderim 400 `SENDER_ALIAS_INVALID` döner ve yanıtın `validSenderAliases` alanı şubenin geçerli etiketlerini listeler. Etiket verilmezse şubenin varsayılan etiketi kullanılır. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `docAxis` | query | `string` | evet | Belge ekseni: `EFATURA` ya da `EIRSALIYE`. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Gönderici etiketleri. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `docAxis` sorgu parametresi eksik ya da geçersiz.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `docAxis` | `string` | evet | Değerler: `EFATURA`, `EIRSALIYE` |
| `aliases` | `object[]` | evet | Bu şubeden bu eksende gönderim yapılabilecek etiketler. |
| `aliases.alias` | `string` | evet | Gönderici posta kutusu (GB) etiketi. |
| `aliases.live` | `string` | evet | GİB kullanıcı listesinde etkin (`yes`) ya da liste okunamadı (`unknown`). Değerler: `yes`, `unknown` |
| `closed` | `string[]` | evet | Şubenin tanımlı ama GİB listesinde kapalı görünen etiketleri; bunlarla gönderilemez. |
| `defaultAlias` | `string \| null` | evet | Şubenin bu eksendeki varsayılan etiketi; yoksa null. |
| `defaultState` | `string` | evet | `stale`: varsayılan etiket artık seçilebilir listede değil. Değerler: `none`, `valid`, `stale` |
| `liveness` | `string` | evet | `unavailable`: GİB listesi süre içinde okunamadı; etiketler denetlenmeden listelendi. Değerler: `ok`, `unavailable` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/sender-aliases?docAxis=EFATURA" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "docAxis": "EFATURA",
  "aliases": [
    {
      "alias": "örnek",
      "live": "yes"
    }
  ],
  "closed": [
    "örnek"
  ],
  "defaultAlias": "örnek",
  "defaultState": "none",
  "liveness": "ok"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/sender-aliases/
