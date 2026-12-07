# Gönderici ek tanımlayıcısını kaydet

`PUT /v1/branches/{id}/sender-identifiers`

- İşlem kimliği: `putBranchesByIdSenderIdentifiers`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:profile_manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/set-sender-identifier/

Şubeye ya da firma geneline bir gönderici ek tanımlayıcısı yazar (aynı şemadaki kaydı günceller).

`level=company` için anahtarda ayrıca `company:manage` izni gerekir. İzin reddi yoldaki şube kimliğinin denetiminden önce gelir. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `level` | `string` | hayır | Verilmezse `branch`. `company`: firma geneli tanımlayıcı (ek izin gerekir). Değerler: `branch`, `company` |
| `scheme` | `string` | evet | Tanımlayıcı şeması; büyük/küçük harf ve Türkçe İ/ı farkı gözetilmez, kanonik biçimde saklanır. Değerler: `ABONENO`, `BAYINO`, `CIFTCINO`, `DISTRIBUTORNO`, `EPDKNO`, `HASTANO`, `HIZMETNO`, `IMALATCINO`, `MERSISNO`, `MUSTERINO`, `SAYACNO`, `SUBENO`, `TAPDKNO`, `TELEFONNO`, `TESISATNO`, `TICARETSICILNO`, `URETICINO` |
| `value` | `string` | evet | Tek satır, en çok 200 karakter. |
| `applyToDocuments` | `boolean` | hayır | Belgelere yazılsın mı; verilmezse true. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel tanımlayıcı görünümü. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `level`, `value` (boş, çok satırlı ya da çok uzun) veya `applyToDocuments` geçersiz; `reason` nedeni yazar.
- SENDER_IDENTIFIER_SCHEME_INVALID (400) — Tanımlayıcı türü geçersiz. Ne yapmalı: Göndericide kalıcı tanımlanabilen türlerden birini (ör. `MERSISNO`, `TICARETSICILNO`) kullanın; belge başına türleri belgede verin. Bu uçta: `scheme` gönderici ek tanımlayıcı şemalarından biri değil.
- FORBIDDEN (403) — Bu işlem için izin yok. Ne yapmalı: Portalda anahtara gerekli izni ya da şubeyi verin veya yetkili olduğu bir kaynakla isteği yineleyin. Bu uçta: `level=company` firma geneli tanımlayıcı yazar; anahtarda ayrıca `company:manage` izni yoksa reddedilir (gövdede `permission`). Bu denetim yoldaki şube kimliğinin denetiminden önce çalışır.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin kimliği düzenlenebilir.
- CONFLICT (409) — Kayıt aynı anda değişti. Ne yapmalı: Kaydın güncel hâlini okuyun ve isteği gerekirse değiştirerek yineleyin. Bu uçta: Aynı şema eşzamanlı olarak yazıldı; istek yeniden denenebilir.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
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
curl -X PUT "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/sender-identifiers" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "scheme": "ABONENO",
    "value": "örnek"
  }'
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

Sayfa: https://docs.belgeniz.com/api/branches/set-sender-identifier/
