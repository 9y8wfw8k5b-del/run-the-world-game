RUN THE WORLD — GOLD PWA PACKAGE v27.08

PAKET İÇERİĞİ
- index.html: Gold oyun sürümü
- manifest.webmanifest: PWA adı, ekran modu ve uygulama ikonu
- sw.js: Sürüm kontrollü çevrimdışı önbellek
- gorilla-icon.svg: Uygulama ve ana ekran ikonu
- README_PWA_TR.txt: Bu kurulum ve değişiklik notu

v27.08 GOLD — ÖNEMLİ DÜZELTMELER
- Kaçan NPC ile Kong kovalamacası birbirinden bağımsız hareket ediyor. Kong NPC'ye yetişip onu geçmiyor; ikisi aynı tempoya yakın koşuyor. NPC önce uzaklaşıp görünümden çıkıyor, Kong arkasından daha uzağa doğru koşmaya devam edip sonra kayboluyor.
- NPC karşılaşması seyrekleştirildi. Her NPC'nin arkasından Kong gelmiyor; yaklaşık %42 olasılıkla takip başlıyor ve karşılaşmalar arasında bekleme süresi var.
- Tren güzergâhı temizlenirken coinler artık silinmiyor. Coin üretimi tren şeritlerini yasaklamıyor; tren geçerken coinler sahnede kalıyor.
- Aynı şeritteki bariyerler, özellikle uzun rampalar, yeni bariyer doğmadan önce mesafeye göre kontrol ediliyor. Yeterli tepki mesafesi yoksa yeni bariyer atlanıyor.
- Mobil ülke seçimi 5 sütunluk sabit ölçülü grid'e alındı. Her ülke aynı genişlik ve yükseklikte, satırlar aşağı doğru devam ediyor.
- Sağ üst hızlı restart butonu kaldırıldı. Restart, Ayarlar penceresine taşındı ve seçili dile göre etiketleniyor.
- FP bıçak pivotu artık bileğe bağlı. Inspect animasyonu omuz/kolu büyük ölçüde sabit tutup bilek ve parmak hareketiyle bıçağı gösteriyor. Dirsek eklemine daha belirgin bir manşet detayı eklendi.
- Eksik iPhone touch-icon dosya yolu kaldırıldı; mevcut goril SVG ikonu kullanılıyor.
- Önceki 20 dil oyun içi bildirim ve Kong oyun sonu metinleri korunuyor.

KURULUM
1. ZIP dosyasını açın.
2. İçindeki beş dosyanın tamamını aynı web klasörüne yükleyin.
3. Siteyi HTTPS üzerinden açın.
4. iPhone: Safari > Paylaş > Ana Ekrana Ekle.
5. Android/Chrome: Menü > Uygulamayı yükle / Ana ekrana ekle.

ÖNEMLİ
- Service worker HTTPS veya localhost gerektirir.
- index.html, manifest.webmanifest, sw.js ve gorilla-icon.svg aynı klasörde kalmalıdır.
- Eski sürüm önbellekte kalırsa siteyi yenileyin; ana ekran uygulamasını tamamen kapatıp yeniden açın.
- Altı JavaScript bloğunun sözdizimi kontrolünden geçirildiği, HTML ID'lerinde tekrar bulunmadığı doğrulandı.
- Gerçek iPhone/Android cihazında oynanış testi yapılamadı; bu nedenle Gold paketi kod ve statik kontrollerden geçti, fiziksel cihaz onayı henüz yok.
