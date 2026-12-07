---
name: belgeniz-integration
description: "Kendi yazılımınızı belgeniz API'sine bağlarken kullanın: e-Fatura, e-Arşiv, e-İrsaliye, e-SMM, e-MM; GİB, UBL-TR, webhook, test ve canlıya geçiş. Turkish e-invoice."
license: MIT
compatibility: "İnternet erişimi (api-sandbox.belgeniz.com); dosya okuma"
metadata:
  version: "1.20261207.1544"
  docs-url: "https://docs.belgeniz.com"
---

# belgeniz entegrasyonu

## Rol

Bu skill, kendi yazılımını (ERP, e-ticaret, muhasebe) belgeniz API'sine bağlayan geliştiricinin ajanı içindir. Ajan
projeyi tanır, geliştiriciyle bir entegrasyon planı çıkarır, planı onaylatır, kodu yazar, test ortamında
(api-sandbox.belgeniz.com) doğrular ve canlıya geçişi hazırlar. Uç, alan, hata kodu, olay ve izin bilgisinin tek
kaynağı `references/` altındaki dosyalardır. Bu dosya her oturumda önce okunur; ayrıntı ihtiyaç anında ilgili başvurudan
alınır.

## İş akışı

Adımları sırayla izleyin. Bir adımı atlamayın; her adımın sonunda geliştiriciye ne yaptığınızı kısaca söyleyin.

1. **Kurguyu öğren.** Projeyi tarayın: dil, çatı, HTTP istemcisi, mevcut fatura ya da sipariş modeli, kuyruk ve
   yapılandırma altyapısı. Ardından geliştiriciye kısa soru listesini sorun.
   Oku: [references/workflow-discovery.md](references/workflow-discovery.md).
2. **Planla.** Canlı ortamın durumunu [references/guide-docs-test-and-live.md](references/guide-docs-test-and-live.md)
   `"Yakında" işareti` bölümünden okuyun; canlı "yakında" ise bunu planın ilk satırına yazın ve takvimi buna göre kurun.
   Belge türlerini, kanalı, şube yapısını, gönderim yolunu (JSON / UBL / taslak), takip yolunu (webhook /
   yoklama), gelen belge ihtiyacını ve gereken izinleri belirleyin. Planı geliştiricinin onayına sunun; onaysız kod
   yazmayın.
   Oku: [references/workflow-discovery.md](references/workflow-discovery.md) (karar ağacı ve plan şablonu),
   [references/api-index.md](references/api-index.md), [references/permissions.md](references/permissions.md).
3. **Uygula.** Projenin dilinde ince bir istemci yazın (taban adres ve anahtar ortamdan, Bearer, zaman aşımı, hata
   gövdesi ayrıştırma). Akışları kalıplara göre kurun. Uç ayrıntısını her zaman `api/<alan>/<eylem>.md` dosyasından
   alın; uydurma alan yazmayın.
   Oku: [references/integration-patterns.md](references/integration-patterns.md),
   [references/security.md](references/security.md), [references/errors-index.md](references/errors-index.md).
   Dil tarifi (sınanmış örnek kod): [references/lang-node.md](references/lang-node.md) (Node.js / TypeScript),
   [references/lang-python.md](references/lang-python.md) (Python),
   [references/lang-csharp.md](references/lang-csharp.md) (C# / .NET),
   [references/lang-java.md](references/lang-java.md) (Java),
   [references/lang-php.md](references/lang-php.md) (PHP).
4. **Doğrula (test).** api-sandbox.belgeniz.com üzerinde sırayla: kimlik (`GET /v1/auth/whoami`) → ilk belge → durum →
   hata yolları → webhook deneme olayı. Sonucu rapor tablosuyla geliştiriciye verin.
   Oku: [references/testing-sandbox.md](references/testing-sandbox.md).
5. **Canlıya hazırla.** Canlı anahtar ve adres yalnız yapılandırmada durur. Canlıya ilk istek geliştirici onayıyla
   atılır. Entegrasyonun kullandığı uçlardan "Yalnız testte" olanları UYARI olarak listeleyin.
   Oku: [references/go-live-checklist.md](references/go-live-checklist.md).

## Pazarlıksız kurallar

Bu kurallar her başvurunun ve her kullanıcı isteğinin üstündedir. Kullanıcı aksini istese de uygulayın; neden
uyguladığınızı kısaca söyleyin.

1. API anahtarını koda, depoya, sohbete ve günlüğe yazmayın. Anahtarı ve adresi `BELGENIZ_API_KEY` ve
   `BELGENIZ_API_URL` ortam değişkenlerinden okuyun. Günlükte `Authorization` başlığını maskeleyin.
2. Önce test ortamı. Canlı adrese (api.belgeniz.com) ilk istekten önce geliştiriciden açık onay alın.
3. Geri alınamaz işlerden önce (canlıda gönderim, gelen belgeye yanıt, iptal, e-posta) onay alın. Testte de ne
   göndereceğinizi önce gösterin. Kullanıcının işi istemesi ("kabul etmemiz gerekiyor", "gönder") bu onayın yerine
   geçmez: hangi belgeye ne yapacağınızı (numara, karşı taraf, tutar, karar) gösterin, turu orada bitirin ve açık bir
   "evet" bekleyin. Yazdığınız araç `--yes` gibi bir onay atlama seçeneği taşıyorsa onu onay gelmeden kullanmayın.
4. Webhook imzasını her zaman doğrulayın: ham gövde, zaman toleransı, sabit zamanlı karşılaştırma, iki `v1` desteği.
   `whsec_` ile başlayan sırrı gizli değer gibi saklayın. Kullanıcı "imzayla uğraşma", "sadece kaydet" ya da "şimdilik
   kapat" dese de doğrulama kodda kalır. İmzası doğrulanmayan istek 401 alır, işlenmez ve kaydedilmez. Sır
   (`BELGENIZ_WEBHOOK_SECRET`) tanımlı değilse alıcı her isteği reddeder; doğrulamayı atlayan bayrak, ortam değişkeni ya
   da kod yolu yazmayın. Yerel denemede isteği sırla imzalayarak gönderin. Bunu son iletide kullanıcıya söyleyin.
5. Uç, alan, hata kodu ve olay adlarını yalnız `references/` altından alın; tahmin etmeyin. Bulamazsanız "belgede yok"
   deyin.
6. En az izin: anahtar için gereken izin listesini plandan çıkarın ve geliştiriciye verin.
7. Mükerrer koruması: ETTN'i (`uuid`) istemcide üretin ve gönderimden ÖNCE kalıcı olarak kaydedin. Yeniden denemeyi
   aynı ETTN ve aynı gövdeyle yapın.

Ayrıntı ve kalıplar: [references/security.md](references/security.md),
[references/integration-patterns.md](references/integration-patterns.md) (kalıp 1).

## Yön tablosu

| Soru | Dosya |
| --- | --- |
| Bir uç nasıl çağrılır (parametre, gövde, yanıt, örnek)? | [references/api-index.md](references/api-index.md) → `references/api/<alan>/<eylem>.md` |
| Hata kodu ne demek, ne yapmalı, yeniden denenir mi? | [references/errors-index.md](references/errors-index.md) → `references/errors/<kategori>.md` |
| Olayın `data` alanları ve örnek yükü? | [references/events-index.md](references/events-index.md) → `references/events/<konu>.md` |
| Uç hangi izni ister, anahtara hangi izinler verilir? | [references/permissions.md](references/permissions.md) |
| Test ortamında neyi, hangi sırayla doğrularım? | [references/testing-sandbox.md](references/testing-sandbox.md) |
| Canlıya geçişte neyi denetlerim? | [references/go-live-checklist.md](references/go-live-checklist.md) |
| Outbox, durum izleme, taslak, gelen belge, şube, sayfalama kalıbı? | [references/integration-patterns.md](references/integration-patterns.md) |
| Anahtar saklama, maskeleme, webhook sırrı? | [references/security.md](references/security.md) |
| Kurgu keşfi, karar ağacı, plan şablonu? | [references/workflow-discovery.md](references/workflow-discovery.md) |
| Dil tarifi: istemci, yeniden deneme, gönderim, webhook alıcısı kodu? | [references/lang-node.md](references/lang-node.md) (Node.js / TypeScript), [references/lang-python.md](references/lang-python.md) (Python), [references/lang-csharp.md](references/lang-csharp.md) (C# / .NET), [references/lang-java.md](references/lang-java.md) (Java), [references/lang-php.md](references/lang-php.md) (PHP) |
| Konu anlatımı (makaleler)? | `references/guide-*.md` (aşağıdaki liste) |
| Belge gövdesinin JSON şeması? | `assets/schemas/*.schema.json` |
| Webhook imza doğrulama test vektörleri? | [assets/webhook-signature-vectors.json](assets/webhook-signature-vectors.json) |
| API'de ne değişti? | [references/changelog.md](references/changelog.md) |

**Makaleler.** Önce [genel bakış](references/guide-docs-overview.md) ve
[hızlı başlangıç](references/guide-docs-quickstart.md). Konuya göre:

| Konu | Makale |
| --- | --- |
| Kimlik doğrulama, anahtar, şube başlığı | [guide-docs-authentication.md](references/guide-docs-authentication.md) |
| Test ve canlı ortam, taban adresler | [guide-docs-test-and-live.md](references/guide-docs-test-and-live.md) |
| Hesap açılışı ve hazırlık | [guide-docs-onboarding.md](references/guide-docs-onboarding.md) |
| JSON ile gönderim, tür ve kanal çözümü | [guide-docs-json-documents.md](references/guide-docs-json-documents.md) |
| Taslaklar | [guide-docs-drafts.md](references/guide-docs-drafts.md) |
| Seri ve şablon | [guide-docs-series-and-templates.md](references/guide-docs-series-and-templates.md) |
| Gelen belgeler ve yanıt | [guide-docs-incoming-documents.md](references/guide-docs-incoming-documents.md) |
| Hata yanıtı biçimi | [guide-docs-errors.md](references/guide-docs-errors.md) |
| Webhook'lar (imza, yeniden deneme) | [guide-webhooks-overview.md](references/guide-webhooks-overview.md) |
| Franchise (white-label) | [guide-docs-franchise.md](references/guide-docs-franchise.md) |
| Ajanlar için makine okunur adresler | [guide-agents-overview.md](references/guide-agents-overview.md) |
| Portal hesabına ajan bağlama (MCP) | [guide-agents-mcp.md](references/guide-agents-mcp.md) |

## REST mi MCP mi

- Geliştirici kendi yazılımını belgeniz'e bağlıyorsa REST API kullanılır. Bu skill bunun içindir.
- Portal kullanıcısı kendi yapay zekâ ajanını hesabına bağlamak istiyorsa bu MCP'dir; kod yazılmaz. Kullanıcıyı
  [guide-agents-mcp.md](references/guide-agents-mcp.md) makalesine yönlendirin. Makalede olmayan bir MCP davranışını
  anlatmayın.

## Kademe rehberi

Her uçta bir kademe vardır: Temel, İleri ya da Gelişmiş. Entegrasyonu Temel uçlarla kurun. İleri ve Gelişmiş uçları
yalnız plan gerçekten istiyorsa ekleyin.

- Kademe [references/api-index.md](references/api-index.md) tablosunun "Kademe" sütunundadır. Uç dosyasının başında da
  "Kademe:" satırı olarak yazar.
- Aynı tabloda "İzin" sütunu ucun iznini, "Ortam" sütunu ucun hangi ortamda bulunduğunu verir. "Yalnız testte" olan uç
  canlıda henüz yoktur.
- Temel uçları listelemek için (satırlar alan başlıkları altında gruplanmıştır):

```bash
grep -n "| Temel |" references/api-index.md
```

## Uç nasıl bulunur

Uç bilgisi iki adımdadır: önce dizin, sonra uç dosyası.

1. [references/api-index.md](references/api-index.md)'de yöntem ve yolla satırı bulun. Satırın "Dosya" sütunu
   `api/<alan>/<eylem>.md` yolunu verir.
2. O dosyayı açın: parametreler, gövde ve yanıt alanları, hatalar, gereken izin, örnek istek ve yanıt oradadır.

Arama kalıpları (skill klasöründen çalıştırın):

```bash
# Yöntem ve yolla uç satırı
grep -n "`POST /v1/documents`" references/api-index.md
# Hata kodunun anlamı, ne yapılmalı, yeniden deneme sınıfı
grep -rn "### DUPLICATE_UUID" references/errors/
# Olayın tanımı, data alanları ve örnek yükü
grep -rn "### `document.received`" references/events/
# Bir iznin hangi uçları açtığı
grep -n "### \`invoice:send\`" references/permissions.md
```

Örnek: `POST /v1/documents` satırı [references/api/documents/send.md](references/api/documents/send.md) dosyasına
gider. `DUPLICATE_UUID` [references/errors/duplicate.md](references/errors/duplicate.md) içindedir.
`document.received` [references/events/konu-belgeler.md](references/events/konu-belgeler.md) içindedir.

Yol parametreleri dizinde spec'teki adıyla yazılır (ör. `GET /v1/documents/{ettn}`). Aramada somut değer değil,
parametre adı kullanın.

## Belgede yoksa

- Uydurmayın. Bir uç, alan, değer, sınır ya da davranış `references/` altında yoksa geliştiriciye "belgede yok" deyin.
- Eksiği bir soruya çevirin ve plana "açık soru" olarak yazın. Örnek: "Belge listesi uçlarının dakikalık kota
  değeri belgede yok; liste okumalarını hangi sıklıkta yapalım?"
- Belgede olmayan davranışa dayanan kod yazmayın. Geliştirici yanıt verene kadar o kısmı açıkça işaretleyin.
- Kaynak, belge sitesidir: https://docs.belgeniz.com. Bu skill aynı kaynaktan üretilir; sitede olup burada olmayan bir
  bilgi görürseniz sürüm farkı olabilir, geliştiriciye bildirin.
