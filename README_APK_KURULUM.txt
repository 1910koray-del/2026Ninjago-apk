NinjaGo Fanatic ArsEmR — Android APK Kurulum Rehberi
================================================

Bu ZIP dosyası, oyunun Android dokunmatik kontrollü tam sürümünü ve Android Studio / Gradle APK projesini içerir.

YÖNTEM 1: Android Studio ile APK Oluşturma (Bilgisayarınızda)
1. Bu ZIP dosyasını bir klasöre çıkartın.
2. Android Studio'yu açın ve "Open" diyerek bu klasörü seçin.
3. Gradle senkronizasyonu tamamlandıktan sonra üst menüden:
   Build > Build Bundle(s) / APK(s) > Build APK(s)
   seçeneğine tıklayın.
4. Oluşan "app-debug.apk" dosyasını Android telefonunuza gönderip kurun.

YÖNTEM 2: Bilgisayara Android Studio Kurmadan Bulutta APK Alma (GitHub Actions)
1. GitHub'da yeni bir repository (depo) oluşturun ve bu klasördeki tüm dosyaları yükleyin.
2. GitHub'da "Actions" sekmesine girin.
3. "Build Android APK" iş akışı otomatik çalışacak ve yaklaşık 2 dakika içinde "NinjaGo-Fanatic-ArsEmR-debug-apk" adıyla indirilebilir APK dosyasını üretecektir.

YÖNTEM 3: Anında Android'e Kurulum (WebAPK)
Oyunun web sürümünü Android Chrome ile açıp "Android'e Yükle (WebAPK)" butonuna tıkladığınızda telefonunuz uygulamayı doğrudan ana ekrana tam ekran Android uygulaması olarak kurar.
