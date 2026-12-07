# Rolleri listele

`GET /v1/roles`

- İşlem kimliği: `getRoles`
- Alan: Kullanıcılar ve roller
- Kademe: Gelişmiş
- Gereken izin: `user:manage`, `user:manage_branch`, `role:manage` ya da `advisor:manage`
- Ortam: Test ve canlı
- Sayfa: /api/roles/list/

Sistem rollerini ve firmanın kendi rollerini izinleri, atama kapsamı ve atama sayısıyla döner.

Rol tanımlama, rol düzenleme ve kullanıcıya rol ya da şube atama yalnız portaldan yapılır; bu işlemler API anahtarıyla yapılamaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Rol listesi. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `roles` | `object[]` | evet | Önce sistem rolleri, sonra ada göre. |
| `roles.id` | `string` | evet | — |
| `roles.name` | `string` | evet | — |
| `roles.isSystem` | `boolean` | evet | Sistem rolü mü (tüm firmalarda ortak, düzenlenemez). |
| `roles.tenantId` | `string \| null` | evet | Firmaya özel rolde firma kimliği; sistem rolünde null. |
| `roles.kind` | `string` | evet | `automation`: akışa özel robot rolü; kullanıcıya atanamaz. Değerler: `custom`, `system`, `automation` |
| `roles.description` | `string \| null` | evet | — |
| `roles.typicalUser` | `string \| null` | evet | Sistem rolünün tipik kullanıcısı; firma rolünde null. |
| `roles.typicalAssignment` | `string \| null` | evet | Sistem rolünün tipik atama kapsamı; firma rolünde null. |
| `roles.permissionKeys` | `string[]` | evet | Rolün izin anahtarları (alfabetik). |
| `roles.companyOnly` | `string[]` | evet | Rolün yalnız firma geneli geçerli izinleri. |
| `roles.assignable` | `string` | evet | `company`: firma geneli izin içeren rol yalnız firma geneli atanabilir. Değerler: `company`, `any` |
| `roles.assignmentCount` | `integer` | evet | Rolün atandığı kullanıcı-kapsam sayısı. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/roles" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "roles": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "isSystem": true,
      "tenantId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "kind": "custom",
      "description": "örnek",
      "typicalUser": "örnek",
      "typicalAssignment": "company",
      "permissionKeys": [
        "örnek"
      ],
      "companyOnly": [
        "örnek"
      ],
      "assignable": "company",
      "assignmentCount": 1
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/roles/list/
