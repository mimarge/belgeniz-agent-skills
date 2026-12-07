# Hızlı başlangıç

> Test ortamında bir API anahtarı oluşturup ilk faturanızı JSON olarak gönderirsiniz.

Bu sayfada test ortamında bir API anahtarı oluşturur, anahtarı doğrular ve ilk faturanızı JSON olarak gönderirsiniz. Yaklaşık beş dakika sürer.

## 1. Anahtar oluşturun

1. Test ortamının portalına anahtar yönetme yetkisi olan bir kullanıcıyla giriş yapın.
2. Ayarlar > Entegrasyonlar > API anahtarları ekranını açın.
3. Anahtar oluştur düğmesine basın.
4. Bir ad yazın (ör. "ERP entegrasyonu"), en az bir izin ve en az bir şube seçin. Bu örnek için fatura gönderme izni (`invoice:send`) gerekir.
5. Anahtarı oluştur düğmesine basın ve gösterilen değeri hemen kopyalayın.

> [!UYARI]
> Anahtarın tam değeri yalnız bir kez gösterilir. Kaybederseniz yenisini oluşturun.

Anahtarı ve test ortamının taban adresini ortam değişkenlerine koyun (adresler: [Test ve canlı ortam](guide-docs-test-and-live.md)):

```bash
export BELGENIZ_API_KEY="buraya-anahtarınız"
export BELGENIZ_API_URL="https://api-sandbox.belgeniz.com"
```

## 2. Anahtarı doğrulayın

```bash
curl "$BELGENIZ_API_URL/v1/auth/whoami" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY"
```

Yanıt anahtarınızın kimliğini ve yetkilerini gösterir (kısaltılmış):

```json
{
  "isMain": false,
  "allowedBranches": ["7d1c0e52-3f4a-4b8e-9a61-2c5d8e9f0a13"],
  "allBranches": false,
  "defaultBranch": "7d1c0e52-3f4a-4b8e-9a61-2c5d8e9f0a13",
  "permissions": ["invoice:send"],
  "kind": "apikey"
}
```

- `permissions`: Anahtara verdiğiniz izinler.
- `allowedBranches`: Anahtarın çalıştığı şubeler. `allBranches` `true` ise liste boş olsa da bütün şubeler geçerlidir.
- `defaultBranch`: Şube belirtmediğiniz isteklerin gittiği şube.

401 `UNAUTHENTICATED` alırsanız anahtar yanlış kopyalanmış, iptal edilmiş ya da süresi dolmuştur.

## 3. Faturayı JSON olarak gönderin

Belgeyi `POST /v1/documents` ucuna `document` alanında JSON olarak verirsiniz. UBL XML'i sunucu kurar. Her belgenin bir ETTN'i (`uuid`) olmalıdır; onu siz üretirsiniz.

```bash
ETTN=$(uuidgen | tr 'A-Z' 'a-z')

curl -X POST "$BELGENIZ_API_URL/v1/documents" \
  -H "Authorization: Bearer $BELGENIZ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "document": {
      "uuid": "'"$ETTN"'",
      "datetime": "2026-12-03T10:00:00",
      "profile": "TEMELFATURA",
      "type": "SATIS",
      "currencyCode": "TRY",
      "sender": {
        "taxNumber": "1234567890", "name": "Satıcı A.Ş.", "taxOffice": "Kadıköy",
        "address": "Cad. 1", "district": "Kadıköy", "city": "İstanbul"
      },
      "customer": {
        "taxNumber": "9876543210", "name": "Alıcı Ltd.", "taxOffice": "Beşiktaş",
        "address": "Sok. 2", "district": "Beşiktaş", "city": "İstanbul"
      },
      "lines": [
        { "name": "Palet", "quantity": 4, "unitCode": "C62", "price": 150, "kdvPercent": 20 }
      ]
    }
  }'
```

- `sender.taxNumber`: Kendi firmanızın VKN'si. Örnekteki değerleri kendi bilgilerinizle değiştirin.
- `customer`: Alıcı. e-Fatura için alıcının e-Fatura mükellefi olması gerekir.
- `profile`: Senaryo. `TEMELFATURA` bir e-Fatura senaryosudur; belge türü buradan çıkarılır.

Sunucu belgeyi kabul ettiğinde `202` döner:

```json
{ "ettn": "4e2a9c1d-6b7f-4d3e-8a5c-1f0e9d8c7b6a" }
```

`202` belgenin alındığı anlamına gelir; numaralandırma ve GİB'e iletim arka planda sürer. Aynı JSON'u yeniden gönderirseniz ikinci belge oluşmaz, yanıt `"replayed": true` taşır. Bu yüzden ağ hatasında isteği güvenle tekrarlayabilirsiniz.

JSON eksik ya da hatalıysa `400 DOCUMENT_INVALID` alırsınız; `issues[]` listesi düzeltmeniz gereken alanları gösterir. Ayrıntılar [JSON ile belge gönderme](guide-docs-json-documents.md) sayfasında.

## Seri ve şablon

Örnekte `id` (belge numarası) yok: numarayı sunucu verir. Seri belirtmediğiniz için şubenin varsayılan serisi kullanılır, görünüm şablonu da varsayılandan gelir. Başka bir seriden kesmek için gövdeye `"seriesPrefix": "ABC"`, belirli bir şablon için `"templateId"` ekleyin. Kurallar [Seri ve şablon](guide-docs-series-and-templates.md) sayfasında.

## Sonraki adımlar

- İzinleri ve şube kapsamını [Kimlik doğrulama ve anahtarlar](guide-docs-authentication.md) sayfasında okuyun.
- Belgeyi önce taslak olarak hazırlayıp sonra göndermek için [Taslaklarla çalışma](guide-docs-drafts.md) sayfasına bakın.
- Hata yanıtlarını nasıl ele alacağınızı [Hataları ele alma](guide-docs-errors.md) sayfasında öğrenin.
- Uçların tam tanımı için [Belge gönder](api/documents/send.md) başvuru sayfasına geçin.
