# Genç Yıldızlar

Futbol akademisi yönetim uygulaması. Tek kaynak dosya: `app/src/main/assets/index.html`.

İki bağımsız grup: **Halı Saha** ve **Performans**. İkisinde de oyuncu kütüğü, ödemeler, muhasebe, saha ve salon performans testleri, grafikler, antrenman ve gelişim raporları, sakatlık ve sahaya dönüş, ders planı (Excel çıktısı). Yoklama yoktur. Tek kullanıcı adı ve şifreyle açılır; aynı bilgiler birden fazla telefonda kullanılabilir, cihazlar arası **Eşitle** ile dosyayla taşınır. Kayıtlar her telefonun kendi içinde tutulur.

## Android (APK)
`Genç Yıldızlar APK` iş akışı her `main` gönderiminde APK üretir; **Releases** bölümüne ve `apk` dalına koyar. Sabit imza GitHub Secrets'tan gelir: `GY_KEYSTORE_B64`, `GY_KEYSTORE_PASS`.

## iPhone (web uygulaması)
`Genç Yıldızlar iPhone web uygulaması` iş akışı `gh-pages` dalına yayınlar. Pages açık ve depo herkese açıksa adres: https://erenerdem19777-stack.github.io/gencyildizlar/ — Safari'de açıp Paylaş › Ana Ekrana Ekle.
