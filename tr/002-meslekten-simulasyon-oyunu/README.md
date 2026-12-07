<img src="../../assets/skill-002-profession-sim-game-cover-tr.png" alt="Skill 002 kapağı: meslek simülasyonu" width="150" align="right">

# Skill 002 · meslekten-simulasyon-oyunu

<img src="../../assets/flag-us.png" width="21" height="14" alt="US flag"> [English](../../en/002-profession-sim-game) · <img src="../../assets/flag-tr.png" width="21" height="14" alt="Türk bayrağı"> **Türkçe** · [Bütün skill'ler](../../README.tr.md)

**İçinden bildiğin bir mesleği elle oynanan bir simülasyon oyununa çevir: kodu Claude yazar, zevk sende kalır.**

<br clear="right">

<img src="../../assets/skill-002-comic-strip-tr.jpg" alt="Çizgi roman şeridi: Yerel bir gazetede beş yıl çalıştım. Ya eski işim bir oyun olsaydı? Claude ile birlikte onu oyuna çevirdik; sonunda insanlar oynamak için sıraya girdi." width="100%">

## Sonunda elinde ne olur

Skill'i kendi mesleğinle çalıştır (dükkân, atölye, gazete, muayenehane, çiftlik, tamirhane…); Claude seni fikirden oynanabilir demoya kadar götürür. Yol boyunca saklayabileceğin gerçek dosyalar bırakır:

| Dosya | İçinde ne var |
|---|---|
| `benchmark.md` | Çıtayı belirleyen kanıtlanmış oyun ve senin işinde olup onda olmayan tek şey |
| `GDD.md` | İşi gerçekte nasıl yaptığına dair söyleşiden kurulan tasarım belgesi |
| `plans/phase-N.md` | Her yapım aşamasının yazılı planı; her biri oynanabilir ve testli biter |
| `licences.md` | Oyundaki her model, ses ve font, lisansıyla |
| `demo.md` + `store/` | İlk saatin ne gösterdiği ve mağaza sayfası kontrol listesi |

**Tek kural:** meslekle ilgili hiçbir şey uydurulmaz. Tasarım belgesinin her satırı nereden geldiğini söyler: senin deneyimin, kaynağı yazılı bir bilgi, bir denge değeri ya da bilerek yapılmış bir oyun soyutlaması.

## Nasıl çalışır

<img src="../../assets/skill-002-six-steps-tr.jpg" alt="Altı çizgi roman paneli: kıyasla, söyleşi, ilkeler, yap, varlıklar, demo" width="100%">

1. **Kıyasla.** Başarılı, elle oynanan bir simülatörü ölçüt seç; onun döngüsünü senin işinin döngüsüyle yan yana yaz. Yalnızca senin işinde olan kancayı bul.
2. **Söyleşi.** Claude sıradan bir günü, parayı, müşterileri, ters gidenleri ve işin nasıl bittiğini sorar. Cevapların, kendi sözlerinle, tasarım belgesine dönüşür.
3. **İlkeler.** Her özelliğin sınandığı beş-sekiz tasarım kuralı: önce elle yap, kısa ve tatmin edici hareketler, kararlar jestle verilir, her gün tek bir yenilik.
4. **Yap.** Unity ve Claude Code. Her aşama için yazılı plan, oyun kuralları için testler, günlerce kendi kendine oynayan otomatik oyuncu ve her aşamanın sonunda oynanabilir bir sürüm.
5. **Varlıklar.** Küçük bir simülatörün çoğunu ücretsiz kütüphaneler karşılar. Hiçbir dosya, lisansı okunup yazılmadan projeye girmez.
6. **Demo.** Oyunun ilk saati, en zayıf bilgisayarında ölçülmüş performans, erkenden açılan mağaza sayfası ve oynarken sessizce izlenen gerçek insanlar.

## Başla

1. **Skill'i indir:** [meslekten-simulasyon-oyunu.zip](../../dist/meslekten-simulasyon-oyunu.zip)
2. **Claude'a ekle:**
   - **Claude uygulaması:** Ayarlar → Yetenekler → Skills → zip'i yükle.
   - **Claude Code:** zip'i `~/.claude/skills/` içine aç.
3. **Yeni bir sohbet aç ve ne iş yaptığını söyle**, örneğin:

   > On iki yıl küçük bir fırın işlettim. Bunu elle oynanan bir simülasyon oyununa çevirmek istiyorum. Ölçüt oyunla başlayalım.

Claude [`SKILL.md`](SKILL.md) dosyasını ve [`references/`](references) klasörünü okur, oradan yönlendirir.

## Videodan

<a href="https://youtu.be/3EH7MvNWYb4"><img src="../../assets/video-002-cover-tr.jpg" alt="YouTube'da izle: Yapay zekâyla bir gazete simülasyonu yaptım" width="420" align="left"></a>

▶ **[Yapay zekâyla bir gazete simülasyonu yaptım](https://youtu.be/3EH7MvNWYb4)** (Türkçe ses ve altyazı seçilebilir)

Bu yöntemi yerel bir gazetede geçirdiğim beş yıla uyguladım, sonra oyunu üç oyun yılı boyunca bir yapay zekâya oynattım. Okurlar bayıldı, güven 100'e çıktı ve gazete yine de battı.

**17 gün · yaklaşık 60.000 satır kod · 400'ü aşkın otomatik test · ilk 10 günü kapsayan, 14 dilli bir demo.**

<br clear="left">

## Bu skill'deki dosyalar

| Dosya | Kullanım |
|---|---|
| [`SKILL.md`](SKILL.md) | Yöntem, aşama aşama |
| [`references/dongu-esleme.md`](references/dongu-esleme.md) | Ölçüt oyunun döngüsü ve senin işinin döngüsü |
| [`references/gdd-sablonu.md`](references/gdd-sablonu.md) | Kaynak işaretli tasarım belgesi şablonu |
| [`references/ilkeler.md`](references/ilkeler.md) | Her tasarım kuralının neden işe yaradığı |
| [`references/yapim-asamalari.md`](references/yapim-asamalari.md) | Aşama planları, testler, otomatik oyuncu |
| [`references/varlik-lisans-tablosu.md`](references/varlik-lisans-tablosu.md) | Lisans tablosu |
| [`references/demo-ve-magaza-kontrol-listesi.md`](references/demo-ve-magaza-kontrol-listesi.md) | Demo ve mağaza sayfası kontrol listesi |

İyi bir süreç satışı garanti etmez. İlk demoyu sonuç değil, ölçümün başlangıcı say.

---

Ücretsiz ve açık kaynak. İşine yararsa [depoya](https://github.com/akaytaran/the-worker-bee-skills) bir ⭐ arıyı çalışır tutar. Daha fazlası [The Worker Bee](https://www.youtube.com/@the-workerbee) kanalında.
