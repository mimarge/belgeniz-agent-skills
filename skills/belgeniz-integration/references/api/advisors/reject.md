# Büronun bağlantı talebini reddet

`POST /v1/advisors/{id}/reject`

- İşlem kimliği: `postAdvisorsByIdReject`
- Alan: Müşavirler
- Kademe: Gelişmiş
- Gereken izin: `advisor:manage`
- Ortam: Test ve canlı
- Sayfa: /api/advisors/reject/

Müşavir bürosunun firmaya açtığı bekleyen bağlantı talebini reddeder.

İsteğe bağlı `reason` gerekçe olarak kaydedilir ve büroya bildirilir. Müşavir bağlantıları firma düzeyindedir; şube kapsamı yoktur.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Bağlantının kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reason` | `string` | hayır | — |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Bağlantının güncel hâli. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `reason` en çok 500 karakter olabilir; başka alan kabul edilmez.
- ENGAGEMENT_NOT_FOUND (404) — Müşavir bağlantısı bulunamadı. Ne yapmalı: Bağlantı kimliğini müşavir bağlantıları listesinden alıp isteği yineleyin. Bu uçta: Bu kimlikle firmanın bir bağlantısı yok ya da kimlik bozuk; gövde bu denetimden sonra doğrulanır.
- ENGAGEMENT_STATE_CHANGED (409) — Bağlantının durumu işleme uygun değil. Ne yapmalı: Bağlantının güncel durumunu listeden okuyun ve duruma uygun işlemi seçin. Bu uçta: İşlem yalnız firmanın onayını bekleyen (`pending_client`) bağlantıda yapılabilir; bağlantı başka durumdaysa ya da az önce değiştiyse döner.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `id` | `string` | evet | Bağlantının kimliği. |
| `status` | `string` | evet | `pending_office`: büronun onayını bekler; `pending_client`: firmanın onayını bekler; `active`: etkin. Değerler: `pending_office`, `pending_client`, `active`, `rejected`, `cancelled`, `ended`, `expired` |
| `initiatedBy` | `string` | evet | Talebi açan taraf: firma ya da büro. Değerler: `client`, `office` |
| `office` | `object \| null` | evet | Müşavir bürosu. |
| `office.id` | `string` | hayır | — |
| `office.title` | `string` | hayır | — |
| `office.licenseKind` | `string` | hayır | Büronun ruhsat türü. |
| `client` | `object \| null` | evet | Bağlantının firma tarafı (firma kendisi). |
| `client.tenantId` | `string` | hayır | — |
| `client.title` | `string` | hayır | — |
| `client.vknTckn` | `string` | hayır | — |
| `clientVknTckn` | `string` | evet | Bağlantının kurulduğu firma VKN/TCKN değeri. |
| `roles` | `object[]` | evet | Firmanın müşavire verdiği roller. |
| `roles.roleId` | `string` | evet | — |
| `roles.roleName` | `string` | evet | — |
| `roles.branchId` | `string \| null` | evet | Rolün geçerli olduğu şube; firma geneli atamada null. |
| `roles.branchName` | `string \| null` | evet | — |
| `agentAllowed` | `boolean` | evet | Müşavir, bu firmada yapay zekâ ajanıyla işlem yapabilir mi. |
| `requestedAt` | `string` | evet | Talebin açıldığı zaman (ISO 8601). |
| `decidedAt` | `string \| null` | evet | Talebin onaylandığı ya da reddedildiği zaman; karar yoksa null. |
| `endedAt` | `string \| null` | evet | Bağlantının bittiği zaman; sürüyorsa null. |
| `endedSide` | `string \| null` | evet | Bağlantıyı bitiren taraf (`client` ya da `office`); sürüyorsa null. |
| `endReason` | `string \| null` | evet | Sonlandırma gerekçesi; verilmediyse null. Ret ve geri çekme gerekçesi bu alana yazılmaz, yalnız büroya bildirilir. |
| `expiresAt` | `string \| null` | evet | Bekleyen talebin süre sonu; etkin ya da bitmiş bağlantıda null. |
| `people` | `object[]` | evet | Bu firmaya atanmış büro üyeleri. |
| `people.memberId` | `string` | evet | Büro üyesinin kimliği. |
| `people.seatUserId` | `string \| null` | evet | Üyenin bu firmadaki kullanıcı koltuğu; koltuk açılmadıysa null. |
| `people.name` | `string` | evet | — |
| `people.allPermissions` | `boolean` | evet | Üye bağlantının bütün izinlerini kullanabilir mi. |
| `people.permissionKeys` | `string[]` | evet | Üyeye dağıtılan izin anahtarları (`allPermissions` true ise boş olabilir). |
| `people.allBranches` | `boolean` | evet | Üye bütün şubelere erişebilir mi. |
| `people.branchIds` | `string[]` | evet | Üyenin erişebildiği şubeler (`allBranches` true ise boş olabilir). |
| `people.lastSessionAt` | `string \| null` | evet | Üyenin bu firmadaki son oturumunun zamanı (ISO 8601); hiç oturum yoksa null. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/advisors/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/reject" \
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
    {
      "roleId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "roleName": "örnek",
      "branchId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "branchName": "örnek"
    }
  ],
  "agentAllowed": true,
  "requestedAt": "2026-12-01T09:00:00Z",
  "decidedAt": "2026-12-01T09:00:00Z",
  "endedAt": "2026-12-01T09:00:00Z",
  "endedSide": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/advisors/reject/
