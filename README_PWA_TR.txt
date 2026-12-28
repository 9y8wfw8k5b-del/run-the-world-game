RUN THE WORLD — GOLD PWA PACKAGE v27.09

PAKET İÇERİĞİ
- index.html: v27.09 GOLD oyun sürümü
- manifest.webmanifest: PWA adı, bağımsız ekran modu ve PNG ikonları
- sw.js: v27.09 çevrimdışı önbellek
- gorilla-icon.svg: tarayıcı sekmesi / SVG simgesi
- gorilla-icon-180.png: iPhone Safari ana ekran ikonu
- gorilla-icon-192.png: Android / PWA ikonu
- gorilla-icon-512.png: yüksek çözünürlüklü PWA ikonu
- README_PWA_TR.txt: kurulum ve sürüm notları

v27.09 GOLD — YENİLİKLER
- First Person el/kol ölçeği küçültüldü, omuz ve önkol daha kompakt hale getirildi; el sağ-alt köşeye çekildi. Free Mode ve normal FP aynı ölçeği kullanıyor.
- Rainbow VIP seçiliyken FP eldiven, cilt, kol zırhı ve kol kılıfı da animasyonlu gökkuşağı renklerine geçiyor.
- Menüde 25 ülke adı aynı boyutlu kartlara alındı. 6 satırlı, sütunlar aşağı doğru dolan 5 sütun düzeni kullanılıyor. İtalya beşinci sütunun en alt hücresinde FINAL olarak gösteriliyor. Mod kartları ülke listesinden ayrıldı.
- Ekranın altındaki FP PRO / COMBO satırı kaldırıldı.
- Oyuna sol ve sağ şerit değiştirme dokunmatik tuşları eklendi; yukarı/aşağı (zıpla/kay) tuşlarıyla aynı boyut sisteminde.
- Ayarlardaki Move Touch Controls aracı dört yön oyun tuşlarını, Free Mode yön tuşlarını ve FP aksiyonlarını sürükleyip bırakmayı destekliyor. Dokunma yakalama ve sıfırlama davranışı iyileştirildi.
- Mirror Mode'da FP ve üçüncü şahıs görünümü canvas üzerinden net biçimde 180 derece çevriliyor; kamera dönüşünün ikinci kez flip etmesi engellendi.
- Kaçan NPC'nin Kong takibi daha uzaktan başlıyor; Kong daha doğal bir aralıkla yaklaşırken NPC önce uzaklaşıyor ve Kong kendi koşusunu sürdürüyor.
- Bariyer üretimi görüş mesafesinin daha ilerisine taşındı. Trenler bariyerleri silerek yol açmıyor; zaten temiz olan şeridi seçiyor. Böylece bariyerlerin bir anda yok olması engellendi.
- Free Mode'daki ülke portalları 25 ülkenin tamamını kapsıyor. İlk keşifte 75 coin veriliyor ve keşif sayacı kaydediliyor.
- İspanya'ya Endülüs tarzı çan kulesi, kemerli plaza, portakal ağaçları ve çeşme eklendi. Fransa, İtalya, Birleşik Krallık, Avustralya, İsviçre ve Tayland için de ayırt edici şehir yapıları eklendi; diğer tematik harita yapıları korunuyor.
- iOS için ayrı 180×180 PNG Apple Touch Icon oluşturuldu; manifestte 192×192 ve 512×512 PNG ikonları tanımlandı. Service Worker yeni ikonları önbelleğe alıyor.

KURULUM
1. ZIP dosyasını açın ve tüm dosyaları aynı web klasörüne yükleyin.
2. Siteyi HTTPS üzerinden açın.
3. iPhone: Safari > Paylaş > Ana Ekrana Ekle.
4. Android/Chrome: Menü > Uygulamayı yükle / Ana ekrana ekle.
5. Yeni ikonun görünmesi için eski ana ekran kısayolunu kaldırıp Safari'de sayfayı yeniden açın ve yeniden ekleyin. Gerekirse Safari site verisini/önbelleğini temizleyin.

ÖNEMLİ
- Service Worker HTTPS veya localhost gerektirir.
- index.html, manifest.webmanifest, sw.js ve tüm ikon dosyaları aynı klasörde kalmalıdır.
- iOS ana ekran ikonunda SVG yerine gorilla-icon-180.png kullanılır.
- JavaScript sözdizimi kontrolü v27.09 için yapıldı; tüm gömülü script blokları parse edildi ve yinelenen HTML ID bulunmadı.
- Gerçek iPhone/Android cihazında test yapılmadı. iPhone ana ekran ikonu için doğru Apple Touch PNG bağlantısı ve PWA dosyaları eklendi; fiziksel cihazda doğrulama henüz yapılmadı.
