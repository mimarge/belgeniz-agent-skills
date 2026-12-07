# Tek belgeyi getir

`GET /v1/documents/{ettn}`

- İşlem kimliği: `getDocumentsByEttn`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:view_out`, `invoice:view_in`, `despatch:view_out`, `despatch:view_in`, `smm:view` ya da `mm:view`
- Ortam: Test ve canlı
- Sayfa: /api/documents/get/

ETTN ile tek belgenin durumunu döner.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `ettn` | path | `string` | evet | Belgenin ETTN değeri (büyük/küçük harf duyarsız). |
| `branchId` | query | `string` | hayır | Belgenin aranacağı TEK şube. Verilmezse `X-Branch` başlığı, sonra anahtarın varsayılan şubesi, sonra tek şubesi; çok şubeli ve varsayılansız anahtarda hiçbiri yoksa 400 döner. |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belge durumu. |

## Hatalar

- BRANCH_REQUIRED (400) — Şube belirtilmedi. Ne yapmalı: Şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla verin veya portalda anahtara varsayılan şube atayın.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: Bu uçta gövdede `permission` yok: sorgudaki `branchId` anahtarın şubesi değil ya da sorgudaki `tenantVkn` anahtarın firmasına ait değil.
- CONTEXT (404) — Şube ya da etiket bulunamadı. Ne yapmalı: Şube kimliğini ya da etiketi portaldaki şube bilgilerinden alıp isteği yineleyin. Bu uçta: Sorgudaki `branchId` firmada yok.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge isteğin çözülen tek şubesinde yok (anahtarın başka şubesindeki belge de bu yanıtı alır) ya da anahtarın bu belge türünü görme izni yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `ettn` | `string` | evet | — |
| `status` | `string` | evet | — |
| `type` | `string` | evet | — |
| `profileFamily` | `string` | evet | Profil ailesi (ör. GTB_YONLENDIRMELI). |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "ettn": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "status": "örnek",
  "type": "örnek",
  "profileFamily": "örnek"
}
```

Sayfa: https://docs.belgeniz.com/api/documents/get/
