# Multi-Claude Switcher

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Windows ve macOS’ta Claude Desktop hesaplarını ayrı profillerde yönet. İzin verdiğin profiller arasında yerel Code sohbetlerini eşitle.

**[Son sürümü indir](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/latest)** · [Windows x64 kurucu · 0.16.0](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.16.0/Multi-Claude-Switcher_0.16.0_windows_setup.exe) · [macOS Intel ve Apple Silicon · 0.16.0](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases/download/v0.16.0/Multi-Claude-Switcher_0.16.0_macos.zip)

<img src="assets/profiles.png" width="396" alt="Örnek hesaplarla uygulama ekranı" />

## Kurulum

Önce [Claude Desktop](https://claude.com/download) uygulamasını kur ve hesabına giriş yap.

| Sistem | Sürümler sayfasında seçilecek dosya |
|---|---|
| Windows x64 | `_windows_setup.exe` kurulum dosyasını çalıştır. WebView2 gerekir. |
| macOS · Apple Silicon ve Intel | `_macos.zip` dosyasını aç ve uygulamayı Uygulamalar klasörüne taşı. |

Windows kurucusu imzasızdır. Mac uygulaması ad hoc imzalıdır ve Apple noter onayı yoktur.

## Güncellemeler

0.16.0’dan itibaren GitHub hesabı gerekmez. Windows açılışta ve altı saatte bir yeni sürüm arar, doğruladıktan sonra otomatik yükler. Mac aynı aralıklarla denetler ve bildirim gösterir. Her iki sistemde de yeni sürümü hemen yüklemek için **Ayarlar → Güncellemeleri denetle** seçeneğini kullan. Mac’te uygulamanın bulunduğu klasöre yazma izni gerekir.

Eski özel Windows sürümünde güncelleme düğmesi için GitHub CLI üzerinden özel depoya erişim gerekir. Erişimin yoksa ilk geçişte kurucuyu mevcut sürümün üzerine çalıştır. Mac’te ilk geçiş için Switcher’dan çıkıp eski uygulamanın yerine yenisini koy.

## Hesaplar ve Code eşitlemesi

1. Sistem tepsisinden veya menü çubuğundan Switcher’ı aç. **Ayarlar → Dil** ile Türkçeyi seç.
2. **Başka hesap ekle** ile giriş yap. Hesap geçişi öncesi çalışmanı kaydet. Switcher, Claude’u kapatıp seçtiğin profille açar.
3. Yalnızca aynı proje verilerini paylaşmaya yetkili hesapları doğrula ve istersen **Otomatik eşitleme** seçeneğini aç. Eşitleme aynı bilgisayardaki yerel Code geçmişini kapsar. Chat ve Cowork kapsam dışıdır.

## Code sohbetlerini başka bilgisayara taşıma · 0.16.0

Windows kurulumunda Türkçe veya İngilizce seçebilirsin. Her iki cihazda da projeyi Code’da açıp bir yanıt al ve Switcher’da profili doğrula. **Code → Ortak sohbet arşivi** ekranını aç.

- **Dışa aktar** ile bir projeden istediğin sohbetleri seç, en az 12 karakterli bir parola belirle ve şifreli `.age` dosyasının konumunu seç. Claude açık kalabilir. Ortak sohbetler bir kez listelenir. Son kayıtlı yanıtları farklı olan sürümler ayrı görünür.
- Aynı güvenilir yerel ağda doğrudan göndermek için alıcıda **Teslim al** bölümünde paylaşılacak hesap ve projeleri seçip kod oluştur. Bu kod cihaz adı ve seçilen hedefleri gösterir. On dakika içinde bir dosya gönderilebilir. QR kodunu veya ekran görüntüsünü başkalarıyla paylaşma.
- Göndericide **PC’ye gönder** bölümünde QR kodu kamerayla tara, görsel seç veya kodu yapıştır. Kamera görüntüleri bu cihazda işlenir ve kaydedilmez. Nokta, kod oluşturulurken açık olan hesabı gösterir. Hedefi ve sohbetleri seç, şifreleyip gönder. Parolayı ayrı ilet.
- Alıcıda **Gelen dosyayı kontrol et** düğmesini kullan. Dosya kullanıcı klasöründe `.multi-claude-switcher/inbox` altına kaydedilir. İçe aktarmadan önce alıcıda Claude Desktop ve Code’u kapat.

Bu aktarım her seferinde senin seçiminle başlar. Hesap oturumları, proje dosyaları, bekleyen mesajlar ve henüz tamamlanmamış yanıtlar pakete girmez. Kayıtlı mesajlar hassas veri ve araç çıktıları içerebilir.

## Gizlilik ve gönderim

Eşitleme açıkken sohbetler, araç çıktıları ve bekleyen mesajlar diğer doğrulanmış profillere aktarılabilir. Hesap geçişinde Claude doğrulanmış bir kesinti için devam isteği ve sıradaki mesajları gönderebilir. Bu işlem hedef hesabın kullanım hakkını tüketebilir. Mac’te bu işlev için Erişilebilirlik izni gerekir. Gönderimden emin değilsen hedef sohbeti kontrol et. Gizli projeler için eşitlemeyi kapalı tut.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` ve macOS’ta `shasum -a 256 dosya.zip` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama Anthropic ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.
