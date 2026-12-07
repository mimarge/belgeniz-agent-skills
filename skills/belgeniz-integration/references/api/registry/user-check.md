# Tek sicilde mükellefiyet sorgula

`POST /v1/gib/user-check`

- İşlem kimliği: `postGibUserCheck`
- Alan: Mükellefiyet
- Kademe: İleri
- Gereken izin: `invoice:draft`, `despatch:draft`, `smm:draft`, `mm:draft`, `alias:view` ya da `party:manage`
- Ortam: Test ve canlı
- Sayfa: /api/registry/user-check/

Bir VKN/TCKN'nin e-Fatura ya da e-İrsaliye sicilindeki kaydını, etiketlerini ve kapanış durumunu döner; belge tarihine göre de sorulabilir.

İki sicili birlikte görmek için mükellefiyet sorgusu ucunu kullanın. `issueDate` verilirse kayıt o tarihteki duruma göre değerlendirilir (geri tarihli belge).

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `identifier` | `string` | evet | Sorgulanan VKN (10 hane) ya da TCKN (11 hane). |
| `issueDate` | `string` | hayır | Belge tarihi (YYYY-AA-GG). Verilirse "belge tarihinde kayıtlı mıydı" sorulur; verilmezse bugünkü durum. |
| `docType` | `string` | hayır | Sorulacak sicil: e-Fatura (varsayılan) ya da e-İrsaliye. Değerler: `einvoice`, `edespatch` |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Sicil sonucu. |

## Hatalar

- SICIL_QUERY_REJECTED (400) — Sicil sorgusu reddedildi. Ne yapmalı: Gönderici ve alıcının VKN/TCKN değerlerini denetleyip isteği yineleyin.
- VALIDATION_ERROR (400) — İstek doğrulanamadı. Ne yapmalı: Alanları uç belgesindeki şemaya göre düzeltip isteği yineleyin. Bu uçta: `identifier` 10 ya da 11 haneli değil, `issueDate` ya da `docType` geçersiz ya da bilinmeyen alan gönderildi.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- GIB_USERLIST_UNAVAILABLE (503) — GİB sicil sorgusu geçici olarak yapılamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `identifier` | `string` | evet | — |
| `registry` | `string` | evet | Yanıtı veren sicil (istekteki `docType`; verilmediyse `einvoice`). Değerler: `einvoice`, `edespatch` |
| `registered` | `boolean` | evet | Sicilde kayıt var mı (kapanmış kayıt dahil). |
| `closed` | `boolean` | evet | Kayıt kapanmış mı. |
| `liability` | `string` | evet | Yalnız `registry: einvoice` iken anlamlı: kayıtlı ve açıksa `einvoice`, değilse `earchive`. Belge gönderiminde kanalı sunucu seçer. Değerler: `einvoice`, `earchive` |
| `aliases` | `object[]` | evet | Sicildeki etiketler. |
| `aliases.alias` | `string` | evet | Posta kutusu ya da gönderici birim etiketi. |
| `aliases.type` | `string` | evet | Etiket türü (GB ya da PK). |
| `aliases.creationTime` | `string \| null` | evet | Etiketin sicildeki kayıt zamanı; bilinmiyorsa null. |
| `firstCreationTime` | `string \| null` | evet | Sicildeki ilk kayıt zamanı; kayıt yoksa null. |
| `newIdentifier` | `string \| null` | evet | Kimlik değiştiyse yeni VKN/TCKN; yoksa null. |
| `syncedAt` | `string \| null` | evet | Sicil aynasının son senkron zamanı; bilinmiyorsa null. |
| `title` | `string \| null` | evet | Sicildeki unvan; yoksa null. |
| `accountType` | `string \| null` | evet | Sicildeki hesap türü; bilinmiyorsa null. |
| `type` | `string \| null` | evet | Sicildeki mükellef türü; bilinmiyorsa null. |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/gib/user-check" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "identifier": "örnek",
  "registry": "einvoice",
  "registered": true,
  "closed": true,
  "liability": "einvoice",
  "aliases": [
    {
      "alias": "örnek",
      "type": "örnek",
      "creationTime": "örnek"
    }
  ],
  "firstCreationTime": "örnek",
  "newIdentifier": "örnek",
  "syncedAt": "2026-12-01T09:00:00Z",
  "title": "örnek",
  "accountType": "örnek",
  "type": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/registry/user-check/
