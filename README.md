# PocketVR

iPhone 13 ve VR BOX için deneysel kaynak proje. iPhone arka kamerasıyla ARKit dünya takibi ve Vision el pozu algılama kullanır. Windows yardımcı uygulaması ekranı yerel ağ üzerinden JPEG kareleriyle aktarır.

## iPhone kurulumu

1. Mac üzerinde güncel Xcode ile PocketVR.xcodeproj dosyasını açın.
2. PocketVR hedefinde Signing & Capabilities bölümünden Apple hesabınızın Team alanını seçin. Bundle Identifier değerini benzersiz bir değerle değiştirin.
3. iPhone'u bağlayın, gerekirse cihazda Developer Mode'u açın. Xcode üzerinden cihazı seçip Run düğmesine basın.
4. IPA için Any iOS Device seçip Product > Archive işlemini yapın. Organizer üzerinden uygun dağıtım yöntemiyle imzalı uygulamayı dışa aktarın. Kurulabilecek cihazlar seçilen imzalama yöntemine ve provisioning profiline bağlıdır.

Windows üzerinde Xcode ile derleme ve Apple imzalama yapılamaz. Bu pakette derlenmiş IPA bulunmuyor.

## Windows 11 ekranı

Python 3 kurulu olmalı. Windows klasöründe PowerShell açıp şu komutu çalıştırın.

    powershell -ExecutionPolicy Bypass -File .\start.ps1

İlk çalıştırmada bağımlılıklar internetten indirilir. Windows güvenlik duvarı sorarsa yalnızca güvendiğiniz özel ağ için erişime izin verin. Ekrana yazılan anahtarı uygulamaya girin. PC'nin yerel IPv4 adresini ipconfig ile öğrenip uygulamada örneğin http://192.168.1.10:8765 biçiminde yazın. Telefon ve PC aynı yerel ağda olmalı. Sunucuyu Ctrl+C ile durdurun.

Sunucu seçenekleri için sanal ortamın Python'u ile server.py --help çalıştırılabilir. Varsayılan ekran 1, hız 12 kare/saniyedir. Yerel HTTP trafiği şifrelenmez. Sunucuyu yalnızca güvendiğiniz ağda kullanın ve internete port yönlendirmesi yapmayın. Anahtar her başlatmada yenilenir.

## Kullanım ve sınırlar

Telefonu yatay tutun. Web adresini veya PC bilgilerini girip açın. Kameraya izin verin. VR BOX içine yerleştirirken arka kameranın ve görüş alanının açık kaldığını kontrol edin. Ortala düğmesi başlangıç pozunu sıfırlar. Başınızı hareket ettirerek sayfayı yönlendirin. Kameranın gördüğü elinizde başparmak ile işaret parmağını birleştirmek merkezdeki web öğesine tıklar.

Bu bir prototiptir. Stereo görüntü iki ayrı web görünümüyle oluşturulur. Lens distorsiyonu düzeltmesi ve göz bebeği mesafesi kalibrasyonu yoktur. Web sayfalarının dinamik içerikleri iki gözde farklılaşabilir. Baş hareketleri yaklaşık ekran dönüşümlerine uygulanır ve tam bir 3D sahne oluşturulmaz. El takibi ışığa, kameranın görüşüne ve headset açıklığına bağlıdır. VR içinde kaydırma ve metin girişi için özel el hareketleri henüz yoktur. PC aktarımı yalnızca görüntüdür, bilgisayarın fare ve klavyesini kontrol etmez.

Apple cihazında derleme ve çalışma testi yapılmadı. Uzun kullanımda cihaz ısınabilir. Rahatsızlık veya baş dönmesi hissederseniz kullanımı durdurun.
