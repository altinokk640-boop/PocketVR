# Windows 11 üzerinden IPA

Kendi Mac'iniz gerekmez. GitHub Actions derlemeyi buluttaki macOS makinesinde yapar. GitHub hesabı gerekir. Özel depolarda macOS çalışma dakikaları ücretli olabilir. İş akışını başlatmadan önce GitHub kullanım ve harcama sınırlarını kontrol edin.

## 1. Projeyi GitHub'a yükleyin

ZIP'i açın. Git ve GitHub CLI (gh) kurun.
https://git-scm.com/download/win
https://cli.github.com/

PocketVR klasöründe PowerShell açıp aşağıdaki komutları sırayla çalıştırın.

    git init
    git add .
    git commit -m "PocketVR source"
    gh auth login
    gh repo create pocketvr --private --source . --remote origin --push

Git kimliği hatası alırsanız git config user.name ve git config user.email ile kendi bilgilerinizi ayarlayıp commit komutunu yeniden çalıştırın. GitHub hesabınızda aynı adlı depo varsa başka bir ad seçin.

## 2. IPA'yı indirin

GitHub'da depoyu açın. Actions > Build PocketVR IPA > Run workflow düğmesine basın. İşlem başarıyla bitince çalıştırma sayfasındaki Artifacts bölümünden PocketVR-unsigned dosyasını indirin. İndirilen ZIP'i açın. İçinde PocketVR-unsigned.ipa bulunur.

## 3. iPhone'a yükleyin

Windows için Sideloadly'yi yalnızca https://sideloadly.io/ adresinden edinin. Windows için gerekli Apple bileşenleri konusunda sitenin güncel yönergelerini izleyin. iPhone'u USB ile bağlayın, güven sorusunu onaylayın. Sideloadly'de IPA'yı seçin, kendi Apple hesabınızla imzalayıp Start düğmesine basın. Hesap parolanızı veya doğrulama kodunuzu GitHub'a yüklemeyin ve kimseyle paylaşmayın.

iPhone ayarlarında istenirse Gizlilik ve Güvenlik > Geliştirici Modu'nu açıp yeniden başlatın. Gerekirse Genel > VPN ve Aygıt Yönetimi altında geliştiriciye güvenin. Ücretsiz hesapta imza genellikle 7 gün geçerlidir. Süre dolunca yeniden imzalayın.

## 4. Kullanım

Web tarayıcı telefonda çalışacak şekilde tasarlandı. Windows ekranını görmek için Windows/README yerine ana README.md içindeki Windows 11 ekranı bölümünü izleyin. Ekran paylaşımı sırasında PC açık olmalıdır.

Bu bulut derlemesi henüz doğrulanmadı. Derleme başarısız olursa Actions sayfasındaki hata metnini paylaşın. IPA imzasız üretilir ve yüklemeden önce imzalanmalıdır.
