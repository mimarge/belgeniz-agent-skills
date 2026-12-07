# Serileri listele

`GET /v1/series`

- İşlem kimliği: `getSeries`
- Alan: Seriler ve şablonlar
- Kademe: Temel
- Gereken izin: `series:view`, `series:manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/series/list/

Etkin şubenin belge numarası serilerini listeler (belge türü ve etkinlik süzgeçli).

Gönderimde numarasız belgeye numara verilecek seri `seriesPrefix` ile seçilir; seçilmezse şubenin varsayılan serisi (`isDefault: true`) kullanılır. Numara defteri isteği reddederse yanıt onun kodunu taşır.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `docType` | query | `string` | hayır | — |
| `active` | query | `string` | hayır | — |
| `branchId` | query | `string` | hayır | — |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Seriler ve listelenen şube. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: sorgudaki `branchId` anahtarın şubesi değil.
- CONTEXT_NOT_FOUND (404) — Şube bulunamadı. Ne yapmalı: Şube kimliğini portaldaki şube bilgilerinden alın ya da alanı kaldırıp varsayılan şubeyi kullanın. Bu uçta: Sorgudaki `branchId` firmada yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- MIMKIT_UNAVAILABLE (503) — Numara ya da şablon defteri erişilemez. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; sorun sürerse destekle iletişime geçin. Bu uçta: Bağlam denetiminden önce de dönebilir (servis bu kurulumda tanımlı değilse).

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `items` | `object[]` | evet | — |
| `items.id` | `string` | evet | — |
| `items.prefix` | `string` | evet | Seri öneki (belge numarasının ilk 3 karakteri); gönderimde `seriesPrefix` olarak verilir. |
| `items.prefixLength` | `integer` | evet | — |
| `items.docType` | `string` | evet | EFATURA \| EARSIV \| EIRSALIYE \| ESMM \| EMM |
| `items.name` | `string` | evet | — |
| `items.scopeId` | `string \| null` | evet | Serinin kapsamı (şube); firma geneli seride null. |
| `items.isDefault` | `boolean` | evet | Bu şube için varsayılan seri mi (önek verilmeyen gönderim bu seriyi kullanır). |
| `items.active` | `boolean` | evet | — |
| `items.chains` | `object` | evet | Yıllık numara zincirlerinin doluluğu. |
| `items.chains.used` | `integer` | evet | — |
| `items.chains.capacity` | `integer` | evet | — |
| `branch_id` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/series" \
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
      "prefix": "örnek",
      "prefixLength": 1,
      "docType": "örnek",
      "name": "örnek",
      "scopeId": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "isDefault": true,
      "active": true,
      "chains": {
        "used": 1,
        "capacity": 1
      }
    }
  ],
  "branch_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30"
}
```

Sayfa: https://docs.belgeniz.com/api/series/list/
