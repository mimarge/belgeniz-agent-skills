# Plaka tanımını güncelle

`PATCH /v1/branch-plates/{id}`

- İşlem kimliği: `patchBranchPlatesById`
- Alan: Şubeler
- Kademe: İleri
- Gereken izin: `despatch_definition:manage`
- Ortam: Test ve canlı
- Sayfa: /api/branches/update-plate/

Plaka tanımının değerini, türünü ya da varsayılan durumunu değiştirir.

Yalnız gönderilen alanlar değişir; plaka ve tür birlikte yeniden denetlenir. Kaydın şubesi kayıttan okunur; anahtar o şubeye erişebilmelidir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | plaka tanımının kimliği (şubenin plaka listesinde `id`). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `value` | `string` | hayır | Plaka; büyük harfe çevrilip boşlukları atılarak saklanır (`34 abc 123` → `34ABC123`). Yurt içi türlerde il kodu (01-81) + harf + rakam; yabancı türlerde büyük harf, rakam, tire, alt çizgi. |
| `scheme` | `string` | hayır | Plaka ve tür birlikte denetlenir; yalnız biri verilirse diğeri kayıttan alınır. Değerler: `PLAKA`, `DORSE`, `DORSEPLAKA`, `YABANCIPLAKA`, `YABANCIDORSE`, `YABANCIDORSEPLAKA` |
| `isDefault` | `boolean` | hayır | true: varsayılan yap (öncekini kaldırır) · false: varsayılanlıktan çıkar · alan yoksa değişmez. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Güncel plaka tanımı. |

## Hatalar

- BAD_REQUEST (400) — İstek parametresi geçersiz. Ne yapmalı: Parametreyi uç belgesindeki izinli değerlerden biriyle verip isteği yineleyin. Bu uçta: Yeni plaka ya da tür birlikte denetlenir; biri uymuyorsa `reason` nedeni yazar.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Bu kimlikte bir plaka tanımı yok, kimlik geçerli değil ya da kayıt anahtarın erişemediği bir şubede.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: İsteğin etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan şubesi) pasif. Hedef şubenin kendisinin pasif olması engel değildir: pasif şubenin tanımları düzenlenebilir.
- PLATE_EXISTS (409) — Bu plaka şubede zaten tanımlı. Ne yapmalı: Şubenin plaka listesindeki mevcut kaydı kullanın ya da farklı bir plaka verin. Bu uçta: Karşılaştırma saklanan biçimle yapılır (büyük harf, boşluksuz); tür farklı olsa da aynı plaka ikinci kez tanımlanamaz.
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
| `id` | `string` | evet | — |
| `value` | `string` | evet | Plaka. |
| `scheme` | `string` | evet | Plakanın irsaliyedeki türü (çekici, dorse, yabancı plaka …). Değerler: `PLAKA`, `DORSE`, `DORSEPLAKA`, `YABANCIPLAKA`, `YABANCIDORSE`, `YABANCIDORSEPLAKA` |
| `isDefault` | `boolean` | evet | Yeni irsaliye formuna ön doldurulan plaka. |

## Örnek istek

```bash
curl -X PATCH "https://api-sandbox.belgeniz.com/v1/branch-plates/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30" \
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
  "value": "örnek",
  "scheme": "PLAKA",
  "isDefault": true
}
```

Sayfa: https://docs.belgeniz.com/api/branches/update-plate/
