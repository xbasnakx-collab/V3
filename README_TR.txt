VORTEX SANAL İŞLEM LABORATUVARI v0.3
====================================

KURULUM
1) ZIP dosyasını aç.
2) İçindeki index.html, manifest.webmanifest ve sw.js dosyalarını GitHub deposunun kök dizinine yükle.
3) Mevcut dosyaları değiştirmeyi onayla.
4) GitHub > Settings > Pages bölümünde main / root seçili olsun.
5) Yayınlandıktan sonra sayfayı aç. İlk kullanımda internet gerekir.

YENİLİKLER
- 20 USDT sembollük coin listesi.
- Binance USDⓈ-M Futures ve OKX USDT Swap geçmiş mum verisi.
- 5m / 15m / 30m / 1h ortak zaman imleci; zaman dilimi değişince mümkün olduğunca aynı piyasa anına geçiş.
- Oynat / duraklat / hız seçimi / ileri-geri.
- Binance USDⓈ-M Futures herkese açık WebSocket canlı kline akışı (API anahtarı gerekmez).
- Grafikte mum aralığı çizerek örüntü kaydetme ve aynı coin/zaman dilimindeki geçmişte özellik benzerliği arama.
- İsteğe bağlı giriş gerekçesi ve güven puanı.
- İşlem, açık pozisyon ve örüntü kayıtlarını localStorage içinde saklama.
- Coin ve zaman dilimi bazında performans tablosu.
- Spread/kayma varsayımları ile komisyonlu sanal P/L.
- CSV dışa aktarma ve temel işlem sonrası hata değerlendirmesi.

ÖNEMLİ SINIRLAR
- Gerçek emir gönderilmez; API anahtarı istenmez.
- Canlı WebSocket yalnızca Binance USDⓈ-M Futures içindir. OKX bu sürümde geçmiş veri kaynağıdır.
- Canlı akış, geçmiş simülasyon zaman çizgisinden ayrı tutulur.
- Örüntü motoru gerçek makine öğrenmesi değildir. Mum özellikleri ve basit benzerlik mesafesi kullanır; kârlılık garantisi vermez.
- Hata analizi temel mum özellikleri ve kayıtlı gerekçeye dayanır. Bu sürümde işlem anındaki bütün üst/alt zaman dilimi bağlamı eksiksiz kaydedilmez.
- LIQ fiyatı basitleştirilmiş tahmindir; borsanın kademeli bakım marjı ve tüm pozisyon kuralları uygulanmaz.
- Spread ve kayma değerleri kullanıcı varsayımıdır, canlı order book ölçümü değildir.
- Tarayıcı verileri yalnızca o cihazda tutulur. Tarayıcı verisini silmek kayıtları silebilir. Düzenli CSV yedeği al.
- Harici Lightweight Charts kütüphanesi CDN'den yüklenir.

TEST DURUMU
- HTML/JS statik kontrolleri ve temel akış testleri bu pakette ayrıca yapılmalıdır.
- Gerçek Binance/OKX ağ bağlantısı, Android cihaz ve GitHub Pages ortamı üzerinde kullanıcı tarafında doğrulanmadan canlı bağlantı başarılı ilan edilmez.
