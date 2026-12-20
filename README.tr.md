# Multi-Claude Switcher

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Sürümler](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/releases) · [Hata bildir veya özellik öner](https://github.com/kaanduzbastilar/multi-claude-switcher-releases/issues/new/choose)

Windows ve macOS’ta Claude Desktop hesaplarını ayrı profillerde yönet. İzin verdiğin profiller arasında yerel Code sohbetlerini eşitle.

**Dağıtım** · İlk genel sürüm hazırlık aşamasında. İndirmeler açıldığında bildirim almak için **Watch → Custom → Releases** seçeneğini işaretle.

<img src="assets/profiles.png" width="396" alt="Örnek hesaplarla uygulama ekranı" />

## Kurulum

Önce [Claude Desktop](https://claude.com/download) uygulamasını kur ve hesabına giriş yap.

| Sistem | Sürümler sayfasında seçilecek dosya |
|---|---|
| Windows x64 | `_windows_setup.exe` kurulum dosyasını çalıştır. WebView2 gerekir. |
| macOS · Apple Silicon ve Intel | `_macos.zip` dosyasını aç ve uygulamayı Uygulamalar klasörüne taşı. |

## Hesaplar ve Code eşitlemesi

1. Sistem tepsisinden veya menü çubuğundan Switcher’ı aç. **Ayarlar → Dil** ile Türkçeyi seç.
2. **Başka hesap ekle** ile giriş yap. Hesap geçişi öncesi çalışmanı kaydet. Switcher, Claude’u kapatıp seçtiğin profille açar.
3. Yalnızca aynı proje verilerini paylaşmaya yetkili hesapları doğrula ve istersen **Otomatik eşitleme** seçeneğini aç. Eşitleme aynı bilgisayardaki yerel Code geçmişini kapsar. Chat ve Cowork kapsam dışıdır.

## Gizlilik ve gönderim

Eşitleme açıkken sohbetler, araç çıktıları ve bekleyen mesajlar diğer doğrulanmış profillere aktarılabilir. Hesap geçişinde Claude doğrulanmış bir kesinti için devam isteği ve sıradaki mesajları gönderebilir. Bu işlem hedef hesabın kullanım hakkını tüketebilir. Mac’te bu işlev için Erişilebilirlik izni gerekir. Gönderimden emin değilsen hedef sohbeti kontrol et. Gizli projeler için eşitlemeyi kapalı tut.

## Paketi kontrol et

İndirdiğin paketin SHA-256 değerini sürümdeki `SHA256SUMS.txt` ile karşılaştır. Windows’ta `Get-FileHash .\dosya.zip -Algorithm SHA256` ve macOS’ta `shasum -a 256 dosya.zip` komutunda örnek adı indirdiğin dosyayla değiştir.

Bu bağımsız uygulama Anthropic ürünü değildir. Depo dağıtım ve destek içindir. Sorun bildirirken hesap bilgisi, sohbet içeriği veya ham günlük paylaşma.
