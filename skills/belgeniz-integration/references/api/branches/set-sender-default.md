# Varsayılan gönderici etiketini kaydet

`PUT /v1/branches/{id}/sender-defaults`

- İşlem kimliği: `putBranchesByIdSenderDefaults`
- Alan: Şubeler
- Kademe: Gelişmiş
- Gereken izin: `alias:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/set-sender-default/

Şubenin bir belge eksenindeki varsayılan gönderici (GB) etiketini kaydeder ya da kaldırır.

Etiket şubenin gönderim izni olan GB etiketlerinden biri olmalıdır (`GET /v1/branches/:id/sender-aliases`). İşlem tekrarlanabilir; `alias:null` varsayılanı kaldırır. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `docAxis` | `string` | evet | Belge ekseni; büyük/küçük harf farkı gözetilmez. Değerler: `EFATURA`, `EIRSALIYE` |
| `alias` | `string \| null` | evet | Varsayılan yapılacak GB etiketi; null varsayılanı kaldırır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kaydedilen varsayılan. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `docAxis` `EFATURA` ya da `EIRSALIYE` değil veya `alias` metin ya da null değil.
- SENDER_ALIAS_INVALID (400) — Gönderici etiketi geçersiz. Ne yapmalı: Şubenin geçerli gönderici etiketlerinden birini kullanın. Bu uçta: Bu uçta: etiket şubenin gönderim izni olan GB etiketlerinden biri değil. Gövdenin `validSenderAliases` alanı geçerli etiketleri listeler.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin kimliği düzenlenebilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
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
| `alias` | `string \| null` | evet | Kaydedilen varsayılan etiket; kaldırıldıysa null. |

## Örnek istek

```bash
curl -X PUT "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/sender-defaults" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "docAxis": "EFATURA",
    "alias": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "docAxis": "EFATURA",
  "alias": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/branches/set-sender-default/
