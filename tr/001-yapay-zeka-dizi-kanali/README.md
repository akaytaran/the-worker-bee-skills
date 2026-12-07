<img src="../../assets/skill-001-ai-drama-channel-cover-tr.png" alt="Skill 001 kapağı: yapay zekâ dizi kanalı" width="150" align="right">

# Skill 001 · yapay-zeka-dizi-kanali

<img src="../../assets/flag-us.png" width="21" height="14" alt="US flag"> [English](../../en/001-ai-drama-channel) · <img src="../../assets/flag-tr.png" width="21" height="14" alt="Türk bayrağı"> **Türkçe** · [Bütün skill'ler](../../README.tr.md)

**Yapay zekâ dizi ya da kısa film kanalını ucuz taraftan kur: önce sıradan kanalların ne kazandığına bak, her şeye karar ver, videoya en son para öde.**

<br clear="right">

<img src="../../assets/skill-001-comic-strip-tr.jpg" alt="Çizgi roman şeridi: Yapay zekâ dizi kanalı açmadan önce... gerçekten değer mi? Önce 134 kanala tek tek baktım, sonra tek kuruş harcamadan planı yazdım." width="100%">

## Sonunda elinde ne olur

Yapay zekâ dizisini hayal etmek ucuz, üretmek pahalıdır. Paranın çoğu iki yerde kaybedilir: rakamlara bakmadan başlamak ve hikâye, oyuncular, çekimler netleşmeden video üretmek. Bu skill ucuz kararları öne, ücretli üretimi sona koyar. Her aşama saklayacağın bir dosya bırakır:

| Dosya | İçinde ne var |
|---|---|
| `verdict.md` | Her biçim için atla, bekle ya da değer; arkasındaki fişle |
| `bible.md` | Tek cümlelik öncül, ses tarifli oyuncular, dünya, hiç değişmeyen gerçekler, çeşitlilik planı |
| `cast.md` + referans görselleri | Her karakter ve mekân için tek sabit görünüm ve kısa bir ad |
| `episode-01.md` | İlk bölümün her çekimi, üretilmeden önce fiyatlanmış |
| `ledger.csv` | Gerçekte ne harcandığı, çekim çekim |
| `publish.md` + kanıt klasörü | Platform kuralları için açıklama, meta bilgiler ve emeğin kanıtı |

**İki kural:** harcamadan önce sor (her parti o gün araçtan fiyatlanır) ve gerçek kimse yok (uydurma oyuncular; var olan karakter, yüz, ses ya da müzik yok).

## Nasıl çalışır

<img src="../../assets/skill-001-six-steps-tr.jpg" alt="Altı çizgi roman paneli: kontrol, dizi kitabı, oyuncular, çekim listesi, çekim, yayın" width="100%">

1. **Kontrol.** Talebi ölç, akım başladıktan sonra açılan kanallardan örnek al, her biçim için kazananları değil **ortanca** tahmini kazancı bul. Her birinin yanına bir üretim fişi koy.
2. **Dizi kitabı.** Sonraki her istemin kurulduğu tek dosya: tek cümlelik öncül, dizinin motoru, sabit görünüm ve sesli oyuncular, mekânlar ve hiç kaymaması gereken gerçekler.
3. **Oyuncular.** Tutarlılık uzun istemden değil referanstan gelir: kişi başına bir karakter sayfası, mekânlar dörtte üç açıdan, her biri için tek sabit ad.
4. **Çekim listesi.** İlk bölüm çekim çekim yazılır; her birinin modeli, süresi ve teklif fiyatı, hiçbir şey üretilmeden.
5. **Çekim.** Ucuz taslak, tek seferde bitir. Ucuz taslaklar çekimi belirler, pahalı üretim bir kez yapılır.
6. **Yayın.** Gerçekçi yapay zekâ sahneleri değiştirilmiş içerik olarak işaretlenir, meta bilgiler dürüst yazılır, dizinin tek bir kişinin emeği olduğunun kanıtı saklanır.

## Başla

1. **Skill'i indir:** [yapay-zeka-dizi-kanali.zip](../../dist/yapay-zeka-dizi-kanali.zip)
2. **Claude'a ekle:**
   - **Claude uygulaması:** Ayarlar → Yetenekler → Skills → zip'i yükle.
   - **Claude Code:** zip'i `~/.claude/skills/` içine aç.
3. **Yeni bir sohbet aç ve fikrini yaz**, örneğin:

   > Bir Ege adasında aile oteli işleten bir ailenin yapay zekâ mini dizisini yapmak istiyorum. Değer mi? Gerçeklik kontrolüyle başla.

Claude [`SKILL.md`](SKILL.md) dosyasını ve [`references/`](references) klasörünü okur, oradan yönlendirir.

## Videodan

<a href="https://youtu.be/E_URs6mV_GM"><img src="../../assets/video-001-cover-tr.jpg" alt="YouTube'da izle: 134 Yapay Zekâ Dizi Kanalı Gerçekte Ne Kazanıyor" width="420" align="left"></a>

▶ **[134 Yapay Zekâ Dizi Kanalı Gerçekte Ne Kazanıyor](https://youtu.be/E_URs6mV_GM)** (Türkçe ses ve altyazı seçilebilir)

Kendi kanalımı açmadan önce yeni açılmış 134 yapay zekâ dizi kanalına baktım ve ne kazandıklarını tahmin ettim. Ortadaki kanal **ayda yaklaşık 78 dolar** çıkıyor: Shorts ağırlıklı kanallarda yaklaşık 41, uzun video kanallarında yaklaşık 230 dolar; üretim maliyeti düşülmeden.

Bunlar herkese açık verilerden yapılmış, videoda tarihli tahminlerdir. Yatırım tavsiyesi değildir.

<br clear="left">

## Bu skill'deki dosyalar

| Dosya | Kullanım |
|---|---|
| [`SKILL.md`](SKILL.md) | Yöntem, aşama aşama |
| [`references/gerceklik-kontrolu.md`](references/gerceklik-kontrolu.md) | Talep ve ortanca kazanç nasıl ölçülür |
| [`references/gerceklik-kontrolu-calisma-sayfasi.md`](references/gerceklik-kontrolu-calisma-sayfasi.md) | Kendi kararın için çalışma sayfası |
| [`references/dizi-kitabi-sablonu.md`](references/dizi-kitabi-sablonu.md) | Dizi kitabı şablonu |
| [`references/referans-seti.md`](references/referans-seti.md) | Karakter sayfaları ve mekân referansları |
| [`references/cekim-listesi-sablonu.md`](references/cekim-listesi-sablonu.md) | Fiyatlı çekim listesi |
| [`references/yayin-ve-politika.md`](references/yayin-ve-politika.md) | Açıklama, para kazanma kuralları, kanıt |

---

Ücretsiz ve açık kaynak. İşine yararsa [depoya](https://github.com/akaytaran/the-worker-bee-skills) bir ⭐ arıyı çalışır tutar. Daha fazlası [The Worker Bee](https://www.youtube.com/@the-workerbee) kanalında.
