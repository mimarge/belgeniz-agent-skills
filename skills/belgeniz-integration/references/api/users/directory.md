# Kullanıcı dizinini getir

`GET /v1/users/directory`

- İşlem kimliği: `getUsersDirectory`
- Alan: Kullanıcılar ve roller
- Kademe: Gelişmiş
- Gereken izin: `automation:manage`
- Ortam: Test ve canlı
- Sayfa: /api/users/directory/

Firmanın kullanıcılarını yalnız kimlik, ad ve etkinlik bilgisiyle döner; kimlikten ad çözümü için de kullanılır.

Kullanıcı adı, rol ve şube dönmez. `ids` verilirse yalnız o kimlikler çözülür; başka firmanın kimliği sessizce düşer. Liste firma geneldir; şube süzgeci yoktur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `ids` | query | `string` | hayır | Virgülle ayrılmış kullanıcı kimlikleri (en çok 100). Başka parametre kabul edilmez. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kullanıcı dizini. |

## Hatalar

- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: Tanınmayan sorgu parametresi ya da `ids` geçersiz (kimlik değil, boş ya da 100 kimlikten fazla).
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `users` | `object[]` | evet | Önce etkin kullanıcılar, sonra ada göre. |
| `users.id` | `string` | evet | — |
| `users.name` | `string \| null` | evet | — |
| `users.disabled` | `boolean` | evet | Hesap devre dışı mı. |
| `users.self` | `boolean` | evet | İsteği yapan kullanıcının kendisi mi (API anahtarında her zaman false). |
| `truncated` | `boolean` | evet | Liste 1000 kullanıcıda kesildiyse true. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/users/directory" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "users": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "disabled": true,
      "self": true
    }
  ],
  "truncated": true
}
```

Sayfa: https://docs.belgeniz.com/api/users/directory/
