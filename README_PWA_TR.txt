RUN THE WORLD — PWA PACKAGE v27.06

PAKET İÇERİĞİ
- index.html: Güncellenmiş oyun
- manifest.webmanifest: PWA adı, ekran modu ve goril uygulama ikonu
- sw.js: Çevrimdışı önbellek / service worker
- gorilla-icon.svg: RUN THE WORLD goril ikonu

v27.06 DEĞİŞİKLİKLER
- Coin üretimi ve mıknatıs çekişi sabit yol yüksekliğine kilitlendi.
- Kaçan NPC'ler büyütüldü, yüz detayları eklendi ve Kong ile aynı ileri yönde koşacak şekilde düzeltildi.
- iPhone/Android FP Inspect/Slash tuşları küçültülüp konumları değiştirildi; bıçak merkeze yaklaştırıldı.
- Ayarlara dil seçimi ve dokunmatik kontrol konumu düzenleme eklendi.
- 20 dil seçeneği: English, Türkçe, Português, Tiếng Việt, Filipino, Español, Français, 日本語, العربية, Íslenska, 한국어, Kiswahili, Русский, Ελληνικά, हिन्दी, Norsk, Deutsch, Italiano, ไทย, Rumantsch.
- 25 ülke rotası için ülke adları yerel dile göre gösterilir. İsviçre dilleri ayrıca listelenmiştir.
- Menü, ayarlar, görevler, başarımlar, temel oyun ekranı, hikâye kartları ve Free Mode kontrolleri dil seçimine bağlandı.
- Görevler ve başarımlar daha zor hedeflere çıkarıldı.
- Normal Oyna/Auto, son ulaşılan ve açılan ülkeden devam eder.

YÜKLEME
1. ZIP dosyasını açın.
2. İçindeki TÜM dosyaları aynı web klasörüne yükleyin.
3. Siteyi HTTPS üzerinden açın.
4. iPhone: Safari > Paylaş > Ana Ekrana Ekle.
5. Android/Chrome: Menü > Uygulamayı yükle / Ana ekrana ekle.

ÖNEMLİ
- PWA service worker HTTPS veya localhost gerektirir.
- manifest.webmanifest, sw.js ve gorilla-icon.svg dosyaları index.html ile aynı klasörde kalmalıdır.
- Güncelleme sonrası eski önbellek bir kez yenilenebilir; uygulamayı kapatıp yeniden açın.
- Altı gömülü JavaScript bloğu sözdizimi kontrolünden geçti. Gerçek iPhone/Android cihazında oynanış testi yapılmış değildir.
