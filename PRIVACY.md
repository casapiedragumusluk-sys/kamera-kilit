# Privacy Policy — Kamera Kilidi

**English** · [Türkçe](#gizlilik-politikası--kamera-kilidi)

Last updated: 22 December 2026

Kamera Kilidi is a camera-based PC guard for Windows. This policy explains what the app does with data. It applies to the Microsoft Store version and to the version downloaded from GitHub.

## Summary

- Everything the app records stays **on your computer**. The app sends the developer nothing: no account, no analytics, no ads, no tracking.
- Data leaves your computer only if **you** connect Telegram. Then security alerts go to **your own** Telegram chat.

## What the app processes and stores

| Data | Why | Where |
|---|---|---|
| Camera images | To recognize the registered users and detect other faces while protection is on. Processed in memory on your computer; no image is sent anywhere for recognition. | Not stored, except the items below |
| Microphone sound (optional, asked first) | To add sound to the 10-second video of a security event. The microphone is on only while that video is being recorded. | In the video, on your computer |
| Registered face photos | The faces the app recognizes as authorized | On your computer, encrypted with Windows DPAPI (readable only by your Windows account) |
| Security events | When someone else uses the computer: a photo, a 10-second video (with sound if you allowed the microphone), the time and the reason | On your computer, in a folder the app protects against deletion |
| App password | To unlock the app and the lock screen | Only a salted PBKDF2 hash, on your computer |
| Settings and logs | Your preferences and a technical log | On your computer |
| Telegram bot token and chat ID (optional) | To send you alerts | On your computer |
| License code (full version) | To unlock the full version and show whose license it is. It contains the buyer's name, e-mail address, purchase date and order number. The app checks it offline. | On your computer, in the settings file |

The Microsoft Store version keeps these files in the app's own storage folder. Windows deletes them when you uninstall the app. The GitHub version keeps them in `%LOCALAPPDATA%\KameraKilidi`; its uninstaller asks whether to delete them. You can also delete photos and events in the app at any time.

## Data sent to others

- **Telegram (optional, off by default):** If you enter your own bot token and chat ID, the app sends security alerts to that chat through the Telegram Bot API. An alert can include the photo and the 10-second video (with sound if you allowed the microphone) of the person at your computer, and the time. The app also sends your test messages, and the one-time verification codes it uses when you reset your password. Telegram's own privacy policy applies to these messages. Remove the token in Settings to stop them.
- **Update check (GitHub version only):** The GitHub version asks GitHub's public API (api.github.com) whether a new version exists. It sends no personal data; GitHub sees an ordinary web request. The Microsoft Store version does not do this; the Store updates it.

The app does not sell, share or send data to the developer or anyone else.

## Buying the full version

The payment is processed by Shopier under its own privacy policy; the developer never sees your card details. From the order, the developer receives your name, e-mail address and order details, and uses them only to create your license code, e-mail it to you (sent with Gmail) and keep the sales records the law requires.

## People recorded by the app

The app takes photos and videos of people who use your computer while protection is on, and they may not be you. If you allow the microphone, the video also records what is said near the computer; recording conversations without consent is a crime in some countries. You can turn sound off in Settings. You are responsible for using it in line with the laws where you live (for example GDPR or the Turkish KVKK). Depending on where you are, this may include telling people who might use the computer that a camera guard is active.

## Children

The app is not directed at children and collects no data from them knowingly.

## Changes

Changes to this policy are published in this file, with a new date at the top.

## Contact

Open an issue at https://github.com/casapiedragumusluk-sys/kamera-kilit/issues

---

# Gizlilik Politikası — Kamera Kilidi

[English](#privacy-policy--kamera-kilidi) · **Türkçe**

Son güncelleme: 22 Aralık 2026

Kamera Kilidi, Windows için kamerayla çalışan bir bilgisayar koruma uygulamasıdır. Bu politika, uygulamanın verilerle ne yaptığını açıklar. Microsoft Store sürümü ve GitHub'dan indirilen sürüm için geçerlidir.

## Özet

- Uygulamanın kaydettiği her şey **bilgisayarınızda** kalır. Uygulama geliştiriciye hiçbir veri göndermez: hesap, analiz, reklam ya da izleme yoktur.
- Veri bilgisayarınızdan yalnız **siz** Telegram'ı bağlarsanız çıkar. O durumda güvenlik bildirimleri **kendi** Telegram sohbetinize gider.

## Uygulamanın işlediği ve sakladığı veriler

| Veri | Amaç | Yer |
|---|---|---|
| Kamera görüntüsü | Koruma açıkken kayıtlı kullanıcıları tanımak ve başka yüzleri fark etmek. Bilgisayarınızın belleğinde işlenir; tanıma için hiçbir yere gönderilmez. | Aşağıdakiler dışında saklanmaz |
| Mikrofon sesi (isteğe bağlı, önce sorulur) | Güvenlik olayının 10 saniyelik videosuna ses eklemek. Mikrofon yalnız bu video çekilirken açılır. | Videonun içinde, bilgisayarınızda |
| Kayıtlı yüz fotoğrafları | Uygulamanın yetkili saydığı yüzler | Bilgisayarınızda, Windows DPAPI ile şifreli (yalnız Windows hesabınız okuyabilir) |
| Güvenlik olayları | Bilgisayarı başkası kullandığında: fotoğraf, 10 saniyelik video (mikrofona izin verdiyseniz sesli), zaman ve neden | Bilgisayarınızda, uygulamanın silinmeye karşı koruduğu klasörde |
| Uygulama şifresi | Uygulamayı ve kilit ekranını açmak | Yalnız tuzlanmış PBKDF2 özeti, bilgisayarınızda |
| Ayarlar ve kayıt dosyası | Tercihleriniz ve teknik kayıt | Bilgisayarınızda |
| Telegram bot anahtarı ve sohbet kimliği (isteğe bağlı) | Size bildirim göndermek | Bilgisayarınızda |
| Lisans kodu (tam sürüm) | Tam sürümü açmak ve lisansın kime ait olduğunu göstermek. Alıcının adını, e-posta adresini, satın alma tarihini ve sipariş numarasını içerir. Uygulama kodu internete bağlanmadan doğrular. | Bilgisayarınızda, ayar dosyasında |

Microsoft Store sürümü bu dosyaları uygulamanın kendi depolama klasöründe tutar; uygulamayı kaldırdığınızda Windows bunları siler. GitHub sürümü `%LOCALAPPDATA%\KameraKilidi` klasöründe tutar; kaldırıcısı silinip silinmeyeceğini sorar. Fotoğrafları ve olayları istediğiniz zaman uygulama içinden de silebilirsiniz.

## Başkalarına gönderilen veriler

- **Telegram (isteğe bağlı, başlangıçta kapalı):** Kendi bot anahtarınızı ve sohbet kimliğinizi girerseniz uygulama güvenlik bildirimlerini Telegram Bot API üzerinden o sohbete gönderir. Bildirimde bilgisayarınızın başındaki kişinin fotoğrafı, 10 saniyelik videosu (mikrofona izin verdiyseniz sesli) ve zaman bulunabilir. Uygulama ayrıca test mesajlarınızı ve şifrenizi yenilerken kullandığı tek kullanımlık doğrulama kodlarını gönderir. Bu mesajlara Telegram'ın kendi gizlilik politikası uygulanır. Göndermeyi durdurmak için anahtarı Ayarlar'dan kaldırın.
- **Güncelleme denetimi (yalnız GitHub sürümü):** GitHub sürümü yeni sürüm olup olmadığını GitHub'ın herkese açık API'sine (api.github.com) sorar. Kişisel veri göndermez; GitHub sıradan bir web isteği görür. Microsoft Store sürümü bunu yapmaz; onu Store günceller.

Uygulama verileri satmaz, geliştiriciyle ya da başka biriyle paylaşmaz.

## Tam sürümü satın alma

Ödemeyi Shopier kendi gizlilik politikasıyla alır; geliştirici kart bilgilerinizi hiç görmez. Geliştirici siparişten adınızı, e-posta adresinizi ve sipariş bilgilerini alır; bunları yalnız lisans kodunuzu üretmek, e-postanıza göndermek (Gmail ile) ve yasanın istediği satış kayıtlarını tutmak için kullanır.

## Uygulamanın kaydettiği kişiler

Uygulama, koruma açıkken bilgisayarınızı kullanan kişilerin fotoğrafını ve videosunu çeker; bu kişiler siz olmayabilirsiniz. Mikrofona izin verirseniz video, bilgisayarın yakınında konuşulanları da kaydeder; konuşmaları izinsiz kaydetmek bazı ülkelerde suçtur. Sesi Ayarlar'dan kapatabilirsiniz. Uygulamayı yaşadığınız yerin yasalarına (örneğin KVKK ya da GDPR) uygun kullanmak sizin sorumluluğunuzdadır. Bulunduğunuz yere göre bu, bilgisayarı kullanabilecek kişilere kamera korumasının açık olduğunu bildirmeyi de kapsayabilir.

## Çocuklar

Uygulama çocuklara yönelik değildir ve bilerek çocuklardan veri toplamaz.

## Değişiklikler

Bu politikadaki değişiklikler bu dosyada, en üstteki tarih güncellenerek yayımlanır.

## İletişim

https://github.com/casapiedragumusluk-sys/kamera-kilit/issues adresinden konu (issue) açın.
