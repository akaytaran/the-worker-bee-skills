---
name: meslekten-simulasyon-oyunu
description: İçinden bildiğin bir mesleği, Claude ve Unity ile Steam için birinci şahıs, elle oynanan bir simülasyon oyununa çevir; ilk tasarım belgesinden oynanabilir demoya kadar. Biri kendi mesleği ya da zanaatı (dükkân, atölye, gazete, muayenehane, çiftlik, tamirhane…) hakkında bir "simulator" oyunu yapmak istediğinde, Supermarket Simulator gibi oyunların nasıl tasarlandığını sorduğunda, oyun tasarım belgesi, Claude Code ve Unity için yapım planı, varlık lisans tablosu ya da demo ve mağaza sayfası kontrol listesi istediğinde kullan. İşi planlar ve denetler; belli bir stüdyo büyüklüğü ya da bütçe varsaymaz.
---

# Mesleğin bir simülasyon oyunu olsun

Elle oynanan iş simülasyonları işe yarar, çünkü gerçek bir işin zaten bir döngüsü vardır: bir şey gelir, onu elinle işlersin, biri parasını öder, yer büyür. O işi yapmış kişi, hiçbir tasarımcının uyduramayacağı ayrıntıları bilir. Bu skill o bilgiyi altı aşamada oyuna çevirir ve pahalı kısmı (yapımı), ucuz kısım (karar vermek) bitene kadar bekletir.

| Aşama | Ne kararlaştırılır | Geride kalan dosya |
|---|---|---|
| 1. Ölçüt | Çıtayı hangi başarılı oyun koyuyor, seninki nerede ayrılıyor | `olcut.md` |
| 2. Söyleşi ve tasarım belgesi | İş, kişinin gerçekten yaptığı gibi | `GDD.md` |
| 3. İlkeler ve döngü | Her özelliğin sınandığı kurallar | `GDD.md` başı |
| 4. Aşama aşama yapım | Testleriyle oynanabilir dilimler | `plans/asama-N.md` + kod |
| 5. Varlıklar ve lisanslar | Her model, ses, yazı tipi ve lisansı | `lisanslar.md` |
| 6. Demo ve mağaza sayfası | İlk saat neyi gösterir, Steam ne ister | `demo.md` + `magaza/` |

## Temel kurallar

- **Mesleğe dair hiçbir şey uydurulmaz.** Her mesleki ayrıntı ya kişinin tecrübesinden ya da yazılı bir kaynaktan gelir. Tasarım belgesindeki her satırın nereden geldiğini işaretle: **(T)** kişinin tecrübesi, **(K)** gösterilen kaynak, **(D)** oyun için seçilmiş denge değeri, **(O)** gerçeklik iddiası taşımayan oyun soyutlaması. Hiçbiri yoksa yazma, kişiye sor.
- **Kurgusal dünya.** Uydurma ülke, kasaba, kişi, şirket ve marka kullan. Gerçek adlar hukuki dert açar ve oyunu eskitir.
- **Para harcamadan önce sor.** Ücretli araç, varlık, ücret ve üretimlerin fiyatı o gün kaynağından okunur ve satın almadan önce gösterilir.
- **Tahmin etme, ölç.** Başka oyunların satış rakamları, geliştirici söylemediyse tahmindir; hangisi olduğunu tarihiyle yaz.
- **Her adımda oynanabilir.** Başlatılıp oynanacak bir şey çıkmadan hiçbir aşama bitmez.

## Aşama 1: ölçüt

Ölçü olarak başarılı tek bir elle oynanan simülasyon seç (bu türde genellikle bir dükkân simülasyonu: mal gelir, rafa dizersin, müşteri alır, parayı alırsın). `references/dongu-esleme.md` dosyasını doldur:

1. Ölçüt oyunun döngüsünü dört-altı fiille yaz.
2. Kendi işinin döngüsünü aynı sayıda fiille yanına yaz.
3. Senin işinde olup ölçüt oyunda olmayan tek şeyi yaz. Kanca bu olur. (Gazete için: her manşetin bir bedeli var.)
4. Mağazada aynı işi anlatan oyunları ara. Elle mi (birinci şahıs, işi sen yaparsın) yoksa masa başı yönetim mi (işleri ekranlardan yürütürsün) not et. Hepsi bir türdense, öbür tür senin boşluğundur. Arama kanıt değildir; "<tarih> itibarıyla bulunamadı" diye yaz.
5. Ölçüt oyunun geliştiricisinin röportajlarda süreci hakkında anlattıklarını oku: ne kadar sürdü, mağaza sayfasını nasıl açtı, oyuncular nerede zorlandı. Yalnız söylediğini, kaynağıyla yaz.

## Aşama 2: söyleşi ve tasarım belgesi

Claude kişiyle işi konu konu konuşur: açılıştan kapanışa sıradan bir gün, para nereden gelir, müşteriler ve dert açanlar kimdir, neler ters gider, yıllar içinde ne değişti, iş nasıl bitti ya da büyüdü. Her cevap **(T)** işaretiyle, mümkünse kişinin kendi sözleriyle `GDD.md`'ye girer. `references/gdd-sablonu.md` dosyasını kullan.

Sonra Claude her parçanın nasıl oyuna dönüşeceğini önerir ve o satırları **(D)** ya da **(O)** diye işaretler. Kişi onaylar ya da düzeltir. Tasarım belgesi tek doğru kaynaktır: bir yazılımcı, sanatçı ya da yapay zekâ ona sormadan buradan yapabilmelidir.

Oyuncuların hatırladığı anları doğurduğu için sorulmaya değer sorular:
- "Her gün ellerinle ne yapardın?" (eylemler buradan çıkar)
- "Hangi karar seni uykusuz bıraktı?" (ikilemler)
- "Kim sana kızdı, neden?" (sonuçlar)
- "Nasıl bitti?" (sonlardan biri olabilir)

## Aşama 3: ilkeler ve döngü

Tasarım belgesinin başına beş-sekiz kural yaz ve her özelliği onlarla sına. Bu türde işe yarayan kurallar (gerekçeleri `references/ilkeler.md` içinde):

1. **Elinle yap, sonra devret.** Her iş önce kısa bir el hareketidir; sonra işe alınan biri devralır.
2. **Kısa, lezzetli işler.** Her eylem birkaç saniye sürer, sesle ve hareketle anında karşılık verir. Derinlik el becerisinden değil karardan gelir.
3. **Karar bir el hareketidir.** Seçenekli açılır pencere yok; fişe damga vurursun, çekmeceye koyarsın, geri uzatırsın.
4. **Önce dünyada gör, sonra raporda oku.** Sonuç önce bir nesne, bir ses ya da bir ziyaretçi olarak gelir, sonra sayı olarak.
5. **Her gün tek yenilik.** İlk günler birer özellik ekleyerek öğretir; ayrı bir eğitim bölümü yoktur.
6. **Her seçimin bir bedeli var.** Bir kesime yarayan şey başka bir kesimde sana pahalıya patlar.
7. **Rahat mod.** Saat baskısı olmayan bir mod sun.

## Aşama 4: aşama aşama yapım

Unity'yi (ya da kişinin tercih ettiği motoru) kullan; programlamayı Claude Code yapsın. Ayrıntı `references/yapim-asamalari.md` içinde. Ritim:

- **Bir aşama, bir yazılı plan.** Koddan önce Claude `plans/asama-N.md` yazar: hedef, dokunulacak dosyalar, tek tek bitirilip sınanabilecek kadar küçük görevler.
- **Önemli yerde önce test.** Oyunun kuralları (para, satış, itibar, kaydetme ve yükleme) otomatik testleri olan sade sınıflarda durur. Sahneler ve görüntü oynanarak denetlenir.
- **Her aşama oynanabilir biter.** Derle, başlat, yeni kısmı oyna. Neyin denetlendiğini yaz.
- **Otomatik oyuncu.** Gün döngüsü kurulunca, gözetimsiz çok gün oynayıp para ve itibarın nereye vardığını bildiren bir test ekle. Denge sorunlarını insanlardan önce bulur.
- **Önce eğlence, sonra gerçekçilik.** Gerçek rakamlar başlangıç noktasıdır, kural değil. Her şeyi doğru yapan oyuncu ilk ayda geçinebilmelidir; gerçek iş bundan sertse yumuşat ve değeri **(D)** diye işaretle.
- **İkinci model birinciyi denetler.** Birinci yapay zekânın toplu ürettiği her şeyi, özellikle çevirileri ve uzun metinleri, oyuna girmeden önce ikinci bir yapay zekâya kontrol ettir.
- **İlk günden diller.** Bütün metinleri koda değil tablolara koy; çeviri sonradan bir veri işi olur.
- **Zevk kişide kalsın.** Claude ekran görüntüleri ve kısa kayıtlar gösterir; neyin nasıl göründüğüne ve hissettirdiğine kişi karar verir.

## Aşama 5: varlıklar ve lisanslar

Küçük bir simülasyonun ihtiyacının çoğunu ücretsiz kütüphaneler karşılar (mobilya, eşya, doku, ses, yazı tipi). Her dosya projeye girmeden önce lisansını oku ve `lisanslar.md`'ye bir satır ekle (`references/varlik-lisans-tablosu.md`). Ticari kullanıma koşulsuz izin veren lisansları tercih et; atıf isteyenlerin atıf satırını kaydet ve oyunun jeneriğine koy. Model ve dokulardaki gerçek marka adlarını ve logoları sil.

Oyuncunun gördüğü içerikten (metin, görsel, ses) yapay zekâyla üretilen varsa, mağazanın yapay zekâ beyanı geçerlidir. Formu kolay doldurmak için yol boyunca liste tut.

## Aşama 6: demo ve mağaza sayfası

Tam liste `references/demo-ve-magaza-kontrol-listesi.md` içinde. Kısaca:

- **Demo oyunun ilk günleridir,** yaklaşık bir saat sürer ve sırada ne olduğuna dair bir kancayla biter.
- **Performansı ölç:** elindeki en zayıf makinede ölç ve en düşük gereksinim olarak o makineyi yaz. Daha düşüğünü ancak ölçtükten sonra yaz.
- **Mağaza sayfasını erken aç.** İstek listeleri sen yaparken birikir; mağaza sayfası, kısa fragman ve gerçek oynanış görüntüleri çıkıştan önce gelir, sonra değil.
- **Demoyu gerçek insanlara oynat ve izle,** sessizce; duraksadıkları her yeri not et. Küçük düzeltmeler (önemli bir rakamı oynatmak gibi) çoğu zaman baştan tasarımdan iyidir.
- **Mağazanın güncel kurallarını o gün oku:** ekran görüntüsü şartları, kapsül görsel kuralları, kayıt ücreti, festival tarihleri ve koşulları. Her birini kaynağı ve tarihiyle yaz.

## Bu skill neyi vaat etmez

İyi bir süreç satışı garanti etmez. Başarılı simülasyonlar yılların tecrübesini, zamanlamayı ve şansı birleştirir. İlk demoyu sonuç değil, ölçümün başlangıcı say.
