# Müşavir bağlantılarını listele

`GET /v1/advisors`

- İşlem kimliği: `getAdvisors`
- Alan: Müşavirler
- Kademe: Gelişmiş
- Gereken izin: `advisor:view`
- Ortam: Test ve canlı
- Sayfa: /api/advisors/list/

Firmanın müşavir bürolarıyla bağlantılarını durum, roller ve atanmış büro üyeleriyle döner.

Bekleyen, etkin ve bitmiş bağlantılar birlikte döner. Liste talep zamanına göre en yeni 200 bağlantıyla sınırlıdır; sayfalama yoktur. Müşavir bağlantıları firma düzeyindedir; şube kapsamı yoktur. Bağlantı talebi açma, büronun talebini onaylama, müşavirin rollerini değiştirme ve müşavirin ajan iznini açıp kapatma yalnız portaldan yapılır; bu işlemler API anahtarıyla yapılamaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlantı listesi. |

## Hatalar

- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | Talep zamanına göre en yeni önce; en çok 200 bağlantı. |
| `items.id` | `string` | evet | Bağlantının kimliği. |
| `items.status` | `string` | evet | `pending_office`: büronun onayını bekler; `pending_client`: firmanın onayını bekler; `active`: etkin. Değerler: `pending_office`, `pending_client`, `active`, `rejected`, `cancelled`, `ended`, `expired` |
| `items.initiatedBy` | `string` | evet | Talebi açan taraf: firma ya da büro. Değerler: `client`, `office` |
| `items.office` | `object \| null` | evet | Müşavir bürosu. |
| `items.office.id` | `string` | hayır | — |
| `items.office.title` | `string` | hayır | — |
| `items.office.licenseKind` | `string` | hayır | Büronun ruhsat türü. |
| `items.client` | `object \| null` | evet | Bağlantının firma tarafı (firma kendisi). |
| `items.client.tenantId` | `string` | hayır | — |
| `items.client.title` | `string` | hayır | — |
| `items.client.vknTckn` | `string` | hayır | — |
| `items.clientVknTckn` | `string` | evet | Bağlantının kurulduğu firma VKN/TCKN değeri. |
| `items.roles` | `object[]` | evet | Firmanın müşavire verdiği roller. |
| `items.roles.roleId` | `string` | evet | — |
| `items.roles.roleName` | `string` | evet | — |
| `items.roles.branchId` | `string \| null` | evet | Rolün geçerli olduğu şube; firma geneli atamada null. |
| `items.roles.branchName` | `string \| null` | evet | — |
| `items.agentAllowed` | `boolean` | evet | Müşavir, bu firmada yapay zekâ ajanıyla işlem yapabilir mi. |
| `items.requestedAt` | `string` | evet | Talebin açıldığı zaman (ISO 8601). |
| `items.decidedAt` | `string \| null` | evet | Talebin onaylandığı ya da reddedildiği zaman; karar yoksa null. |
| `items.endedAt` | `string \| null` | evet | Bağlantının bittiği zaman; sürüyorsa null. |
| `items.endedSide` | `string \| null` | evet | Bağlantıyı bitiren taraf (`client` ya da `office`); sürüyorsa null. |
| `items.endReason` | `string \| null` | evet | Sonlandırma gerekçesi; verilmediyse null. Ret ve geri çekme gerekçesi bu alana yazılmaz, yalnız büroya bildirilir. |
| `items.expiresAt` | `string \| null` | evet | Bekleyen talebin süre sonu; etkin ya da bitmiş bağlantıda null. |
| `items.people` | `object[]` | evet | Bu firmaya atanmış büro üyeleri. |
| `items.people.memberId` | `string` | evet | Büro üyesinin kimliği. |
| `items.people.seatUserId` | `string \| null` | evet | Üyenin bu firmadaki kullanıcı koltuğu; koltuk açılmadıysa null. |
| `items.people.name` | `string` | evet | — |
| `items.people.allPermissions` | `boolean` | evet | Üye bağlantının bütün izinlerini kullanabilir mi. |
| `items.people.permissionKeys` | `string[]` | evet | Üyeye dağıtılan izin anahtarları (`allPermissions` true ise boş olabilir). |
| `items.people.allBranches` | `boolean` | evet | Üye bütün şubelere erişebilir mi. |
| `items.people.branchIds` | `string[]` | evet | Üyenin erişebildiği şubeler (`allBranches` true ise boş olabilir). |
| `items.people.lastSessionAt` | `string \| null` | evet | Üyenin bu firmadaki son oturumunun zamanı (ISO 8601); hiç oturum yoksa null. |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/advisors" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "items": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "status": "pending_office",
      "initiatedBy": "client",
      "office": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "title": "örnek",
        "licenseKind": "örnek"
      },
      "client": {
        "tenantId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "title": "örnek",
        "vknTckn": "örnek"
      },
      "clientVknTckn": "örnek",
      "roles": [
        {}
      ],
      "agentAllowed": true,
      "requestedAt": "2026-12-01T09:00:00Z",
      "decidedAt": "2026-12-01T09:00:00Z",
      "endedAt": "2026-12-01T09:00:00Z",
      "endedSide": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/advisors/list/
