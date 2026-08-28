# Harcama Limiti Takibi (PWA)

Kredi kartı günlük ve kümülatif harcama limiti takip uygulaması. GitHub Pages üzerinde
çalışacak, telefona "uygulama" gibi kurulabilen bir PWA (Progressive Web App).

## GitHub'da yayınlama adımları

1. GitHub'da yeni bir repo oluştur (örn. `harcama-limiti`).
2. Bu klasördeki tüm dosyaları (`index.html`, `manifest.json`, `sw.js`, `icons/` klasörü,
   bu `README.md`) reponun **kök dizinine** yükle.
   - GitHub web arayüzünden: repo sayfasında **Add file → Upload files** ile hepsini
     sürükle-bırak yapabilirsin. `icons` klasörünü yüklerken klasör yapısının korunduğundan
     emin ol.
3. Repo **Settings → Pages** sayfasına git.
4. **Source** kısmından **Deploy from a branch** seçeneğini seç, branch olarak `main`
   (veya `master`) ve klasör olarak `/ (root)` seç, **Save** butonuna bas.
5. Birkaç dakika içinde uygulaman şu adreste yayında olacak:
   `https://KULLANICI_ADIN.github.io/REPO_ADI/`
6. Telefonunda Chrome ile bu adresi aç. Adres çubuğunun yanında veya menüde
   **"Ana ekrana ekle" / "Uygulamayı yükle"** seçeneği çıkacak — buna dokunursan
   uygulama normal bir Android uygulaması gibi ana ekranına kurulur, kendi simgesiyle
   ve tarayıcı çubuğu olmadan tam ekran açılır.

## Notlar

- Veriler tarayıcının/uygulamanın kendi depolama alanında (`localStorage`) saklanır;
  cihazdan cihaza senkronize olmaz.
- Service worker (`sw.js`) sayesinde uygulama bir kez açıldıktan sonra internet
  olmadan da çalışır.
- Uygulamayı güncellemek istersen: dosyaları değiştirip tekrar GitHub'a yükle,
  `sw.js` içindeki `CACHE_NAME` değerini (örn. `v1` → `v2`) artır ki telefon
  eski önbelleklenmiş sürüm yerine yenisini alsın.
- Bu bir PWA olduğu için Google Play Store'a yüklenmez; ama Chrome üzerinden
  "yükle" dediğinde ana ekranda normal bir uygulama gibi görünür ve çalışır.
