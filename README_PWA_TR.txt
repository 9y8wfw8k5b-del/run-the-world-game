RUN THE WORLD — PWA PACKAGE v27.07

PAKET İÇERİĞİ
- index.html: Güncellenmiş oyun
- manifest.webmanifest: PWA ayarları ve goril ikonu
- sw.js: Çevrimdışı önbellek / service worker
- gorilla-icon.svg: Uygulama ikonu

v27.07 DEĞİŞİKLİKLER
- Coin üretimi sabit yol yüksekliğine kilitlendi; rampaların üstündeki coin satırları kaldırıldı.
- Coinler bariyer/tren çarpışma koridorunda doğmuyor. Tren doğarken aynı şeritteki engel, coin ve güçlendiriciler temizleniyor; tren şeridi tren geçene kadar yeni engellere kapatılıyor.
- Kaçan NPC büyütüldü, yüz detayları eklendi; bariyer yaklaşımında zıplama veya eğilme animasyonu yapıyor.
- Kaçan NPC'nin arkasından goril kovalaması daha sık tetikleniyor; goril kopyasının görünürlüğü oyuncunun şeridine bağlı değil ve kol/bacak animasyonu eklendi.
- Kong'a yanak ve omuz kürk detayları eklendi.
- iPhone FP bıçağı ekranın merkezine yaklaştırıldı. Otomatik dokunma ile slash kaldırıldı; slash için buton veya F tuşu kullanılır.
- Free Mode'da oyuncu gövdesi FP kameranın içinden gizlendi; hareket ve kamera kontrolleri korunuyor.
- Fever göstergesi üst HUD çakışmasından uzaklaştırıldı; 3P/FP, kaykay ve menü butonları mobil ekranda daha kompakt.
- Tüm ülke kartları sabit ölçüye alındı; iPhone'da 4/5 sütun düzeni kullanılır.
- Oyun içi bildirimler, Near Miss, Fever, güçlendirici adları, görev/başarım durumları, Free Mode, game-over etiketleri ve Kong'un oyun sonu replikleri 20 dile bağlandı.
- Görev hedefleri daha zorlu seviyelerde tutuldu; son açılan ülkeden devam etme korunuyor.

YÜKLEME
1. ZIP dosyasını açın.
2. İçindeki TÜM dosyaları aynı web klasörüne yükleyin.
3. Siteyi HTTPS üzerinden açın.
4. iPhone: Safari > Paylaş > Ana Ekrana Ekle.
5. Android/Chrome: Menü > Uygulamayı yükle / Ana ekrana ekle.

ÖNEMLİ
- PWA service worker HTTPS veya localhost gerektirir.
- index.html, manifest.webmanifest, sw.js ve gorilla-icon.svg aynı klasörde kalmalıdır.
- Eski sürüm önbellekte kalırsa siteyi bir kez yenileyin veya ana ekran uygulamasını kapatıp yeniden açın.
- Altı gömülü JavaScript bloğu sözdizimi kontrolünden geçirilmiştir. Gerçek cihazda tam oynanış testi yapılmış değildir.
