# SSS

**Borasuki'yi çalıştırmak için ne gerekiyor?**
Windows 10 ya da 11 (x64), uyumlu bir NVIDIA ekran kartı ve sürücüsü, en az 7 GB boş disk alanı. İşlemciyle çalışma seçeneği yok. Windows 11'de denendi; Windows 10'da çalışması beklenir ama denenmedi.

**Windows kurulum dosyası için uyarı veriyor. Bu normal mi?**
Evet, kurulum dosyası imzalı değil. SHA-256 değerini [sürüm sayfasındaki](https://github.com/huseyincancalti/Borasuki/releases) değerle karşılaştır, sonra "More info → Run anyway" seçeneğini kullan.

**İlk açılışta neden yaklaşık 3 GB indiriliyor?**
Kurulum dosyası küçük; işleme bileşenleri yayıncılarından indirilir ve sabit SHA-256 değerleriyle doğrulanır. Yarıda kalan indirme kaldığı yerden sürebilir.

**Videom kabul edilmiyor. Hangi videolar çalışır?**
SDR, progressive ve sabit kare hızlı videolar. HDR, interlaced ve değişken kare hızlı kaynaklar bu beta sürümde desteklenmiyor.

**İş, ekran kartı belleği yetmediği için başarısız oluyor. Ne yapabilirim?**
Ekran kartını yoran diğer programları kapat ve "Retry" düğmesine bas. Sorun sürerse "Save diagnostics package" ile paketi oluştur, içeriğine göz attıktan sonra bir [issue](https://github.com/huseyincancalti/Borasuki/issues/new) ekine koy.

**Videolarım bir yere yükleniyor mu?**
Hayır. Videolar, geçmiş, ayarlar ve günlükler bilgisayarında kalır; uygulama verisi `%LOCALAPPDATA%\KaraKedi\Borasuki` altındadır. Güncelleme kontrolü GitHub'dan sürüm listesini ister ve bunların hiçbirini göndermez.

**Nasıl güncellerim?**
Borasuki yeni sürüm çıkınca haber verir ama kendisi kurmaz. Programı kapat ve yeni kurulum dosyasını eskisinin üzerine çalıştır; ayarlar ve geçmiş korunur.

**Ücretsiz mi?**
Evet, kaynak kodu MIT lisanslı. İndirilen işleme bileşenlerinin kendi lisansları var; [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasında listeleniyor.
