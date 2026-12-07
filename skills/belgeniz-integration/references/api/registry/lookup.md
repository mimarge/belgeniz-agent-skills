# Mükellefiyet sorgula

`GET /v1/gib/registry/{identifier}`

- İşlem kimliği: `getGibRegistryByIdentifier`
- Alan: Mükellefiyet
- Kademe: Temel
- Gereken izin: `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft`, `alias:view` ya da `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/registry/lookup/

Bir VKN/TCKN'nin e-Fatura ve e-İrsaliye sicil durumunu, etiketlerini ve önerilen fatura kanalını tek yanıtta döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `identifier` | path | `string` | evet | Sorgulanan VKN (10 hane) ya da TCKN (11 hane). |
| `date` | query | `string` | hayır | YYYY-AA-GG. Verilirse "o tarihte kayıtlı mıydı" sorulur (geri tarihli belge); verilmezse bugünkü durum. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | İki sicilin durumu ve önerilen fatura kanalı. |

## Hatalar

- INVALID_VKN (400) — VKN ya da TCKN geçersiz. Ne yapmalı: Belgedeki taraf kimliklerini denetleyin; veri onarımı için destekle iletişime geçin. Bu uçta: Kimlik 10 (VKN) ya da 11 (TCKN) haneli ve yalnız rakam olmalı; sicil servisine gidilmez.
- SICIL_QUERY_REJECTED (400) — Sicil sorgusu reddedildi. Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: `date` YYYY-AA-GG biçiminde geçerli bir tarih değil.
- GIB_USERLIST_UNAVAILABLE (503) — GİB sicil sorgusu geçici olarak yapılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin. Bu uçta: `Retry-After` 30 saniyedir.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `identifier` | `string` | evet | — |
| `identifierType` | `string` | evet | Değerler: `VKN`, `TCKN` |
| `title` | `string \| null` | evet | Sicildeki unvan; iki sicilde de yoksa null. |
| `syncedAt` | `string \| null` | evet | Sicil aynasının son senkron zamanı (iki sicilin eskisi); bilinmiyorsa null. |
| `einvoice` | `object` | evet | e-Fatura sicili. |
| `einvoice.registered` | `boolean` | evet | Sicilde kayıt var mı (kapanmış kayıt dahil). |
| `einvoice.closed` | `boolean` | evet | Kayıt kapanmış mı. |
| `einvoice.activatedAt` | `string \| null` | evet | Sicildeki ilk kayıt (aktivasyon) zamanı; kayıt yoksa null. |
| `einvoice.closedAt` | `string \| null` | evet | Kapanış zamanı; kapalı değilse null. |
| `einvoice.aliases` | `object[]` | evet | Etiketler: önce PK, sonra GB; tür içinde yeniden eskiye (zamanı bilinmeyen sonda). İlk PK alıcı etiketi olarak seçilecek olandır. |
| `einvoice.aliases.alias` | `string` | evet | Posta kutusu (PK) ya da gönderici birim (GB) etiketi. |
| `einvoice.aliases.type` | `string` | evet | Değerler: `GB`, `PK` |
| `einvoice.aliases.createdAt` | `string \| null` | evet | Etiketin sicildeki kayıt zamanı; bilinmiyorsa null. |
| `edespatch` | `object` | evet | e-İrsaliye sicili. |
| `edespatch.registered` | `boolean` | evet | Sicilde kayıt var mı (kapanmış kayıt dahil). |
| `edespatch.closed` | `boolean` | evet | Kayıt kapanmış mı. |
| `edespatch.activatedAt` | `string \| null` | evet | Sicildeki ilk kayıt (aktivasyon) zamanı; kayıt yoksa null. |
| `edespatch.closedAt` | `string \| null` | evet | Kapanış zamanı; kapalı değilse null. |
| `edespatch.aliases` | `object[]` | evet | Etiketler: önce PK, sonra GB; tür içinde yeniden eskiye (zamanı bilinmeyen sonda). İlk PK alıcı etiketi olarak seçilecek olandır. |
| `edespatch.aliases.alias` | `string` | evet | Posta kutusu (PK) ya da gönderici birim (GB) etiketi. |
| `edespatch.aliases.type` | `string` | evet | Değerler: `GB`, `PK` |
| `edespatch.aliases.createdAt` | `string \| null` | evet | Etiketin sicildeki kayıt zamanı; bilinmiyorsa null. |
| `suggestedInvoiceChannel` | `string` | evet | Fatura kanalı: e-Fatura sicilinde kayıtlı ve açık ise `EFATURA`, aksi halde `EARSIV`. Değerler: `EFATURA`, `EARSIV` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/gib/registry/örnek" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "identifier": "örnek",
  "identifierType": "VKN",
  "title": "örnek",
  "syncedAt": "2026-12-01T09:00:00Z",
  "einvoice": {
    "registered": true,
    "closed": true,
    "activatedAt": "2026-12-01T09:00:00Z",
    "closedAt": "2026-12-01T09:00:00Z",
    "aliases": [
      {
        "alias": "örnek",
        "type": "GB",
        "createdAt": "2026-12-01T09:00:00Z"
      }
    ]
  },
  "edespatch": {
    "registered": true,
    "closed": true,
    "activatedAt": "2026-12-01T09:00:00Z",
    "closedAt": "2026-12-01T09:00:00Z",
    "aliases": [
      {
        "alias": "örnek",
        "type": "GB",
        "createdAt": "2026-12-01T09:00:00Z"
      }
    ]
  },
  "suggestedInvoiceChannel": "EFATURA"
}
```

Sayfa: https://docs.belgeniz.com/api/registry/lookup/
