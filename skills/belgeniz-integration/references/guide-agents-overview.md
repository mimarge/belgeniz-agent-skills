# AI Ajanları için dev-docs

> Yapay zekâ ajanlarının bu siteyi okuması için makine okunur adresler ve güvenli kullanım.

Bu sayfa, yapay zekâ ajanlarının ve kod yardımcılarının bu siteyi nasıl okuyacağını anlatır. Ajanınıza aşağıdaki adreslerden birini verin; HTML ayrıştırmasına gerek kalmaz.

## Makine okunur adresler

| Adres | İçerik |
|---|---|
| `/llms.txt` | Sitenin dizini: her makalenin başlığı, özeti ve adresi |
| `/llms-full.txt` | Bütün makaleler ve ajan sayfaları tek düz metin dosyasında |
| `/docs/<slug>.md` | Bir makalenin Markdown kopyası (ör. `/docs/quickstart.md`) |
| `/agents/<slug>.md` | Bir ajan sayfasının Markdown kopyası |
| `/openapi/test.json` | Test ortamının OpenAPI tanımı |
| `/openapi/live.json` | Canlı ortamın OpenAPI tanımı |

Hangisini seçmelisiniz:

- Ajan önce neyin nerede olduğunu bilmeliyse `/llms.txt` verin.
- Bağlam penceresi genişse ve tek seferde her şeyi istiyorsanız `/llms-full.txt` verin.
- Belirli bir konu için ilgili sayfanın `.md` kopyasını verin.
- İstemci kodu ya da uç listesi için OpenAPI dosyasını verin. Geliştirirken test ortamının tanımını kullanın.

## Önerilen talimat

Ajanınıza şuna benzer bir talimat verebilirsiniz:

```text
belgeniz API'siyle çalışıyorsun. Önce https://docs.belgeniz.com/llms.txt dosyasını oku.
Uç, alan ve hata kodlarını yalnız /openapi/test.json dosyasından al; tahmin etme.
Webhook, kimlik doğrulama ve gelen belgeye yanıt için ilgili sayfanın .md kopyasını oku.
Önce test ortamında dene. Anahtarı koda yazma; BELGENIZ_API_KEY ortam değişkeninden oku.
Fatura gönderme, yanıt verme ya da iptal gibi geri alınamaz işlerden önce bana sor.
```

## Güvenlik notları

Ajan, anahtarınızla sizin adınıza iş yapar. Riski küçük tutun:

1. **Ayrı bir anahtar oluşturun.** Ajana kendi anahtarınızı vermeyin. Sorun çıkarsa yalnız o anahtarı iptal edersiniz.
2. **En az izni verin.** Ajan yalnız okuyacaksa yazma izni eklemeyin. Örneğin gelen faturaya yanıt için `invoice:reply`, webhook yönetimi için `webhook:manage` gerekir; ihtiyaç yoksa vermeyin.
3. **Önce test ortamında çalıştırın.** Canlı anahtarı ajan davranışından emin olduktan sonra verin.
4. **Anahtarı ortam değişkeninde tutun.** Talimata, sohbete ya da depoya yazmayın.

## Ajanın yapamadıkları

Webhook abonelikleri (`/v1/webhooks`) bilerek yalnız API anahtarıyla yönetilir; MCP ajanı bunları yönetemez.

Bu sayfa API anahtarıyla çalışan geliştiriciler içindir. Portal kullanıcısı Claude ya da ChatGPT gibi bir ajanı kendi hesabına bağlamak istiyorsa (anahtar gerekmez, gönderimleri kendisi onaylar) [Yapay zekâ ajanınızı hesabınıza bağlayın (MCP)](guide-agents-mcp.md) sayfasına bakın; entegratörler bu sayfayı müşterileriyle paylaşabilir.
