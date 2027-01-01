# Güvenli girişe geçiş

Adımları bu sırayla yapın. 5. adım bitene kadar eski güvenlik açığı sürer.

## 0. Yedek alın
Mevcut sitede yönetici olarak girip **AYARLAR > 5. VERİ YEDEKLE** bölümünden JSON yedeği indirin.
Bu yedeğin içinde eski şifreniz de yazılıdır; dosyayı kimseyle paylaşmayın.

## 1. E-posta/şifre girişini açın
[Firebase paneli](https://console.firebase.google.com) > `nobet-programi-d0ada` > **Authentication** > **Sign-in method** >
**Email/Password** seçeneğini etkinleştirin.

## 2. Yönetici hesabını oluşturun
**Authentication > Users > Add user** ile e-posta ve güçlü, YENİ bir şifre girin (eski şifreyi kullanmayın).
Oluşan kullanıcının **User UID** değerini kopyalayın.
Authentication > Settings altında **Authorized domains** listesinde sitenizin alan adı yoksa ekleyin.

## 3. Hesaba yönetici yetkisi verin
**Realtime Database > Data** ekranında en üst düzeye şu kaydı ekleyin:

    yoneticiler
      └─ KOPYALADIĞINIZ_UID : true

`true` değeri metin ("true") değil, boolean olmalıdır. Birden fazla yönetici için her UID'yi ayrı ekleyin.

## 4. Yeni dosyaları yayınlayın ve girişi deneyin
Paketteki dosyaları proje klasörünüze, eskilerinin üzerine kopyalayıp GitHub'a gönderin.
Site yayınlanınca e-posta ve şifrenizle giriş yapabildiğinizi doğrulayın.
Eski sürümün açık kaldığı sekmeleri bütün cihazlarda kapatın.

## 5. Veritabanı kurallarını yayınlayın (açığı asıl kapatan adım)
**Realtime Database > Rules** ekranındaki içeriği `database.rules.json` dosyasının içeriğiyle değiştirip **Publish** deyin.

Kontrol: Gizli pencerede şu adresi açın, "Permission denied" görmelisiniz:
https://nobet-programi-d0ada-default-rtdb.europe-west1.firebasedatabase.app/yonetimVerisi.json

## 6. Eski şifreyi silin
Realtime Database > Data altında `yonetimVerisi/ayarlar/yoneticiSifre` hâlâ duruyorsa silin
(yeni sürüm ilk kayıtta kendiliğinden siler).

## Sorun olursa
- "Bu hesabın yönetici yetkisi yok": 3. adımdaki UID'yi ve değerin boolean `true` olduğunu kontrol edin.
- "E-posta/Şifre girişi açılmamış": 1. adımı kontrol edin.
