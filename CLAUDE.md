# Cüzdan — çalışma kuralları

Bu depo GitHub Pages ile https://merissimal147-sudo.github.io/cuzdan/ adresinde yayınlanır. Gerçek kişiler (sahibi, ailesi, arkadaşları) kullanıyor; kayıtları kendi telefonlarının tarayıcısında (localStorage) duruyor.

## Veriyi asla kaybetme
- localStorage anahtarı `cuzdan-v1` (test için `cuzdan-test`) ASLA değişmez. Uygulama başka bir adrese/depoya taşınmaz; adres değişirse herkesin verisi kaybolur.
- Kayıt yapısı değişirse `DATA_VERSION` artırılır ve `MIGRATIONS` içine eski kayıtları yeni yapıya çeviren fonksiyon eklenir. Eski alanlar silinmez, yeni alanlar opsiyonel okunur.
- Her yayında `APP_VERSION` bir artırılır (yeni sürümde ilk açılışta otomatik kopya alınır) ve `sw.js` içindeki önbellek adı değiştirilir.
- Okunamayan veri üzerine yazılmaz (`blocked`).

## Diğer
- Proje için hiç para harcanmayacak; ücretli servis/API eklenmez.
- Arayüz Türkçe; renkler arka plandaki tablodan otomatik gelir (sabit pembe tema yok).
