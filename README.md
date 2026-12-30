# Son Sinyal – Android APK build

Bu depo, `app/src/main/assets/index.html` içindeki HTML5 oyunu Android WebView uygulamasında çalıştırır.

## GitHub üzerinden APK üretme

1. Bu klasörün içeriğini GitHub deposunun kök dizinine yükleyin.
2. Varsayılan dalın `main` olduğundan emin olun.
3. GitHub deposunda **Actions** sekmesini açın.
4. **Build Son Sinyal APK** iş akışını seçin.
5. **Run workflow** ile elle başlatın veya `main` dalına push yapın.
6. İşlem tamamlanınca çalıştırmanın altındaki **Artifacts** bölümünden `Son-Sinyal-debug-apk` dosyasını indirin.
7. ZIP'i açıp `app-debug.apk` dosyasını Android telefona kurun.

## Oyunu güncelleme

Yeni HTML sürümünü `app/src/main/assets/index.html` dosyasının üzerine yazın ve `main` dalına gönderin. GitHub Actions yeni APK'yı otomatik oluşturur.

## Teknik notlar

- Paket: `com.sonsinyal.game`
- Minimum Android: 6.0 (API 23)
- Derleme: JDK 17, Gradle 8.9, Android Gradle Plugin 8.7.3
- Bu iş akışı test amaçlı imzasız debug APK üretir. Play Store/yayın dağıtımı için ayrıca imzalı release yapılandırması gerekir.
- Oyun dosyasında Three.js ve yazı tipi CDN üzerinden yüklendiğinden ilk açılışta internet bağlantısı gerekir.
