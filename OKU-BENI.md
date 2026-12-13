# Çöpstik: Sürpriz Kutusu · Kendi site + Firebase sürümü

Bu klasör oyunun kendi sitende çalışan sürümüdür. Oyuncular e-posta/şifre ya da Google hesabıyla kayıt olur.
Hesapsız da oynanabilir (o zaman ilerleme sadece o cihazda kalır).

## 1. Firebase projesini aç (bir kere, ~10 dk)
1. https://console.firebase.google.com → **Proje oluştur** → ad: `copstik` (Google Analytics gerekmez).
2. **Authentication** → Başlayın → **Sign-in method**:
   - **E-posta/Şifre** → Etkinleştir → Kaydet.
   - **Google** → Etkinleştir → destek e-postasını seç → Kaydet.
3. **Firestore Database** → Veritabanı oluştur → konum: `eur3 (europe)` → **Üretim modunda başlat**.
   Sonra **Kurallar (Rules)** sekmesine bu klasördeki `firestore.rules` dosyasının içeriğini yapıştır → **Yayınla**.
4. **Proje ayarları** (⚙️) → "Uygulamalarınız" → **Web (</>)** → ad ver → kaydet.
   Çıkan `firebaseConfig` değerlerini `firebase-config.js` dosyasına yaz (örnek: `firebase-config.js.ornek`).
   Bu değerler gizli değildir; güvenliği `firestore.rules` sağlar.

## 2. Siteyi yayınla (birini seç)
- **Firebase Hosting** (bilgisayarda Node.js kurulu olmalı), bu klasörde:
  ```
  npm install -g firebase-tools
  firebase login
  firebase use --add        (projeni seç)
  firebase deploy
  ```
  Adres: `https://PROJE.web.app`. Bu komut kuralları da yükler.
- **GitHub Pages / Netlify**: klasörü olduğu gibi yükle. Sonra Firebase → Authentication → Ayarlar →
  **Yetkili alan adları**na sitenin adresini ekle (örn. `kullanici.github.io`).

## 3. Kontrol
Siteyi aç → sağ üstteki kişi simgesi → Kayıt ol. Liderlik ve Arkadaşlar açılmalı.

## Notlar
- Ücretsiz plan (Spark): günde 50.000 okuma / 20.000 yazma. Küçük bir arkadaş grubu için fazlasıyla yeter.
- Takma adlar hazır listeden seçilir; serbest yazı ve serbest sohbet yoktur.
- `gizlilik.html` içindeki tarih ve iletişim e-postasını doldur.
- Oyuncu **Hesap → Hesabı sil** ile hesabını ve bütün verisini silebilir.
