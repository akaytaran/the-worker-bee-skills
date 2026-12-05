---
name: yapay-zeka-dizi-kanali
description: YouTube için yapay zekâ ile üretilen dizi ya da kısa film kanalını, "başlamaya değer mi" sorusundan yayımlanmış ilk bölüme kadar hazırlar. Biri yapay zekâ dizi, yapay zekâ film, dikey mikro dizi ya da AI drama kanalı açmak istediğinde, bu videoların nasıl yapıldığını sorduğunda, dizi kitabı, karakter sayfası, çekim listesi ya da üretim bütçesi istediğinde, ya da böyle bir kanalın para kazanıp kazanamayacağını ve para kazanmanın açık kalıp kalmayacağını sorduğunda kullan. Herhangi bir görsel ve video modeliyle çalışır; belirli bir aracı varsaymaz, işi planlar, fiyatlar ve denetler.
---

# Yapay zekâ dizi kanalı: fikirden ilk bölüme

Yapay zekâ dizisini hayal etmek ucuz, üretmek pahalıdır. Para en çok iki yerde kaybedilir: sıradan kanalların ne kazandığına bakmadan başlamak ve hikâye, kadro ve çekim listesi kesinleşmeden video üretmek. Bu skill ucuz kararları başa, ücretli üretimi sona koyar.

Altı aşamada ilerler. Her aşama kişide kalan bir dosyayla biter; iş istenen noktada durdurulup sonra sürdürülebilir.

| Aşama | Ne kararlaştırılır | Bıraktığı dosya |
|---|---|---|
| 1. Gerçeklik kontrolü | Başlanacak mı, hangi formatta | `karar.md` |
| 2. Dizi kitabı | Hikâye, kadro, dünya, hiç değişmeyen kurallar | `dizi-kitabi.md` |
| 3. Referans seti | Her karakter ve mekân için tek sabit görünüm | `referanslar/` görselleri + `kadro.md` |
| 4. Bölüm ve çekim listesi | Her çekim, üretilmeden önce fiyatlanmış halde | `bolum-01.md` |
| 5. Üretim | Önce ucuz taslak, sonra tek seferde final | klipler + `defter.csv` |
| 6. Yayın | Bildirim, meta bilgiler, kanıt | `yayin.md` + kanıt klasörü |

## Temel kurallar

- **Harcamadan önce sor.** Her ücretli üretimden önce o partinin fiyatını göster ve onay bekle. Fiyatı o anda araçtan oku; kredi ve model fiyatları sık değişir, bu yüzden ezberden ya da bir eğitim videosundan alınmış rakam kullanma.
- **Tahmin etme, ölç.** Kazanç rakamları, fiyatlar ve politika kuralları o gün kaynağından okunur ve tarihiyle yazılır. Doğrulanamayan bir şey için tahmin değil "doğrulanmadı" yaz.
- **Fikri kişi yazar.** Ana fikir, karakterlerin isteği ve dönüm noktası kişiden gelir; model bunları geliştirir ve biçimlendirir. Tek bir kişinin emeği olduğu belli olan kanal, platform kuralları açısından da daha güvenli yerdedir (6. aşama).
- **Gerçek kimse yok.** Gerçek kişilerin yüzü ya da sesi, var olan diziler, karakterler ve müzikler kullanılmaz. Kadro tamamen uydurmadır.
- **Etiketle.** Gerçekçi görünen yapay zekâ sahneleri yüklerken "değiştirilmiş içerik" olarak bildirilir. Bu bir üslup tercihi değil, platform kuralıdır.

## 1. aşama: gerçeklik kontrolü

Hiçbir şey yazmadan önce bunu yap. `references/gerceklik-kontrolu.md` dosyasını izle ve `references/gerceklik-kontrolu-calisma-sayfasi.md` dosyasını doldur.

Özetle: arama talebini ölç, trend başladıktan sonra açılmış kanallardan örnek al, tahmini kazançların **medyanını** al (ortalamayı ya da en çok kazananları değil), formata göre ayır (kısa dikey bölümler ve uzun bölümler) ve her birinin yanına üretim fişini koy. Her format için karar **geç**, **bekle** ya da **değer** olur.

İki sonucun açıkça söylenmesi gerekir:

- Bir formattaki sıradan kanal kazandığından fazlasını harcıyorsa bunu söyle ve dur; kişinin reklam geliri dışında bir nedeni (müşteri, kendi ürünü, platform anlaşması, pratik yapmak) yoksa devam etme.
- Reklam geliri ancak platform kanalı iş ortağı programına kabul ettikten sonra başlar ve kabul garanti değildir. Bütçeyi ilk bölümler hiçbir şey kazandırmayacakmış gibi yap.

## 2. aşama: dizi kitabı

Sonraki bütün istemlerin dayandığı tek dosya. `references/dizi-kitabi-sablonu.md` şablonunu kullan. Şunları sabitler:

- **Tek cümlelik ana fikir:** bir yabancının bir saniyede anlayacağı kadar yalın; kim, ne istiyor, önünde ne var.
- **Dizinin motoru:** bölümler boyunca açık kalan soru ve her bölümün eklediği yeni engel ya da kişi.
- **Kadro:** her karakter için ad, istek, kusur, sabit görünüm (yüz, saç, yapı, tek bir imza kıyafet) ve **ses tarifi** (yaş, tempo, ton, aksanın fonetik tarifi). Ses tarifi, o karakterin konuştuğu her sahneye kopyalanır.
- **Dünya:** hikâyenin dönüp geldiği üç ile beş mekân; her biri bir kez tarif edilir.
- **Değişmeyen gerçekler:** asla kaymaması gereken her şey (bir yara izi, bir yüzük, sırrı kimin bildiği).
- **Çeşitlilik planı:** kanalın kullanacağı sonraki iki üç hikâye türü. Her videosu aynı kalıbın yeni isimlerle tekrarı olan kanal, platformların "tekrarlayan içerik" dediği şeydir; çeşitliliği şimdiden planla.

1. aşamadaki format kararını kitabın en başına yaz (en boy oranı, bölüm süresi, haftalık bölüm sayısı). Takvim gerçekçi olmalı: hiçbir insanın tutturamayacağı bir yayın temposu otomasyon gibi görünür.

## 3. aşama: referans seti

Tutarlılık daha uzun istemlerden değil, referanslardan gelir. Ayrıntılar `references/referans-seti.md` dosyasında. Özü:

- Her karakter için düz, nötr arka planda bir **karakter sayfası:** önden tam boy, arkadan tam boy, yüz yakın plan. Yüz referansı olarak tam olarak bir net yüz bırak; model iki yüz arasında seçim yapmak zorunda kalmasın.
- Hikâye için önemli ayrıntılara (takı, dövme, bir nesne) ayrı yakın plan referanslar.
- Her **mekân** dümdüz karşıdan değil, üç çeyrek açıdan; böylece yeni kamera konumları inandırıcı kalır. Tek seferlik bir mekân için ana mekânı stil referansı olarak ver.
- Her referansa kısa ve sabit bir ad ver, dizinin sonuna kadar her istemde aynı adı kullan. Adları ve dosya yollarını `kadro.md` dosyasına yaz.

Görsel, videodan çok daha ucuzdur. Herhangi bir video üretilmeden önce bütün referans setini kişiye onaylat.

## 4. aşama: bölüm ve çekim listesi

Bölümü dört vuruşla yaz, sonra çekimlere böl. Şablon `references/cekim-listesi-sablonu.md` dosyasında.

1. **Kanca:** hiçbir hazırlık yapmadan, bölümün en sert anıyla birkaç saniyelik açılış.
2. **Bağlam:** kim, nerede; her 20 ile 30 saniyede bir duygusal iniş ya da çıkış.
3. **Tırmanış:** kimsenin beklemediği dönüş ya da sahneye giren yeni biri.
4. **Yarıda kesiş:** cevap gelmek üzereyken kes.

Para ve tekrar çekim kazandıran çekim kuralları:

- Her çekimde tek hareket, her biri üç ile beş saniye.
- Konuşmalı çekim tek kişilik yakın plandır. İki kişilik konuşma, art arda kesilen iki yakın plandır.
- **Tepki çekimleri ayrı çekimlerdir.** Her kritik ana yalnızca tepki veren bir yüzden oluşan bir çekim ekle ve duyguyu adıyla ("şaşırıyor") değil, somut bir durumla ("hayatında hiç görmediği bir şeyi görmüş gibi") tarif et. İzleyiciyi tutan oyunculuktur.
- Her çekim satırında şunlar bulunur: süre, kullanılan referanslar (adlarıyla), hareket, replik ve konuşan, kamera, istem.

Sonra **listeyi üretmeden önce fiyatla:** model ve çözünürlük başına saniye, çarpı bugün araçtan okunan fiyat. Tekrar çekimler için bir satır ekle (başlangıçta her üç çekimde bir tekrar varsay, ilk bölümden sonra gerçek oranla değiştir). Toplamı göster ve onay al.

## 5. aşama: üretim

- **Önce taslak.** Bölümü, oyunculuğu ve sürekliliği hâlâ gösteren en ucuz ayarda bir kez üret. Duyguyu ve hikâyeyi orada değerlendir. Bir çekimi ancak taslakta çalıştıktan sonra final modele ve çözünürlüğe taşı.
- **Tekrarı gerekçeyle yap.** Bir çekim tutmadığında neyin yanlış olduğunu yaz ve istemi ya da referansı buna göre değiştir; hiçbir şeyi değiştirmeden yeniden üret tuşuna basma.
- **Her üretimi deftere yaz** (`defter.csv`): tarih, çekim, model, çözünürlük, saniye, maliyet, kullanıldı ya da atıldı. Defter, bitmiş dakika başına gerçek maliyeti verir; sonraki bölümde 4. aşamadaki tahminin yerini bu alır.
- **Sade kurgula:** çekimler arasında düz kesme, büyük ve ortalanmış altyazı (izleyicinin çoğu sessiz izler), lisansı sende olan ses efekti ve müzik, sonraki bölümü işaret eden son kare. Final daha düşük çözünürlükte üretildiyse büyütmeyi en sonda yap.

Yüklemeden önce bitmiş bölümü kişiyle birlikte baştan sona izle. Adları, yüzleri ve kıyafetleri `kadro.md` ile karşılaştır.

## 6. aşama: yayın ve para kazanmanın açık kalması

`references/yayin-ve-politika.md` dosyasını izle. Değiştirilmiş içerik bildirimini, başlık ve kapağı, dizi başına oynatma listesini, bölümleri, altyazı ve çevirileri, planlamayı ve kanalı platformun özgünlük kuralları içinde tutan alışkanlıkları kapsar:

- kanalın arkasında görünen gerçek bir kişi (ad, Hakkında metni, nasıl yapıldığı),
- her bölüm için insan yazarlığını gösteren bir **kanıt klasörü** (dizi kitabı, çekim listesi, defter, taslaklar),
- tek kalıp yerine çeşitlenen hikâyeler,
- etki için aşağılama ya da acıya yaslanan hiçbir şey.

İlk yüklemeden önce platformun güncel politika sayfalarını oku ve tarihi `yayin.md` dosyasına yaz. Bu alandaki kurallar birkaç kez değişti.

## İlk bölümden sonra

Defteri 1. aşamadaki fişle karşılaştır. Dakika başına gerçek maliyet fişin varsaydığından yüksekse kararı gerçek rakamla yeniden ver. Durma kuralını şimdi, kişiyle birlikte belirle: format değiştirilmeden ya da dizi bitirilmeden önce kaç bölüm ya da ne kadar para.
