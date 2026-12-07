# Denetim süzgeç seçeneklerini getir

`GET /v1/audit-events/facets`

- İşlem kimliği: `getAuditEventsFacets`
- Alan: Denetim kayıtları
- Kademe: Gelişmiş
- Gereken izin: `audit:view`
- Ortam: Test ve canlı
- Sayfa: /api/audit/facets/

Firmanın denetim kayıtlarında geçen eylem türlerini, yapanları (kayıt sayısıyla) ve müşavir bürolarını döner.

Liste ucunun `action`, `actor` ve `office` süzgeçlerine değer seçmek içindir. Kayıtlar kişisel veri içerir (yapanın adı, kaynak IP); yalnız gereken süre saklayın ve erişimi sınırlayın.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Süzgeç seçenekleri. |

## Hatalar

- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi kayıt deposu okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `actions` | `object[]` | evet | Eylem türleri (alfabetik). |
| `actions.action` | `string` | evet | — |
| `actions.count` | `integer` | evet | — |
| `actors` | `object[]` | evet | Yapanlar (en çok kaydı olan önce). |
| `actors.id` | `string` | evet | Yapan kimliği: kullanıcı kimliği, `apikey:<kimlik>`, `system` ya da kurum aktörü. |
| `actors.name` | `string \| null` | evet | Görünen ad (ör. "Ayşe Demir"); çözülemezse null. |
| `actors.kind` | `string` | evet | `robot`: otomasyon; `advisor`: müşavir koltuğu; `advisor_office`/`client_tenant`: karşı firmanın kurum aktörü. Değerler: `user`, `apikey`, `robot`, `advisor`, `advisor_office`, `client_tenant`, `system` |
| `actors.avatar` | `string \| null` | evet | Profil fotoğrafının özeti; yoksa null. |
| `actors.systemRobot` | `boolean (true)` | hayır | Firmanın sistem robotuysa true; değilse alan yok. |
| `actors.office` | `object` | hayır | Müşavir koltuğunun bürosu. |
| `actors.office.id` | `string` | evet | — |
| `actors.office.title` | `string` | evet | — |
| `actors.count` | `integer` | evet | — |
| `offices` | `object[]` | evet | Firmanın bağlantı kurduğu müşavir büroları. |
| `offices.id` | `string` | evet | — |
| `offices.title` | `string` | evet | — |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/audit-events/facets" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "actions": [
    {
      "action": "örnek",
      "count": 1
    }
  ],
  "actors": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "name": "örnek",
      "kind": "user",
      "avatar": "örnek",
      "systemRobot": true,
      "office": {
        "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
        "title": "örnek"
      },
      "count": 1
    }
  ],
  "offices": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "title": "örnek"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/audit/facets/
