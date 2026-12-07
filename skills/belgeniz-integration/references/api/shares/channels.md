# Paylaşım kanallarını listele

`GET /v1/shares/channels`

- İşlem kimliği: `getSharesChannels`
- Alan: Paylaşım
- Kademe: İleri
- Gereken izin: `share:send_email`, `share:send_in_app`, `share:record`, `share:send_link` ya da `share:manage`
- Ortam: Test ve canlı
- Sayfa: /api/shares/channels/

Kullanılabilir paylaşım kanallarını, e-posta bağlantılarını ve bağlantı süre sınırlarını döner.

Kesin karar paylaşım oluşturma ucundadır; bu liste seçenekleri gösterir. API anahtarında uygulama içi alıcı listesi boş döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kanallar ve sınırlar. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; kısa süre sonra yeniden deneyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `channels` | `string[]` | evet | Firmanın ve anahtarın kullanabildiği kanallar. Değerler: `email`, `in_app`, `manual`, `other`, `link` |
| `connections` | `object[]` | evet | E-posta bağlantıları (şimdilik yalnız sistem e-postası). |
| `users` | `object[]` | evet | Uygulama içi alıcı adayları; API anahtarında her zaman boş. |
| `users.id` | `string` | evet | — |
| `users.name` | `string` | evet | — |
| `unavailable` | `string \| null` | evet | Alıcı şifreleme anahtarı yoksa dolu; kanallar boş döner. |
| `linkPolicy` | `object \| null` | evet | Bağlantı kanalı açıksa firmanın bağlantı politikası; değilse null. |
| `linkLimits` | `object \| null` | evet | Firmanın bağlantı süre sınırları; bağlantılı paylaşım yapılandırılmamışsa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/shares/channels" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "channels": [
    "email"
  ],
  "connections": [
    {}
  ],
  "users": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek"
    }
  ],
  "unavailable": "SHARE_KEYS_UNAVAILABLE",
  "linkPolicy": {},
  "linkLimits": {}
}
```

Sayfa: https://docs.belgeniz.com/api/shares/channels/
