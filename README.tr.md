# Multi-Claude Switcher

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Windows ve macOS’ta Claude Desktop hesaplarını ayrı profillerde yönet. İzin verdiğin profiller arasında yerel Code sohbetlerini eşitle.

**[Son sürümü indir](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/latest)** · [Windows x64 kurucu · 0.19.12](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.19.12/Multi-Claude-Switcher_0.19.12_windows_setup.exe) · [macOS Intel ve Apple Silicon · 0.19.11](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.19.11/Multi-Claude-Switcher_0.19.11_macos.zip)

**Hesap havuzu** · Dört hesaptan itibaren adla ara. Listeyi kaydırırken Hesap ekle, Yeniden tara ve Ayarlar yerinde kalır.

<img src="assets/profiles-tr.png" width="396" alt="Örnek hesaplarla uygulama ekranı" />

## Kurulum

Önce [Claude Desktop](https://claude.com/download) uygulamasını kur ve hesabına giriş yap.

| Sistem | Sürümler sayfasında seçilecek dosya |
|---|---|
| Windows x64 | `_windows_setup.exe` kurulum dosyasını çalıştır. WebView2 gerekir. |
| macOS · Apple Silicon ve Intel | `_macos.zip` dosyasını aç ve uygulamayı Uygulamalar klasörüne taşı. |

Windows kurucusu imzasızdır. Mac uygulaması ad hoc imzalıdır ve Apple noter onayı yoktur.

Windows’ta Başlat menüsünden veya masaüstünden **Multi-Claude Switcher** kısayolunu aç. Uygulama çalışıyorsa aynı panel açılır.

### Windows’ta WebView2

Uygulama ilk açılışta Microsoft Edge WebView2 Runtime’ı denetler. Kullanılabilir bir sürüm varsa kurulum ve indirme adımlarını atlar. Eksikse onayını ister, Microsoft’un küçük kurucusunu indirip dijital imzasını doğrular. Kurulum bitince kendiliğinden açılır. WebView2 için WinGet gerekmez.

İnternet bağlantısı olmayan bir PC için [Microsoft’un tam x64 kurucusunu](https://go.microsoft.com/fwlink/?linkid=2124701) başka bir bilgisayarda indir, taşı ve çalıştır. Sonra uygulamayı yeniden aç.

Claude Desktop için ayrı kurulum seçeneği WinGet kullanır. macOS sürümünde WebView2 gerekmez.

Windows’ta panel 90 saniye gizli kalırsa Switcher, WebView2’den bellek kullanımını azaltmasını ister. Paneli yeniden açtığında aynı pencere normal moda döner. Bellek tasarrufu sisteme göre değişir.

## Proje adları ve son aktarım

Yeni projeler okunabilir adlarla gelir. Örneğin iki ayrı Ventra projesi için ikinci klasör `Ventra (2)` olur. **Güvenilir cihazlar → Yerel proje adları** bölümünde otomatik alınan projelerin görünen adını değiştirebilirsin. Eski Claude klasörleri ve sohbet bağlantıları yerinde kalır. Tek projeyi mevcut bir klasöre almak için eşleştirme ayarlarında o klasörü seç. Aktarım proje dosyalarını kopyalamaz.

Alıcıda son başarılı içe aktarma saati görünür. Cihazları eşleştirdikten sonra göndericide paylaşılacak sohbetleri seç, alıcıda otomatik almayı ayarla.

## Güncellemeler

0.16.0’dan itibaren GitHub hesabı gerekmez. Windows açılışta ve altı saatte bir yeni sürüm arar, doğruladıktan sonra otomatik yükler. Mac aynı aralıklarla denetler ve bildirim gösterir. Her iki sistemde de yeni sürümü hemen yüklemek için **Ayarlar → Güncellemeleri denetle** seçeneğini kullan. Mac’te uygulamanın bulunduğu klasöre yazma izni gerekir.

Eski özel Windows sürümünde güncelleme düğmesi için GitHub CLI üzerinden özel depoya erişim gerekir. Erişimin yoksa ilk geçişte kurucuyu mevcut sürümün üzerine çalıştır. Mac’te ilk geçiş için Switcher’dan çıkıp eski uygulamanın yerine yenisini koy.

## Hesaplar ve Code eşitlemesi

**0.19.12 · Windows** — Hesap geçişinde aynı Code sohbetinden devam edebilirsin. Geçmişler ayrılmışsa Switcher önceki hedef sürümünü ayrıca saklar. Claude ve Code kapalıyken Ortak sohbet arşivinden geri yükleyebilirsin.

**0.19.11** · Claude ve Code kapalıyken eşitleme, kota hatasında kalmış kopyaları yeniden denetler. Daha önce yanıtlanmış bir mesajın kimliği, içeriği ve yanıt zinciri doğrulanırsa eksik geçmiş tamamlanır. Onarım mesaj göndermez.

**0.19.10** · Claude ve Code kapalıyken eşitleme, ortak geçmişi doğrulanmış kopyalarda yalnızca bir geçerli yerel proje klasörü varsa eski ve artık bulunamayan yolları yedekleyip günceller. Proje dosyaları taşınmaz.

**0.19.9** · Ayarlar’dan **Otomatik eşitleme** ve **Canlı Code eşitlemesi** seçeneklerini aç. Tek profil açıkken Switcher tamamlanan yanıtları ve yeni Code sohbetlerini bu bilgisayardaki doğrulanmış kapalı profillere aktarabilir. Bekleyen girişler yerinde kalır. Geçişte ve kapanışta tam kontrol devam eder.

**0.19.8** · Bir profilde yarım kalan araç çağrısı bu bilgisayardaki başka bir profilde tamamlandıysa eski kopyalar güncellenebilir. Son istem ve başlık kayıtları tamamlanan yanıtların aktarılmasını artık engellemez. Fark varsa karşılaştırma ekranında sohbeti açıp **Son yerel eşitleme** uyarısına bak.

**0.19.7** · **Code → Ortak sohbet arşivi → Code sohbetlerini karşılaştır** bölümünde proje veya sohbet ara. Bu bilgisayardaki her doğrulanmış hesabın kayıtlı ve eksik mesajlarını, son yanıt saatini ve kuyruk sayısını görebilirsin. Ekran etkinken 30 saniyede bir kontrol edilir. Otomatik eşitleme açıkken Claude ve Code’u tamamen kapatıp **Tüm profilleri eşitle** ile mesaj göndermeden eksikleri tamamlayabilirsin. Araç kayıtları ve saklanan dallar da sayılır. Soru işareti, sayının doğrulanamadığını gösterir.

**0.19.6** · Otomatik eşitleme açıkken her geçişte ve Claude kapandığında bu bilgisayardaki doğrulanmış profiller kontrol edilir. En güncel yanıt üçüncü bir hesapta da olabilir. Güncellenen kopyalar tekrar kontrol edilirken kuyruktaki mesajlar yeniden gönderilmez.

**0.19.5** · Code kuyruğu açıkken veya daraltıldığında bekleyen mesaj sayısı artık doğrulanabiliyor. 0.19.4 sürümünden kalan mesajları tekrar göndermeden önce sohbet geçmişini kontrol et.

**0.19.4** · Otomatik eşitlemeyle birlikte Ayarlar’dan **Code kotası dolunca hesap değiştir** seçeneğini açabilirsin. Doğrulanan kota hatasında açık iş ve kuyruğu başka bir doğrulanmış hesapta sürdürülür. Yeni hesabın kotası harcanabilir ve proje dosyaları değişebilir. Kalan kota bilinmez. Mac’te Erişilebilirlik izni gerekir.

**0.19.3** · Son yanıtsız metin kendi hesabında kalırken tamamlanmış geçmiş eşitlenir. Sonucu Code → Ortak sohbet arşivi bölümünden kontrol edebilirsin.

**Bir hesap geride kalırsa** · İşin bittiğinde Claude ve Code’dan tamamen çık. Otomatik eşitleme açıkken Switcher’ı çalışır durumda bırak. Eşitleme bitince hesabı tekrar aç. 0.19.2, geçişte arka plan işlemlerini bekler ve kapanış sonrası başarısız eşitlemeleri yeniden dener. Windows kurulumunda oturum açıldığında başlatmayı seçebilirsin.

1. Sistem tepsisinden veya menü çubuğundan Switcher’ı aç. **Ayarlar → Dil** ile Türkçeyi seç.
2. **Başka hesap ekle** ile giriş yap. Hesap geçişi öncesi çalışmanı kaydet. Switcher, Claude’u kapatıp seçtiğin profille açar.
3. Yalnızca aynı proje verilerini paylaşmaya yetkili hesapları doğrula ve istersen **Otomatik eşitleme** seçeneğini aç. Eşitleme aynı bilgisayardaki yerel Code geçmişini kapsar. Chat ve Cowork kapsam dışıdır.

## Güvenilir cihazlar ve otomatik eşitleme

### Farklı internet bağlantılarında eşitleme

1. İki cihazda da 0.19.1 veya üstünü kullan. Bilgisayarları aynı özel VPN ağına bağla. Örneğin [Tailscale](https://tailscale.com/docs/concepts/tailscale-ip-addresses) kullanıyorsan her bilgisayarda kendi VPN adresini seç. Modemde internete port açma.
2. **Code → Ortak sohbet arşivi → Cihazlar ve eşitleme** bölümünde eski ağ etkinse önce devre dışı bırak. İki tarafta da VPN adresini seçip **Yakındaki cihazları etkinleştir → Cihaz eşleştir** adımlarını izle.
3. **Davetle eşleştir → Daveti kopyala** ile daveti özel bir kanaldan diğer bilgisayara aktar. On dakika içinde yapıştırıp **Cihazı incele** düğmesine bas. Cihaz kimliklerini karşılaştır. Gönderilecek sohbetleri seç, isteği gönder ve alıcıdan onayla.
4. İki tarafta da aynı sohbetler üzerinde çalışacaksan iki yönlü paylaşımı ayarla. İçe aktarma için alıcıda Claude ve Code’u kapat. VPN ve Switcher açık olmalı. Proje dosyaları ve oturum bilgileri aktarılmaz.

Özel ağın cihazlar arası TCP 41718 bağlantısına izin vermesi gerekir. VPN’de otomatik keşif çalışmasa da davet kullanabilirsin. VPN yoksa şifreli dışa aktarma dosyasını özel olarak paylaş.

### Aynı yerel ağda

Aşağıdaki karşılaştırma özellikleri için iki bilgisayarda da 0.19.0 veya üzerini kullan. Aynı güvenilir yerel ağa bağlan. Her cihazda **Code → Ortak sohbet arşivi → Cihazlar ve eşitleme** bölümüne gir. Aynı ağdaki IPv4 adresini seçip **Yakındaki cihazları etkinleştir → Cihaz eşleştir** düğmelerine bas.

### Mac’ten Windows’a Code sohbeti aktarma

İki cihazda da 0.19.0 veya üzerini kullan. Mac’te **Bu bilgisayardan gönder**, Windows’ta **Bu bilgisayara al** seçeneğini kullan. Windows’ta Claude Desktop ve Code kapalıyken içe aktarım tamamlanır. Proje dosyalarını ayrıca taşı.

Aynı eşleştirilmiş cihazdan aynı hesaba ve projeye daha eski bir yanıt gelirse Switcher önceki içe aktarımla karşılaştırır. Kayıtlı konuşmanın başıyla tam eşleşen eski geçmişi yeniden eklemez. Ayrı dalları ve mevcut kopyaları silmez. Tek seferlik arşiv aktarımları ayrı kopyalar oluşturabilir.

### Boş hesapla ilk aktarım

Yeni bilgisayarda Claude Desktop’a giriş yap. Code sohbeti başlatman veya mesaj göndermen gerekmez. Cihaz eşleştirirken onay vermeden önce aktarım modunu seç.

1. Eski bilgisayarda **Bu bilgisayardan gönder** seçeneğini aç. Proje adına tıkla ve istediğin sohbetleri seç. Yeni eşleştirmelerde liste boş başlar. Seçilen sohbetlerin sonraki kayıtlı yanıtları da otomatik gider. Tüm projeyi paylaşmak için **Sonradan açılacaklar dahil tüm sohbetler** kutusunu ayrıca işaretle.
2. Yeni bilgisayarda **Bu bilgisayara al** önerisini ve ilk aktarım hesabını kontrol et. Varsayılan konum kullanıcı klasöründeki **Switcher Projects** klasörüdür. İstersen **Ana klasör seç…** ile başka bir konum belirle. Proje klasörlerinin oluşturulmasına izin ver.
3. Cihaz kimliklerini karşılaştırıp eşleştirmeyi onayla. İlk indirme otomatik başlar. Kaynak bilgisayarı ve iki Switcher’ı açık tut. Alıcıda Claude Desktop ve Code açıksa şifreli paketler bekler. İçe aktarmak için alıcıda Claude’u tamamen kapat. İşlemden sonra Claude’u aç.
4. Daha önce eşleştirdiysen **Güvenilir cihazlar → Proje aktarımını ayarla** yolunu kullan. Kaynakta paylaşımı kaydet. Alıcıda paylaşılan proje listesinden birini seçerek **Tek proje için mevcut klasörü kullan…** seçeneğiyle doğrudan yerel klasöre bağlayabilirsin. **Aktarım ayarlarını kaydet** düğmesine bas.

**Hangi hesap güncellenir?** Switcher kaydedilmiş hedefi korur. Yeni aktarımda açık olan tek doğrulanmış hesabı önerir. Claude kapalıysa son kullanılan hesap önerilir. Birden fazla olası hedef varsa hesabı kendin seç. Eşleştirme tek başına sohbet göndermez.

**Diğer hesaplar** için alıcı bilgisayardaki yerel otomatik eşitlemeyi aç. Claude Desktop ve Code tamamen kapalıyken Switcher ilk hesaba gelen sohbetleri yerel eşitlemeye dahil diğer doğrulanmış hesaplara da aktarır. Alıcıda Switcher açık kalsın. Hesap listesinde son yanıtların eşleştiğini gördüğünde Claude’u yeniden aç. Bilgisayarlar arası seçim hangi sohbetlerin ağdan geçtiğini belirler. Yerel eşitleme doğrulanmış profillerin Code geçmişini kapsar.

**Sonradan sohbet eklemek için** aynı ekranda yeni kutuları işaretle ve **Aktarım ayarlarını kaydet** düğmesine bas. Eski sürümde tüm proje paylaşılmışsa önce **Seçimi temizle** ile başlayıp paylaşmak istediğin sohbetleri seç. **Proje aktarımını durdur** gelecekteki paylaşımları kapatır. Daha önce indirilmiş paketler ve sohbetler alıcıda kalır. Elle gönderim ve çift yönlü proje eşitlemesi ayrı çalışır.

Bu mod seçilen sohbetlerdeki kayıtlı ve yeni yanıtları kaynaktan alıcıya taşır. Kaynak kod dosyalarını taşımaz. Aynı adlı yeni projelerin klasörlerine (2), (3) gibi numaralar eklenir. **Yalnızca eşleştir** veri paylaşımını başlatmaz. Hesap veya kuruluş belirlenemiyorsa Claude’u doğru hesapla yeniden aç. Tek seferlik dosya aktarımında **İçe aktar → Yerel klasör seç…** seçeneği de boş hesapla çalışır.

### Eşleştirme ve tek proje için çift yönlü eşitleme

1. Yakındaki cihazı listeden seçip o ekrandaki **altı haneli kodu** gir. Kodu bir tarafta girmen yeterli. Oturum on dakika sürer, beş yanlış denemeden sonra yeni bir eşleştirme başlat.
2. **Telefonla eşleştirme** için ilk bilgisayarın QR kodunu telefonun kamerasıyla tara. Açılan yerel sayfada **İkinci QR’ı çek** düğmesiyle diğer ekranın QR kodunu fotoğrafla. İlk bilgisayarda **Eşleştirme isteği gönder** düğmesine bas. Telefonda yalnızca kodun fotoğrafı işlenmek üzere ilk bilgisayara gönderilir. Bilgisayarlarda kamera gerekmez.
3. Cihaz kimliklerini karşılaştır. Eşleşiyorsa alıcıda **Bu cihaza güven** düğmesine bas. Güvenilir cihazlar ve bağlantı durumu bu ekranda görünür. Tekrar kod girmen gerekmez.
4. Her iki tarafta da bu cihaza açmak istediğin yerel hesap ve projeyi seç. Çift yönlü modda her bilgisayarda bir proje seçilir. **Bu projedeki tüm sohbetleri çift yönlü eşitle** kutusunu iki tarafta da işaretleyip **Paylaşımı kaydet** düğmesine bas. Daha önce kaydedilmiş sohbetler de aktarılır. Tek seferlik gönderim için otomatik eşitlemeyi kapalı tut ve **Seçili sohbetleri gönder** düğmesini kullan.
5. Switcher açıkken yaklaşık dakikada bir yeni kayıtlı yanıtlar kontrol edilir. Alıcıda Claude açıksa gelen ilk şifreli paket bekler. Claude Desktop ve Code kapanınca içe aktarılır. Sonraki paketler için iki cihaz da erişilebilir olmalı. Silme işlemleri, bekleyen mesajlar, oturumlar ve proje dosyaları eşitlenmez.

#### Geçmiş karşılaştırması ve yerel kopyalar · 0.19.0

Her iki cihazı güncelle. **Code → Ortak sohbet arşivi → Cihazlar ve eşitleme** bölümünde çift yönlü paylaşımı iki uçta da aynı projenin yerel karşılığı için aç. Bu seçim projedeki mevcut ve gelecekteki tüm sohbetleri kapsar. Yalnızca seçili sohbetler için tek yönlü aktarımı kullan. Eşleştirme tek başına paylaşımı açmaz.

Switcher bağlantı geri geldiğinde yeniden dener. Mac’te başlayıp Windows’ta devam ettiğin sohbet Mac’e döndüğünde kayıtlı mesaj zinciri eşleşiyorsa aynı konuşma ilerler. İki taraf bağımsız devam ettiyse iki geçmiş de korunur. İçe aktarma için alıcıda Claude Desktop ve Code’u kapat.

- **Mesajları karşılaştır** düğmesi o andaki kayıtlı kullanıcı ve asistan mesajlarını karşılaştırır. Çift yönlü paylaşımda her cihazın eksik sayısını, tek yönlü aktarımda alıcıdaki eksik sayıyı gösterir. Karşılaştırma için mesaj metni yerine kimlik özetleri kullanılır. Arşivlenmiş sohbetler sayılmaz. Açık araç çağrıları ve Claude arayüzündeki baloncuk sayısı bu sayımla birebir örtüşmeyebilir. Son karşılaştırmanın saatini kontrol et ve gerekirse tekrar çalıştır.
- **Yerel kopyaları incele → Bu bilgisayarı tara** ile her hesap ve proje kendi içinde taranır. Ortak geçmişin bir kopyası veya eksiksiz eski sürümü varsa korunacak ve arşivlenecek kayıtları incele. Claude’u kapat ve yalnızca istediğin kopyayı arşivle. Sohbet dosyası korunur. Önceki oturum kaydı kullanıcı klasöründeki `.multi-claude-switcher/pc-transfer/archived-copy-*` altına yedeklenir. Bekleyen girdi veya farklı bir devam varsa kayıt atlanır.

**Gizlilik ve ağ** · Özellik varsayılan olarak kapalıdır. Yalnızca güvendiğin ağlarda aç. Bulma işlemi UDP 41717, cihaz bağlantısı TCP 41718 kullanır. Eşleştirme sırasında cihaz adı ve kimliği görünür. Telefon sayfası geçici bir yerel HTTP adresidir. QR kodlarını paylaşma. Cihazlar birbirlerinin anahtarlarını TLS üzerinden doğrular. Otomatik paketler alıcının age anahtarına şifrelenir. Yerel cihaz ayarlarını ve özel anahtarlarını içeren `.multi-claude-switcher/devices` klasörünü paylaşma. Eşitlemeyi durdurmak için kutuyu kaldırıp kaydet. **Cihazı unut** bağlantıyı ve bekleyen otomatik paketi kaldırır. Önceden içe aktarılmış sohbetler korunur. Ağ adresin değişirse cihazları kapatıp yeni adresle aç. Misafir ağı veya güvenlik duvarı bağlantıyı engelliyorsa şifreli dosya aktarımını kullan.

## Tek seferlik sohbet aktarımı

**Code → Ortak sohbet arşivi** ekranını aç. Alıcıda hedef proje yoksa **Yerel klasör seç…** düğmesini kullan.

- **Dışa aktar** ile bir projeden istediğin sohbetleri seç, en az 12 karakterli bir parola belirle ve şifreli `.age` dosyasının konumunu seç. Claude açık kalabilir. Ortak sohbetler bir kez listelenir. Son kayıtlı yanıtları farklı olan sürümler ayrı görünür.
- Aynı güvenilir yerel ağda doğrudan göndermek için alıcıda **Teslim al** bölümünde paylaşılacak hesap ve projeleri seçip kod oluştur. Bu kod cihaz adı ve seçilen hedefleri gösterir. On dakika içinde bir dosya gönderilebilir. QR kodunu veya ekran görüntüsünü başkalarıyla paylaşma.
- Göndericide **PC’ye gönder** bölümünde QR kodu kamerayla tara, görsel seç veya kodu yapıştır. Kamera görüntüleri bu cihazda işlenir ve kaydedilmez. Nokta, kod oluşturulurken açık olan hesabı gösterir. Hedefi ve sohbetleri seç, şifreleyip gönder. Parolayı ayrı ilet.
- Alıcıda **Gelen dosyayı kontrol et** düğmesini kullan. Dosya kullanıcı klasöründe `.multi-claude-switcher/inbox` altına kaydedilir. İçe aktarmadan önce alıcıda Claude Desktop ve Code’u kapat.

Tek seferlik aktarımı elle başlatırsın. Hesap oturumları, proje dosyaları, bekleyen mesajlar ve henüz tamamlanmamış yanıtlar pakete girmez. Kayıtlı mesajlar hassas veri ve araç çıktıları içerebilir.

## Gizlilik ve gönderim

Eşitleme açıkken sohbetler, araç çıktıları ve bekleyen mesajlar diğer doğrulanmış profillere aktarılabilir. Hesap geçişinde Claude doğrulanmış bir kesinti için devam isteği ve sıradaki mesajları gönderebilir. Bu işlem hedef hesabın kullanım hakkını tüketebilir. Mac’te bu işlev için Erişilebilirlik izni gerekir. Gönderimden emin değilsen hedef sohbeti kontrol et. Gizli projeler için eşitlemeyi kapalı tut.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` ve macOS’ta `shasum -a 256 dosya.zip` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama Anthropic ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.
