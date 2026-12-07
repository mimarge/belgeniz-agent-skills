# Belgeyi iptal et

`POST /v1/documents/{id}/cancel`

- İşlem kimliği: `postDocumentsByIdCancel`
- Alan: e-Belgeler
- Kademe: Temel
- Gereken izin: `invoice:cancel`, `smm:cancel`, `mm:cancel` ya da `despatch:send`
- Ortam: Test ve canlı
- Sayfa: /api/documents/cancel/

Belgeyi iptal eder. Raporlanmış ya da işlemdeki giden e-Arşiv fatura, e-Müstahsil ve e-Serbest meslek makbuzu iptali sonraki raporla GİB'e bildirilir; numara bekleyen giden belge ise türünden bağımsız, raporsuz ve yerel olarak iptal edilir.

## Parametreler

| Ad | Yer | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | evet | Belgenin iç kimliği (UUID). |
| `X-Branch` | header | `string` | hayır | İsteğin etkin şubesi (şube UUID). Değer bozuksa 400, şube anahtarın şubelerinden biri değilse ya da anahtar şubesizse 403 döner. Ucun gövde ya da sorgu `branchId` alanı (belge gönderiminde ayrıca `alias`) bu başlıktan önce gelir; ikisi de yoksa anahtarın varsayılan, sonra tek şubesi kullanılır. |

## İstek gövdesi

İçerik türü: `application/json` (zorunlu)

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `reason` | `string` | evet | İptal gerekçesi. |

## Dönen değer

| HTTP | Açıklama |
| --- | --- |
| 200 | Belge iptal edildi. |

## Hatalar

- INVALID_REASON (400) — Gerekçe geçersiz. Ne yapmalı: `reason` alanını uç belgesindeki kurala uyan bir metin olarak gönderin. Bu uçta: Bu uçta gerekçe zorunludur ve baştaki ve sondaki boşluklar atıldıktan sonra 3–300 karakter olmalıdır.
- PERMISSION_DENIED (403) — Bu belge türünde işlem izni yok. Ne yapmalı: Portalda anahtara gerekli izni verin ve isteği yineleyin. Bu uçta: Anahtarın belgenin şubesinde bu belge türü için bu işlem izni yok; işlem tanımlı olmayan yön ya da türdeki belge de bu yanıtı alır.
- TENANT_GIB_ACCOUNTS_CLOSED (403) — Firmanın GİB hesapları kapalı. Ne yapmalı: Hesap durumunu portaldan denetleyin; gerekirse hesapları GİB'de yeniden açtırın. Bu uçta: Firmanın GİB hesapları kapandıysa firma belge iptal edemez.
- DOCUMENT_NOT_FOUND (404) — Belge bulunamadı. Ne yapmalı: Belge kimliğini belge listesinden alın ve anahtarın belgenin şubesine yetkili olduğunu denetleyin. Bu uçta: Belge yok, kimlik bozuk ya da belge anahtarın şubelerinin dışında.
- NOT_FOUND (404) — Kayıt bulunamadı. Ne yapmalı: Kimliği denetleyin ve anahtarın bu belge türünü görme izni olduğundan emin olun. Bu uçta: Belge var, ancak anahtarın bu belge türünü görme izni yok.
- ALREADY_CANCELLED (409) — Belge zaten iptal edilmiş. Ne yapmalı: Belgenin durumunu belge ayrıntısından denetleyin; ek işlem gerekmez.
- BRANCH_INACTIVE (409) — Şube pasif. Ne yapmalı: Etkin bir şubeyi `X-Branch` başlığıyla ya da ucun şube alanıyla seçin veya şubeyi portalda yeniden etkinleştirin. Bu uçta: Pasif olan, şube yazım kapısının etkin şubesi (`X-Branch`, yoksa anahtarın varsayılan, o da yoksa tek şubesi) ya da belgenin kendi şubesi olabilir.
- LOCKED (409) — Kayıt kilitli. Ne yapmalı: Kilidi portaldan açtırın, ardından isteği yineleyin. Bu uçta: Belge kilitliyken iptal edilemez.
- NOT_CANCELLABLE (409) — Belge bu durumda iptal edilemez. Ne yapmalı: İptali yalnız uç belgesinde sayılan belge türü ve durumlarında kullanın. Bu uçta: İptal edilebilen belgeler: numara bekleyen her giden belge ve raporlanmış ya da işlemdeki giden e-Arşiv fatura, e-Müstahsil makbuzu ve e-Serbest meslek makbuzu.
- FST_ERR_CTP_BODY_TOO_LARGE (413) — İstek gövdesi çok büyük. Ne yapmalı: Gövdeyi küçültün; büyük belgeleri ayrı isteklere bölün.
- CANCEL_AMOUNT_UNRESOLVED (422) — İptal tutarı çözülemedi. Ne yapmalı: Destekle iletişime geçin; belge kaydının onarılması gerekir. Bu uçta: e-Arşiv faturada vergi hariç tutar, makbuzlarda ödenecek tutar okunur.
- SERVICE_BUSY (503) — Hizmet geçici olarak meşgul. Ne yapmalı: Yanıttaki `Retry-After` süresi kadar bekleyip isteği yineleyin.

Ortak hatalar (11): /api/errors/#ortak · /api/errors.md

## Ortam durumu

- Test: var — `https://api-sandbox.belgeniz.com`
- Canlı: var (canlı ortam henüz açık değil) — `https://api.belgeniz.com`

## Yanıt alanları

| Alan | Tür | Zorunlu | Açıklama |
| --- | --- | --- | --- |
| `cancellation_id` | `null` | hayır | Numara bekleyen belge raporsuz iptal edildi; GİB'e bildirim yapılmaz. |
| `cancel_date` | `string` | hayır | İptal günü (İstanbul günü, UTC gece yarısı olarak). |
| `total_amount` | `string` | hayır | Bildirilecek iptal tutarı (iki ondalık). |
| `reported` | `boolean (false)` | hayır | — |
| `status` | `string ("CANCELLED")` | hayır | — |

## Örnek istek

```bash
curl -X POST "https://api-sandbox.belgeniz.com/v1/documents/5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30/cancel" \
  -H "Authorization: Bearer bz_…" \
  -H "X-Branch: <şube-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "reason": "örnek"
  }'
```

## Örnek yanıt

`HTTP 200`

```json
{
  "cancellation_id": "5f0c2b9e-8d1a-4c47-9b3e-2a6f1d7c9e30",
  "cancel_date": "örnek",
  "total_amount": "100.00"
}
```

Sayfa: https://docs.belgeniz.com/api/documents/cancel/
