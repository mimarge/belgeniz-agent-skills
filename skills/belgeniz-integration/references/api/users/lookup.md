# Kullanıcıyı kullanıcı adıyla bul

`GET /v1/users/lookup`

- İşlem kimliği: `getUsersLookup`
- Alan: Kullanıcılar ve roller
- Kademe: Gelişmiş
- Gereken izin: `user:manage` ya da `user:manage_branch`
- Ortam: Test ve canlı
- Sayfa: /api/users/lookup/

Firmadaki bir kullanıcıyı kullanıcı adının tam eşleşmesiyle bulur.

Şube yöneticisinin firma listesini görmeden var olan kullanıcıyı bulması içindir; yalnız kimlik ve korumalı mı bilgisi döner. Başka firmanın kullanıcısı bulunamaz (404).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `username` | query | `string` | evet | Kullanıcı adı (tam eşleşme; baştaki ve sondaki boşluk atılır). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bulunan kullanıcı. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `username` sorgu parametresi eksik ya da boş.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu firmada bu kullanıcı adıyla bir kullanıcı yok.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | — |
| `username` | `string` | evet | — |
| `name` | `string \| null` | evet | — |
| `isMainRole` | `boolean` | evet | — |
| `hasCompanyRoles` | `boolean` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/users/lookup?username=%C3%B6rnek" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "username": "örnek",
  "name": "örnek",
  "isMainRole": true,
  "hasCompanyRoles": true
}
```

Sayfa: https://docs.belgeniz.com/api/users/lookup/
