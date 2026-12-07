# Kullanıcıları listele

`GET /v1/users`

- İşlem kimliği: `getUsers`
- Alan: Kullanıcılar ve roller
- Kademe: Gelişmiş
- Gereken izin: `user:manage` ya da `user:manage_branch`
- Ortam: Test ve canlı
- Sayfa: /api/users/list/

Firmanın kullanıcılarını rolleri, şubeleri ve yönetilebilirlik bilgisiyle döner.

`user:manage` izni firma genelinde tüm kullanıcıları döner. Yalnız `user:manage_branch` izni olan anahtar, bu izni taşıdığı şubelerin kullanıcılarını görür; rol ve şube bilgileri o şubelerle sınırlanır. Rol tanımlama, rol düzenleme ve kullanıcıya rol ya da şube atama yalnız portaldan yapılır; bu işlemler API anahtarıyla yapılamaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kullanıcı listesi ve görünüm kapsamı. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `scope` | `object` | evet | `company`: tüm kullanıcılar; `branch`: yalnız yönetilen şubelerin kullanıcıları. |
| `scope.kind` | `string ("branch")` | hayır | — |
| `scope.branchIds` | `string[]` | hayır | — |
| `users` | `object[]` | evet | Yeni oluşturulan önce. |
| `users.id` | `string` | evet | — |
| `users.username` | `string` | evet | — |
| `users.name` | `string \| null` | evet | — |
| `users.isMainRole` | `boolean` | evet | Firmanın ana kullanıcısı mı. |
| `users.createdAt` | `string` | evet | Oluşturulma zamanı (ISO 8601). |
| `users.defaultBranchId` | `string \| null` | evet | Varsayılan şube; şube kapsamlı istekte her zaman null. |
| `users.lockedUntil` | `string \| null` | evet | Hesap kilidinin bitişi; kilitli değilse ya da şube kapsamlı istekte null. |
| `users.roles` | `object[]` | evet | Rol atamaları; şube kapsamlı istekte yalnız yönetilen şubelerdekiler. |
| `users.roles.roleId` | `string` | evet | — |
| `users.roles.name` | `string \| null` | evet | — |
| `users.roles.branchId` | `string \| null` | evet | Rolün geçerli olduğu şube; firma geneli atamada null. |
| `users.branches` | `string[]` | evet | Kullanıcının erişebildiği şube kimlikleri. |
| `users.hasCompanyRoles` | `boolean` | evet | Kullanıcının firma geneli rolü var mı. |
| `users.manageable` | `boolean` | evet | İsteği yapan bu kullanıcıyı düzenleyebilir mi. |
| `users.avatar` | `string \| null` | evet | Profil fotoğrafının özeti; yoksa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/users" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "scope": {
    "kind": "company"
  },
  "users": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "username": "örnek",
      "name": "örnek",
      "isMainRole": true,
      "createdAt": "2026-12-01T09:00:00Z",
      "defaultBranchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "lockedUntil": "örnek",
      "roles": [
        {}
      ],
      "branches": [
        "örnek"
      ],
      "hasCompanyRoles": true,
      "manageable": true,
      "avatar": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/users/list/
