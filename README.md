# belgeniz ajan skill paketi

belgeniz API entegrasyonu için ajan skill paketi: e-Fatura, e-Arşiv, e-İrsaliye, e-SMM, e-MM; webhook ve test ortamı.

Paket, kodlama ajanınıza (Claude Code, Codex, Cursor, Copilot, Gemini CLI vb.) belgeniz API'sini doğru kullanmayı
öğretir: kimlik doğrulama, belge gönderimi, durum takibi, gelen belgeye yanıt, webhook imza doğrulaması, test ortamı ve
canlıya geçiş. C#, Java, PHP, Node.js/TypeScript ve Python için çalışan örnekler içerir.

Skill klasörü: `skills/belgeniz-integration/`. Belgeler: https://docs.belgeniz.com

## Kurulum

| Araç | Yol |
|---|---|
| Claude Code (önerilen) | `/plugin marketplace add mimarge/belgeniz-agent-skills`, ardından `/plugin install belgeniz@belgeniz` |
| Claude Code (projeye gömülü) | `skills/belgeniz-integration/` klasörünü projenizin `.claude/skills/` dizinine kopyalayın; ekip için commit'leyin |
| claude.ai / Claude masaüstü | docs.belgeniz.com'daki zip'i indirin; Ayarlar › Skills bölümünden yükleyin |
| Codex | Klasörü `.agents/skills/` altına kopyalayın |
| Cursor | Klasörü `.cursor/skills/` altına kopyalayın |
| GitHub Copilot | Klasörü `.github/skills/` altına kopyalayın |
| Gemini CLI | Klasörü `.gemini/skills/` altına kopyalayın |
| Skill desteklemeyen ajanlar | https://docs.belgeniz.com/llms.txt |

## Güvenlik

- API anahtarını koda, depoya, sohbete ya da günlüğe yazmayın. Anahtarı ve adresi `BELGENIZ_API_KEY` ve
  `BELGENIZ_API_URL` ortam değişkenlerinden okuyun.
- Önce test ortamında (`api-sandbox.belgeniz.com`) çalışın. Canlı ortama ilk istekten önce ajan sizden açık onay ister.
- Geri alınamaz işler (canlıda gönderim, gelen belgeye yanıt, iptal, e-posta) her seferinde onayınızla yapılır.
- Webhook alıcısı imzayı her zaman doğrular.
- Paket yalnız metin ve örnek kod içerir; kurulumda hiçbir şey çalıştırılmaz.

## Sürümleme

Sürüm `1.<YYYYMMDD>.<SSDD>` biçimindedir (tarih ve saat-dakika, UTC; saat-dakika baştaki sıfır olmadan yazılır, ör.
09:30 → `930`). Paketin üretildiği kaynağın zamanından türetilir. Güncellemek için Claude Code'da
`/plugin marketplace update belgeniz` komutunu çalıştırın ya da klasörü yeniden kopyalayın.

## Katkı

Bu depo belge sitesinden üretilir ve her yayında baştan yazılır. Değişiklik önerileri için PR yerine issue açın.

## Lisans

MIT (`LICENSE`).
