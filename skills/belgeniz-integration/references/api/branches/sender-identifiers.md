# Gönderici ek tanımlayıcılarını getir

`GET /v1/branches/{id}/sender-identifiers`

- İşlem kimliği: `getBranchesByIdSenderIdentifiers`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:profile_manage`, `invoice:draft`, `despatch:draft`, `smm:draft` ya da `mm:draft`
- Ortam: Test ve canlı
- Sayfa: /api/branches/sender-identifiers/

Firma geneli ve şubeye özel gönderici ek tanımlayıcılarını (MERSISNO, TICARETSICILNO, …) ve belgeye yazılacak sonucu döner.

Aynı şemada şube kaydı firma kaydını ezer. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Tanımlayıcı görünümü. |

## Hatalar

- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- CONTEXT_UNAVAILABLE (503) — İstek bağlamı geçici olarak okunamadı. Ne yapmalı: Kısa bir süre bekleyip isteği yineleyin; yanıtta `Retry-After` varsa o süreye uyun. Bu uçta: Ucun kendi bağlam okuma hatası; `Retry-After` başlığı taşımaz.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `company` | `object[]` | evet | Firma geneli tanımlayıcılar. |
| `company.id` | `string` | evet | — |
| `company.level` | `string` | evet | Değerler: `branch`, `company` |
| `company.scheme` | `string` | evet | Tanımlayıcı şeması (ör. `MERSISNO`). |
| `company.value` | `string` | evet | — |
| `company.applyToDocuments` | `boolean` | evet | true: belgelere gönderen ek tanımlayıcısı olarak yazılır. |
| `branch` | `object[]` | evet | Bu şubenin tanımlayıcıları. |
| `branch.id` | `string` | evet | — |
| `branch.level` | `string` | evet | Değerler: `branch`, `company` |
| `branch.scheme` | `string` | evet | Tanımlayıcı şeması (ör. `MERSISNO`). |
| `branch.value` | `string` | evet | — |
| `branch.applyToDocuments` | `boolean` | evet | true: belgelere gönderen ek tanımlayıcısı olarak yazılır. |
| `resolved` | `object[]` | evet | Belgeye yazılacak liste (şema sırasıyla): aynı şemada şube kaydı firma kaydını ezer; `applyToDocuments:false` satır yazılmaz. |
| `resolved.scheme` | `string` | evet | — |
| `resolved.value` | `string` | evet | — |
| `resolved.source` | `string` | evet | Değerler: `branch`, `company` |

## Örnek istek

```bash
curl "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/sender-identifiers" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>"
```

## Örnek yanıt

`HTTP 200`

```json
{
  "company": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "level": "branch",
      "scheme": "örnek",
      "value": "örnek",
      "applyToDocuments": true
    }
  ],
  "branch": [
    {
      "id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
      "level": "branch",
      "scheme": "örnek",
      "value": "örnek",
      "applyToDocuments": true
    }
  ],
  "resolved": [
    {
      "scheme": "örnek",
      "value": "örnek",
      "source": "branch"
    }
  ]
}
```

Sayfa: https://docs.belgeniz.com/api/branches/sender-identifiers/
