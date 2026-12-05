# Claude Code ve Unity ile yapım

## Kurulum aşaması
- Kalıcı kullanacağın çizim hattı ve girdi sistemiyle yeni Unity projesi. İlk saatten sürüm denetimi; büyük dosyalar LFS ile.
- Düzenleyici (EditMode) testleri için bir test derlemesi, oynatma (PlayMode) testleri için bir tane.
- Planladığın her dil için metin tabloları; yalnız biri dolu olsa bile.
- Claude için kısa bir proje talimatı dosyası: klasör düzeni, adlandırma, gerçeklik kuralı, testlerin nasıl çalıştırıldığı, sormadan neyin değiştirilmeyeceği.

## Her aşama
1. Claude tasarım belgesinin aşamaya ait bölümlerini okur.
2. Claude `plans/asama-N.md` yazar: hedef, dosyalar, görevler. Kişi onaylar.
3. Her görev için: testi yaz, geçir, açık bir mesajla kaydet (commit).
4. Derle, yeni kısmı oyna, ekran görüntüsü al, neyin denetlendiğini yaz.
5. Yapım sırasında bir karar değiştiyse tasarım belgesini güncelle.

## İş simülasyonu için önerilen aşama sırası
1. Oda ve eller: yürümek, almak, taşımak, bırakmak.
2. Çekirdek iş eylemi baştan sona, bir kez, çirkin ama çalışır.
3. Satış: müşteriler, para, günün sonu.
4. İlk sonuç sistemi (itibar, okur güveni, müşteri memnuniyeti).
5. Kaydetme ve yükleme.
6. Seviyeler ve ilk işe alım.
7. Olaylar ve ilk ikilem.
8. Cila turu: sesler, hareket, her eyleme küçük karşılık.
9. Diller, ayarlar, performans ölçümü.
10. Demo derlemesi ve sonu.

## Otomatik oyuncu
Oyunun kurallarını basit seçimlerle (hep güvenli seçenek, hep riskli olan, rastgele) çok sayıda oyun günü boyunca çalıştıran ve para ile itibar eğrilerini yazdıran bir test yaz. Her denge değişikliğinden sonra çalıştır.
