# Sonic Day — Mobile PWA

Bu paket telefon için optimize edilmiş Stage 1 sürümüdür.

## İçerik

- Festival of the Sun prologue
- Mobil-first responsive tasarım
- Safe-area / notch desteği
- Dokunmatik uyumlu büyük hedefler
- Web Audio müzik ve SFX
- Eggman boss + Homing Attack
- 20 saniyelik boss süresi
- Başarısızlıkta ses + TRY AGAIN
- Başarı sonrası Mission 01 + koordinat
- Haptic feedback (telefon destekliyorsa)
- localStorage ile Stage 1 tamamlanma kaydı
- PWA / Add to Home Screen
- Standalone uygulama görünümü
- Offline cache / service worker
- Uygulama ikonları
- 404 fallback

## GitHub'a yüklenecek dosyalar

Kök dizinde şunlar olmalı:

- index.html
- manifest.webmanifest
- sw.js
- 404.html
- README.md
- assets/

## Koordinatı değiştirme

`index.html` içinde:

`40.987654, 29.123456`

değerini kendi koordinatınla değiştir.

## GitHub Pages

Repository > Settings > Pages

- Source: Deploy from a branch
- Branch: main
- Folder: / (root)

Site adresi:

`https://KULLANICI-ADIN.github.io/REPO-ADI/`

QR kodunu bu adrese yönlendir.

## PWA notu

Android/Chrome'da uygun olduğunda `ADD TO HOME` butonu görünebilir.

iPhone/Safari'de:
Share > Add to Home Screen

kullanılır.

Service worker yalnızca HTTPS altında çalışır; GitHub Pages zaten HTTPS sağlar.


## Cache notu

Bu sürüm `sonic-day-v2` cache kullanır ve HTML sayfalarında network-first çalışır.
Eski bozuk PWA cache'i varsa siteyi bir kez `?v=2` query parametresiyle aç:

`https://KULLANICI-ADIN.github.io/REPO-ADI/?v=2`

Ardından normal URL de güncel sürümü göstermelidir.
