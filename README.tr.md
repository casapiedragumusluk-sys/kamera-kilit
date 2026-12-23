# Kamera Kilidi

**Türkçe** · [English](README.md)

Siz bilgisayarın başında değilken kamerayla bekleyen bir Windows koruması. Başka biri bilgisayarınızı kullanmaya
kalkarsa fotoğrafını ve 10 saniyelik videosunu çeker, ekranı yalnız sizin uygulama şifrenizle açılan bir kilit ekranıyla
kapatır. Windows kilidi (Win+L) kullanılmaz; kilit ekranı uygulamanın kendisidir.

> Uygulama Türkçe ve İngilizce kullanılabilir. İlk açılışta Windows'un diline göre açılır; **Ayarlar → Dil / Language**
> ile değiştirebilirsiniz.

**[⬇ Kurulum dosyasını indirin (Windows)](https://github.com/casapiedragumusluk-sys/kamera-kilit/releases/latest)**. Python gerekmez.

Ücretsiz sürüm bilgisayarınızı fotoğraf ve kilit ekranıyla korur. Video, Telegram bildirimi, alarm, otomatik koruma,
yüksek güvenlik modu ve birden çok kullanıcı **[tam sürümle](#tam-sürüm)** gelir.

## Ekran görüntüleri

![Kilit ekranı: YETKİSİZ ERİŞİM](docs/kilit-ekrani.png)
*Biri bilgisayarı kullanmaya kalkınca: canlı görüntü, kayıt fotoğrafı ve yalnız şifreyle açılan kilit ekranı.*

![Kamera sekmesi: koruma kamerası](docs/kamera.png)
*Koruma açıkken korumanın gördüğü. Kırmızı kutu yetkisiz, yeşil kutu yetkili kullanıcı.*

![Güvenlik olayları sekmesi](docs/yakalananlar.png)
*Güvenlik olayları: fotoğraf, tarih, neden, yanlış şifre sayısı ve 10 saniyelik video.*

![Kayıtlı yüzler sekmesi](docs/kayitli-yuzler.png)
*Kayıtlı yüzler: tanımada kullanılan 32 fotoğraf, şifre girilene kadar bulanık.*

![Ayarlar sekmesi](docs/ayarlar.png)
*Ayarlar: dil, kamera izni, yüksek güvenlik modu, alarm, otomatik koruma ve Telegram bildirimleri.*

Görsellerdeki kişiler çizimdir.

## Özellikler

- **Yüz tanıma:** OpenCV YuNet (yüz bulma) ve SFace (yüz tanıma). Rehberli kayıtla yüzünüzü 8 açıdan öğrenir.
- **İki kural:**
  - Kamerada tanınmayan bir yüz birkaç kare üst üste görünürse kilitler.
  - Siz kamerada görünmezken fiziksel klavye ya da fare kullanılırsa kilitler. Kamera kapatılsa ya da oda karanlık olsa da çalışır.
  - **Yüksek güvenlik modu** (tam sürüm, Ayarlar, isteğe bağlı): kamera sizi görse de her klavye/fare kullanımında şifre ister; fotoğrafla
    aldatmayı kapatır.
- **Olay kaydı:** Fotoğraf, 10 saniyelik video (mikrofona izin verirseniz sesli; tam sürüm) ve "YETKİSİZ ERİŞİM" kilit ekranı. Kilit ekranında canlı kamera görüntüsü ve kayıt fotoğrafı görünür.
- **Kilit ekranı:** Yalnız uygulama şifresiyle açılır. Şifre girilince koruma da kapanır.
- **Görev Yöneticisi:** Koruma açıkken kapalıdır (bir kerelik yönetici izniyle kurulur, aşağıda).
- **Bildirim alanı simgesi:**
  - Korumanın durumunu renkle gösterir.
  - **Ctrl+Alt+K** korumayı açar.
  - Bilgisayar boşta kalınca ve siz görünmüyorsanız korumayı otomatik açar (tam sürüm).
  - Koruma kapanınca koruma özetini gösterir.
- **Bildirim (tam sürüm):** İsteğe bağlı alarm sesi ve Telegram bildirimi (fotoğraf ve video telefonunuza gelir).
- **Kurcalamaya karşı:** Kurulu uygulamanın üzerine kurulum dosyası çalıştırılamaz; kaldırma, yüz / kullanıcı ekleme, kayıtlı
  yüz fotoğrafı ve güvenlik olayı silme, kamera iznini değiştirme uygulama şifresini ister;
  şifre dosyası silinirse yeni şifreyi yalnız kameranın tanıdığı yetkili kullanıcı belirleyebilir. Yüz fotoğrafları klasörü
  kilitlidir (Dosya Gezgini'nden eklenemez, silinemez) ve fotoğrafların listesi Windows'un kullanıcıya özel
  şifrelemesiyle korunan bir bütünlük kaydında tutulur: uygulama dışından eklenen ya da değiştirilen fotoğraf tanımada kullanılmaz.
  Güvenlik olayları klasöründen de kayıt yalnız uygulama içinden (şifreyle) silinir; koruma yeni kayıt ekleyebilir.
- **Birden çok kullanıcı (tam sürüm):** Bilgisayarı kullanabilecek başka biri **Kayıtlı yüzler → Kullanıcı ekle** ile adı ve kendi
  32 fotoğrafıyla eklenir; koruma onu da yetkili sayar, kilitlemez. Kayıtlı bir yüz ikinci kez eklenemez (kayıt
  başında yüz kayıtlılarla karşılaştırılır, benziyorsa durur). Eklenen kullanıcı **Kullanıcıyı sil** ile (şifreyle) çıkarılır.
- **Arayüz:** Türkçe ya da İngilizce, koyu tema. Sekmeler: Kamera (canlı önizleme), Kayıtlı yüzler, Güvenlik olayları, Ayarlar. İlk açılışta
  bir bilgi kartı karşılar (✕ ile kapanır, üstteki **ⓘ Bilgi** ile yeniden açılır).
- **Otomasyon:** Programların gönderdiği (enjekte) klavye/fare girişi sayılmaz ve kilit ekranında da geçer. Böylece bilgisayarda çalışan otomasyon araçları kilitliyken de işine devam eder.

## Kurulum

Gerekenler: Windows 10 / 11 (64 bit) ve bir web kamerası.

### Kolay kurulum (önerilen)

1. [Sürümler (Releases)](https://github.com/casapiedragumusluk-sys/kamera-kilit/releases/latest) sayfasından
   `KameraKilidi_Kurulum_<sürüm>.exe` dosyasını indirip çalıştırın.
   - Edge indirirken "yaygın olarak indirilen bir dosya değil" derse dosyanın yanındaki **⋯** menüsünden dosyayı
     tutmayı seçin.
   - Windows "Windows bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır**'a basın.
   - İki uyarı da dosya henüz dijital imzalı olmadığı ve az indirildiği için çıkar. Dosyanın GitHub'daki SHA-256
     özeti sürüm sayfasında yazar.
2. Sihirbazda sırayla:
   - Lisansı kabul edin.
   - Kurulacak klasörü seçin. Varsayılan klasör kendi kullanıcı klasörünüzdür; yönetici izni gerekmez.
   - İstediğiniz seçenekleri işaretleyin:
     - Masaüstüne kısayol koy.
     - Bilgisayar açılınca bildirim alanı simgesini başlat.
     - Koruma açıkken Görev Yöneticisi'ni kapat (bir kez yönetici izni ister).
3. Kurulum bitince Kamera Kilidi açılır:
   - Kendi **uygulama şifrenizi** belirleyin (en az 6 karakter). Bu şifre kilit ekranını ve korumayı açar; unutmayın.
   - Kamera izni sorusuna **Evet** deyin. Kamera sekmesinde canlı görüntü otomatik açılır.
   - **Kayıtlı yüzler → Yüz kaydını yenile** ile yüzünüzü kaydedin. Ekrandaki yönergeye göre başınızı çevirin.

## Kullanım

1. Kalkarken **Korumayı aç**'a ya da **Ctrl+Alt+K** tuşlarına basın. 3'ten geri sayar; açılınca 10 saniye içinde uzaklaşın.
2. Siz yokken biri bilgisayarı kullanmaya kalkarsa olay kaydedilir.
   - Kayıtlar **Güvenlik olayları** sekmesine düşer.
   - Telegram bağlıysa fotoğraf ve video telefonunuza da gelir.
3. Döndüğünüzde kilit ekranına ya da **Korumayı kapat**'a şifrenizi yazın. Koruma süresince olanların özeti gelir.

Önemli bilgiler:

- **Yeniden başlatma:** Bilgisayar yeniden başlarsa ya da oturum kapanırsa koruma kapalı başlar. O durumda Windows parolanız korur.
- **Karanlık:** Karanlıkta kamera yüz göremez; klavye/fare kuralı yine çalışır.
- **Yüz fotoğrafı silmek:** Her açıdan (düz, sola, sağa, yukarı, aşağı, uzak, yakın, doğal) en az 4, toplam en az
  32 fotoğraf olmalı. Silinen fotoğrafın yerine aynı açıdan yenisi hemen çekilir; ekranda hangi fotoğrafın
  silindiği ve nasıl bakacağınız yazar. Fotoğraf klasörden elle silinirse Kayıtlı yüzler sekmesinde **Eksik açıları tamamla**
  çıkar ve eksikler çekilmeden **Korumayı aç** ile Ctrl+Alt+K korumayı açmaz. Otomatik koruma yine çalışır
  (siz yokken korumasız kalınmasın).
- **Fotoğrafları görmek:** Kayıtlı yüzler sekmesinde fotoğraflar bulanık görünür. **Fotoğrafları göster**'e ya da
  bir fotoğrafa tıklayıp şifreyi bir kez yazınca hepsi açılır. Sekmeden çıkınca, pencere küçülünce, koruma açılınca ya
  da bilgisayar 1 dakika boşta kalınca yeniden bulanıklaşır (**Fotoğrafları gizle** ile hemen).
- **Elle eklenen fotoğraf:** Klasör kilidi bir şekilde aşılıp fotoğraf eklenir ya da değiştirilirse sekmede kırmızı
  kartla **elle eklenmiş, kullanılmıyor** diye görünür; Sil ile (şifreyle) çıkarılır. Bütünlük kaydı bozulursa hiçbir fotoğraf
  kullanılmaz, **Yüz kaydını yenile** ister. Sınırı: Windows oturumunuz açıkken ve koruma kapalıyken bilgisayar bilen
  biri yine kurcalayabilir; asıl kilit Windows parolanızdır.
- **Canlı önizleme:** Kamera sekmesi açıkken şifre sormadan otomatik açılır. Başka sekmeye geçince, pencere
  küçülünce ya da bilgisayar 1 dakika boşta kalınca kamera bırakılır. İzin Ayarlar sekmesinde açılıp kapanır.
- **Kamera paylaşılmaz:** Koruma açıkken kamera ona aittir. Arayüzdeki önizleme korumanın gördüğü kareleri gösterir. Kamerayı başka bir programda kullanmak için korumayı kapatın.
- **Çıkış:** Uygulamayı, bildirim alanı simgesini ve korumayı birlikte kapatır; koruma açıksa şifre sorar. Koruma kapalıyken bildirim alanı
  simgesinin sağ tık menüsünde de vardır.

## Güncelleme

Uygulamanın üst çubuğunda sürüm ve güncel olup olmadığı yazar (ör. **✓ Sürüm 2.1.0 · güncel**). Bildirim alanı simgesi de günde
bir kez bakar ve yeni sürüm çıkınca bir kez Windows bildirimi gösterir.

Yeni sürüm varsa düğme **⬆ Güncelle** olur:

1. Korumayı kapatın, **Güncelle**'ye basıp onaylayın.
2. Uygulama yalnız değişen dosyaları içeren küçük yamayı GitHub'dan indirir ve GitHub'ın yayımladığı
   SHA-256 özetiyle karşılaştırır. Tutmazsa kurmaz.
3. Uygulama kapanır, değişen dosyalar yenileriyle değiştirilir, uygulama ve bildirim alanı simgesi otomatik yeniden
   açılır. Şifreniz, yüz fotoğraflarınız, kayıtlarınız ve ayarlarınız korunur.

Kurulu dosyalar yamanın beklediğinden farklıysa (çok eski sürüm, büyük bir kütüphane değişikliği ya da "tüm
kullanıcılar için" kurulum) bunun yerine tam kurulum dosyası iner ve sessizce kurulur. Yama 1.2.3'ten
sonraki güncellemelerde kullanılır; 1.2.2 ve öncesi 1.2.3'e tam kurulumla geçer.

Güncelleme kurulurken uygulamayı açmaya çalışırsanız "güncelleniyor" der ve açılmaz; kurulum bitince kendisi açılır.
**1.0.0** sürümünde bu özellik yok: oradan bir kez elle güncelleyin (yeni kurulum dosyasını indirip çalıştırın).

1.2.0'dan sonra kurulum dosyası, uygulama zaten kuruluyken elle çalıştırılamaz: "zaten kurulu" der ve çıkar.
Güncelleme yalnız uygulamanın **Güncelle** düğmesiyle olur; düğme kurulum dosyasına tek kullanımlık bir izin verir.

## Ayarlar

**Ayarlar** sekmesinde:

- Dil: **Türkçe** ya da **English** (sağ üstte). Uygulama yeni dille yeniden açılır; önce korumayı kapatın.
- Kamera izni (canlı önizleme, yüz tanıma ve koruma için). İlk açılıştan sonra değiştirmek uygulama şifresini ister.
- Yüksek güvenlik modu (tam sürüm): koruma açıkken kamera sizi görse de her klavye/fare kullanımında kilit ekranı şifre ister. Kamerada
  sizin yüzünüz varken alarm çalmaz, fotoğraf çekilmez ("KORUMA AÇIK" yazar); yanlış şifre girilirse olay kaydedilir
  (fotoğraf, video, alarm, bildirim). Değiştirmek şifre ister; koruma açıksa bir sonraki açılışta geçerli olur.
- Sesli alarm (aç/kapat, test et; tam sürüm).
- Bilgisayar kaç dakika boşta kalınca korumanın otomatik açılacağı (tam sürüm).
- Telegram bildirimi (tam sürüm). Telegram'da @BotFather ile bir bot oluşturun ve anahtarını yapıştırın. Bota `/start` yazıp **Bağla**'ya basın.

## Dosyalar ve gizlilik

Fotoğraflar, kayıtlar ve ayarlar bilgisayardan çıkmaz. İnternete yalnız iki iş için çıkılır: yeni sürüm olup
olmadığını öğrenmek için GitHub'a bakılır (kişisel bilgi gönderilmez) ve Telegram'ı bağlarsanız güvenlik bildirimleri
bota gider. Gizlilik politikasının tamamı: [PRIVACY.md](PRIVACY.md#gizlilik-politikası--kamera-kilidi).

Kişisel veriler `%LOCALAPPDATA%\KameraKilidi` klasöründe durur.

| Dosya / klasör | İçerik |
|---|---|
| `sahip\` | Yetkili kullanıcıların yüz fotoğrafları (tanıma bunlardan yapılır). Windows'un kullanıcıya özel şifrelemesiyle (DPAPI) şifreli: klasörü açan resim göremez, başka Windows hesabı ya da diski söküp okuyan açamaz |
| `yabancilar\` | Güvenlik olaylarının fotoğrafları ve videoları |
| `sifre.json` | Uygulama şifresinin yalnız PBKDF2 özeti (şifrenin kendisi saklanmaz) |
| `ayarlar.json` | Ayarlar (dil dahil), lisans kodu ve Telegram bot anahtarı |
| `kilit.log`, `olaylar.jsonl` | Koruma kayıtları |

### Şifrenizi unutursanız

Uygulamayı açın, şifre ekranında **Şifremi unuttum**'a basın ve kameraya bakın. Yüz tek başına yetmez (fotoğrafla
aldatılabilir): Telegram bağlıysa telefonunuza gelen 6 haneli kodu yazarsınız (10 dakika geçerli, 3 deneme); bağlı değilse
rastgele sırayla "yukarı bakın, aşağı bakın, bir yana / öbür yana çevirin" diye canlılık testi ister. Düz bir fotoğraf
eğilip yatırılsa da bu hareketleri yapamaz; her adımda yüzün yine sizin olması gerekir. Sonra yeni şifrenizi belirlersiniz. Şifre dosyası (`sifre.json`) kilitlidir: Dosya
Gezgini'nden silinemez, değiştirilemez. Bir şekilde silinirse uygulamayı kaldırmak da yalnız yüz doğrulamasıyla olur.

## Sınırlamalar

- **Fotoğrafla aldatma:** Yüz tanıma iki boyutludur; koruma açıkken sizin bir fotoğrafınız kameraya tutulursa yetkili kullanıcı
  sanılabilir. Bunu **Yüksek güvenlik modu** kapatır (her girişte şifre). Şifre yenileme ve şifre dosyası yokken kaldırma da bu
  yüzden yüzün yanında Telegram kodu ya da canlılık testi ister.
- **Ctrl+Alt+Del menüsü:** Kilit ekranı açıkken "Oturumu kapat" ve "Yeniden başlat" seçenekleri hâlâ kullanılabilir. Bilgisayar kullanılamaz, ama kaydedilmemiş işler kaybolabilir.
- **Windows parolasının yerini tutmaz:** Bu bir ek katmandır. Windows hesabınızın bir parolası olsun. Windows oturumunuz
  açık ve koruma kapalıyken biri program ya da veri klasörlerini elle silebilir; bunu yalnız Windows parolası önler.

## Kaldırma

Windows **Ayarlar → Uygulamalar → Kamera Kilidi → Kaldır**. Kaldırıcı önce uygulama şifresini
ister (3 yanlışta iptal). Sonra programı kapatır, kurduysanız Görev Yöneticisi görevlerini siler ve kişisel verilerinizin de
silinip silinmeyeceğini sorar.

## Tam sürüm

| | Ücretsiz | Tam sürüm |
|---|:-:|:-:|
| Yüz tanıma, klavye/fare kuralı, kilit ekranı | ✓ | ✓ |
| Kişinin fotoğrafı ve güvenlik olayları | ✓ | ✓ |
| 10 saniyelik sesli video | | ✓ |
| Telegram bildirimi (fotoğraf ve video telefonunuza) | | ✓ |
| Sesli alarm | | ✓ |
| Bilgisayar boştayken otomatik koruma | | ✓ |
| Yüksek güvenlik modu | | ✓ |
| Birden çok yetkili kullanıcı | | ✓ |

**Satın al:** satın alma bağlantısı yakında burada yayımlanacak.

Ödemeden sonra lisans kodunuz e-postanıza otomatik gelir. Uygulamada sağ üstteki **★ Tam sürüme geç** düğmesine basın,
kodu yapıştırıp **Etkinleştir**'e basın. Lisans adınıza düzenlenir ve uygulamada "Lisans sahibi" olarak görünür;
internete bağlanmadan doğrulanır ve kendi bilgisayarlarınızda çalışır. Kodu başkalarıyla paylaşmayın.

## İletişim ve teşekkür

Soru, öneri ya da hata bildirimi için
[Issues](https://github.com/casapiedragumusluk-sys/kamera-kilit/issues) bölümünde yeni bir konu açın (Türkçe ya da
İngilizce); bildirim olarak geliştiriciye ulaşır.

## Lisans

Kamera Kilidi tescilli (kapalı kaynak) bir yazılımdır: © 2026 casapiedragumusluk-sys, tüm hakları saklıdır. Kullanımı
[lisans sözleşmesine](LICENSE) tabidir; kopyalanması, değiştirilmesi ve yeniden dağıtılması yasaktır. 1.4.0 dahil önceki
sürümler MIT lisansıyla yayımlanmıştır. İçerdiği açık kaynak bileşenler, modeller ve lisansları:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
