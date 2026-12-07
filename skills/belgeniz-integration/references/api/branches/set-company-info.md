# Şube firma bilgisini kaydet

`PUT /v1/branches/{id}/company-info`

- İşlem kimliği: `putBranchesByIdCompanyInfo`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `branch:profile_manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/set-company-info/

Şubenin vergi dairesi, iletişim bilgileri ve ünvan ekini kaydeder.

Tam yerine koyma: gövdede olmayan telefon, e-posta ve web sitesi boşaltılır; ünvan eki verilmezse korunur. VKN/TCKN bu uçta değişmez. Sınırlar: vergi dairesi 120, telefon 40, e-posta 254, web sitesi 255, ünvan eki 120 karakter. Yoldaki şube anahtarın erişebildiği şubelerden biri olmalıdır; `X-Branch` başlığı bu uçta yol parametresini geçersiz kılmaz.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Şube kimliği (şube listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `taxOffice` | `string` | evet | Vergi dairesi (zorunlu); biçim ya da liste denetimi yapılmaz. |
| `phone` | `string \| null` | hayır | Verilmezse kayıtta boşaltılır (null). |
| `email` | `string \| null` | hayır | Verilmezse kayıtta boşaltılır (null); biçim denetimi yapılmaz. |
| `website` | `string \| null` | hayır | Verilmezse kayıtta boşaltılır (null). |
| `titleSuffix` | `string \| null` | hayır | Şube ünvan eki (tek satır). Verilmezse korunur; null ya da boş dizgi kaldırır. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Kaydedilen firma bilgisi. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: `taxOffice` eksik ya da boş, bir alan sınırını aşıyor ya da `titleSuffix` tek satır değil; `reason` nedeni yazar.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Yoldaki şube kimliği geçerli bir kimlik değil ya da bu firmada böyle bir şube yok.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin kimliği düzenlenebilir.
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
| `companyInfo` | `object \| null` | evet | Şubenin firma bilgisi; henüz girilmediyse null. |
| `companyInfo.taxOffice` | `string` | hayır | Vergi dairesi. |
| `companyInfo.phone` | `string \| null` | hayır | — |
| `companyInfo.email` | `string \| null` | hayır | — |
| `companyInfo.website` | `string \| null` | hayır | — |
| `companyInfo.titleSuffix` | `string \| null` | hayır | Şube ünvan eki; yoksa null. |

## Örnek istek

```bash
curl -X PUT "https://api-sandbox.belgeniz.com/v1/branches/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/company-info" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "taxOffice": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "companyInfo": {
    "taxOffice": "örnek",
    "phone": "örnek",
    "email": "örnek",
    "website": "örnek",
    "titleSuffix": "örnek"
  }
}
```

Sayfa: https://docs.belgeniz.com/api/branches/set-company-info/
