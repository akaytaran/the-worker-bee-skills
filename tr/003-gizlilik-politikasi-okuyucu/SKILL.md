---
name: gizlilik-politikasi-okuyucu
description: Herhangi bir oyunun, uygulamanın ya da hizmetin gizlilik politikasını (ve kullanım şartlarını) okur, sıradan bir insanın harekete geçebileceği tek sayfalık bir rapora çevirir; neyin toplandığını, kime gittiğini, "Kabul et"e basınca neyi kabul ettiğini, hangi söylentilerin doğru olduğunu ve gerçekten var olan vazgeçme yollarını. Biri bir oyunun ya da uygulamanın ne topladığını, verisini satıp satmadığını ya da paylaşıp paylaşmadığını, "Kabul et" ile neye onay verdiğini, viral bir gizlilik iddiasının gerçek olup olmadığını ya da verisini nasıl isteyeceğini, sileceğini veya satışını nasıl durduracağını sorduğunda kullan. Belgelerden alıntı yapar; hukuki tavsiye vermez.
---

# Gizlilik politikası okuyucu

"Kabul et" düğmesinin arkasındaki belgeyi neredeyse kimse okumaz; korkutucu soruların cevabı çoğu zaman orada açıkça yazar. Bu skill belgeyi kişinin yerine okur, belgenin söylediğiyle insanların belge hakkında söylediğini ayırır ve harekete geçilebilecek tek bir sayfayla biter.

| Adım | Ne yapılır | Raporda nereye gider |
|---|---|---|
| 1. Bul | Doğru belgeler, tarihleri ve sürümleri | "Okunan belgeler" |
| 2. Envanter | Ne toplanıyor, belgenin kendi kategorileriyle | "Ne topluyorlar" |
| 3. İzle | Kime gidiyor: satılan, paylaşılan, teslim edilen, devredilen | "Nereye gidiyor" |
| 4. Haklar | Hukuki dayanak, saklama, silme, tahkim, reşit olmayanlar | "Neyi kabul ettin" |
| 5. İddiaları kontrol et | Söylentiler ve manşetler belgeye karşı | "İddialar, kontrol edildi" |
| 6. Harekete geç | Var olan vazgeçme yolları, talepler, ayarlar | "Ne yapabilirsin" |

Sonuç tek bir dosyadır: `privacy-report.md`, `references/rapor-sablonu.md` ile kurulur.

## Temel kurallar

- **Kaynak belgedir.** Raporun her cümlesi adı verilen bir belgedeki bir satıra dayanır; önemli yerlerde kelimesi kelimesine alıntılanır. Belge söylemiyorsa rapor da söylemez.
- **Her iddiayı işaretle.** Dört işaret: **Belgeli** (birincil belgede okundu), **Haber** (ikincil kaynak söylüyor), **Tahmin** (analist ya da model), **Doğrulanmadı** (kimse kanıt göstermedi). Bir iddia popüler diye işaretini yükseltme.
- **Her şeye tarih at.** Politikalar değişir. Her belgenin "son güncelleme" tarihini ve senin okuduğun tarihi yaz.
- **Hukuki tavsiye değil.** Metnin ne dediğini anlat. Kişinin ülkesinde yasal olup olmadığına hüküm verme; gerekirse düzenleyici kuruma ya da bir avukata yönlendir.
- **Korku dili yok.** "Reklam sağlayıcılarına satıldı ya da paylaşıldı" belgenin yazdığı haliyle yeterince güçlü. Sıfat ekleme.
- **Tamamını oku.** Önemli satırlar genelde en üstte değil; Kaliforniya / ABD eyaletleri bölümünde, uluslararası aktarım bölümünde ve "toplu veri" paragrafında durur.

## Adım 1: belgeleri bul

Kişinin sorduğu ürün için topla:
1. Gizlilik politikası (çoğu zaman stüdyonun ya da uygulamanın kendi sayfası değil, yayıncının grup politikası).
2. Kullanım şartları / EULA (tahkim, izleme, içeriğine verdiğin lisans).
3. Veri talebi ya da "gizlilik tercihlerin" sayfası.
4. Arada bir platform varsa onun politikası (konsol üreticisi, uygulama mağazası, başlatıcı).

Veri sorumlusunun (hukuki şirket) kim olduğunu, "son güncelleme" tarihini ve her belgenin nerede durduğunu yaz. Ürün sayfası ana şirketin politikasına gidiyorsa okunacak belge odur. Bkz. `references/nereye-bakilir.md`.

## Adım 2: envanter

"Ne topluyorlar" tablosunu belgenin kendi kategori adlarıyla doldur. Her kategori için yaz: içinde ne var, otomatik mi toplanıyor yoksa kişi mi veriyor, hesap açmadan da toplanıyor mu. Özellikle şunlara bak:
- **Ucu açık ifadeler** ("diğer bilgi ve istatistikler", "örneğin", "bunlarla sınırlı olmamak üzere"). Alıntıla; bunların tavanı yok.
- **Oynanış / kullanım verisi** ve belgenin onu nasıl tanımladığı.
- **Profil çıkarımları** ya da benzeri: başka verilerden yapılan tahminler.
- **Dışarıdan satın alınan veri** (veri simsarları, platformlar, analiz şirketleri) ve **cihazlar arası** eşleştirme.
- **Hassas veri:** hassas konum, sohbet içeriği, ses, resmi kimlik, çocuk verisi.

## Adım 3: veriyi izle

Belgenin andığı her alıcıyı, kişinin önemseyeceği sırayla listele:
1. Şirketler grubu (gerçekte hangi şirket sorumlu).
2. Reklam ve analiz ortakları: hangi kategoriler "satıldı" ya da "paylaşıldı" (ABD eyalet açıklamaları genelde son 12 ayı listeler).
3. Hizmet sağlayıcılar.
4. Devletler ve polis: "gerektiğinde" mi, "talep edildiğinde" mi.
5. Birleşme, satış ya da iflasta alıcılar.
6. Diğer kullanıcılar (lider tabloları, herkese açık profiller).
7. Toplu ya da kimliksizleştirilmiş veri: veri artık "kişisel" sayılmayınca belge neye izin veriyor.

Reşit olmayanlar (18 ya da 13 yaş altı kullanıcılar için ne yazıyor) ve uluslararası aktarım (hangi ülkelerin mahkemeleri ve kurumları veriye ulaşabilir) da not edilir.

## Adım 4: haklar ve neyin kabul edildiği

Politikadan ve şartlardan yaz:
- Belgenin dayandığı hukuki temel (rıza, sözleşme, meşru menfaat). Çoğu kişi "rıza verdim" sanır; işlemenin büyük kısmı çoğu zaman rızaya hiç dayanmaz.
- Saklama: somut bir süre mi, "gerektiği kadar" mı.
- Silme: hesap silinince geride ne kalıyor.
- Şartlardaki izleme maddeleri (hile önleme, hizmet kullanımı).
- Tahkim ve toplu dava feragati, kimlere uygulandığı ve varsa çıkış süresi (genelde ilk kabulden sonra 30 gün).
- Kişinin kendi içeriği üzerinde verdiği lisanslar.

`references/haklar-kontrol-listesi.md` kullanılır.

## Adım 5: iddiaları kontrol et

Kişi bir söylenti, sızıntı ya da manşet yüzünden geldiyse her iddiayı belgelere ve kamu kayıtlarına karşı kontrol et:
- Alıntılanan politika satırı politikada gerçekten var mı? Güncel ve arşivlenmiş sürümlerde ara.
- Adı geçen şirket yayıncının resmi kayıtlarında (yıllık rapordaki bağlı şirket listesi) var mı?
- Belge, kod ya da ağ kaydı yayımlayan oldu mu?
- Doğrulama siteleri ne buldu?

Her iddiayı işaretiyle yaz. Sonra insanların genelde kaçırdığı kısmı yaz: gerçek belge aynı endişe hakkında zaten ne diyor. Bkz. `references/iddia-kontrolu.md`.

## Adım 6: harekete geç

Bu ürün için gerçekten var olan hamlelerle bitir, en kolaydan zora:
1. "Do Not Sell or Share" / "Gizlilik tercihlerin" bağlantısı ve tarayıcı sinyallerinin (Global Privacy Control) tanınıp tanınmadığı.
2. Veri erişim ya da silme talebi: nereden, ve söz verilen yanıt süresi.
3. Ürün ve platform içindeki gizlilik ve reklam ayarları (listelemeden önce menüde gerçekten var olduklarını kontrol et).
4. Hâlâ açıksa tahkimden çıkış süresi.
5. Bir sonraki "Kabul et" ekranını bu skill ile okumak.

Yalnızca belgelerin ya da ürünün gerçekten sunduğu hamleleri listele. Bir ayardan söz ediliyor ama bulamadıysan bunu yaz.

## Rapor

Tek sayfa. Kısa cümleler. Her satır işaretli. `references/rapor-sablonu.md` kullanılır ve okunan belgelerin tarihleriyle şu satırla biter: "Bu rapor belgelerin ne dediğini anlatır. Hukuki tavsiye değildir."
