# Yankı - iPhone uygulaması

Bu klasör, Yankı oyununu Mac olmadan App Store'a göndermek için hazırlandı.
Codemagic bulutta Mac kullanarak oyunu derler, imzalar ve TestFlight'a yükler.

## İçindekiler
- `www/index.html` : oyunun kendisi (internetsiz çalışır)
- `assets/` : uygulama ikonu (1024x1024) ve açılış ekranı
- `capacitor.config.json` : uygulama adı ve kimliği (com.furkankamaci.yanki)
- `codemagic.yaml` : bulutta derleme ve App Store Connect'e yükleme ayarı

## Kısa sıra
1. Apple Developer üyeliği onaylansın.
2. developer.apple.com > Identifiers: `com.furkankamaci.yanki` kimliğini oluştur.
3. App Store Connect > Apps > + > New App: ad "Yankı", Bundle ID yukarıdaki, SKU "yanki001".
4. App Store Connect > Users and Access > Integrations > App Store Connect API: "App Manager" yetkili anahtar oluştur, .p8 dosyasını indir; Issuer ID ve Key ID'yi not al.
5. GitHub'da yeni (gizli) bir depo aç, bu klasördeki her şeyi yükle.
6. codemagic.io'ya GitHub ile gir, depoyu ekle.
7. Codemagic > Team integrations > Developer Portal > Manage keys: anahtarı "Yanki" adıyla ekle.
8. `codemagic.yaml` içindeki `APP_STORE_APPLE_ID` değerini App Store Connect'teki Apple ID (rakamlar) ile değiştir.
9. Codemagic'te "Start new build" > `yanki-ios` iş akışı.
10. Bitince TestFlight'tan iPhone'unda dene, sonra App Store Connect'te mağaza bilgilerini doldurup incelemeye gönder.
