# NOVA DRIFT

Game arcade **2D Modern Neon Space Shooter** berbasis **PWA (Progressive Web App)** yang bisa dimainkan di **PC, Android, dan iOS**.

## Fitur Utama
- **Responsif & lintas platform**: Jalan mulus di browser PC, HP Android, dan iPhone/iPad (dengan dukungan safe-area / notch).
- **Bisa di-install (PWA)**: Tambahkan ke layar utama (Add to Home Screen) dan mainkan secara offline.
- **Kontrol fleksibel**:
  - **HP / Tablet**: Geser layar untuk menggerakkan kapal (auto-fire aktif), ketuk 2x atau tekan tombol **EMP** untuk meledakkan peluru musuh.
  - **PC**: Mouse atau `WASD` / tombol Panah, `Space` / `E` / klik kanan untuk **EMP**, `P` / `Esc` untuk jeda, `M` untuk mute.
- **4 tipe musuh + Boss Dreadnought** setiap 3 wave dengan pola tembakan berbeda.
- **Power-up**: Senjata hingga MAX LV (dengan wingmen!), Shield, +1 Nyawa, +1 EMP, dan 2X Skor.
- **Audio sintetis** (Web Audio API) — tanpa file audio eksternal.
- **Rekor tersimpan lokal** (skor tertinggi, wave tertinggi, total musuh hancur).

## Cara Menjalankan di Lokal
Karena game ini memakai ES Modules dan Service Worker (PWA), jalankan lewat HTTP server lokal (jangan double-click langsung `index.html`):

```powershell
cd C:\Users\surur\.gemini\antigravity\scratch\nova-drift
npx serve .
```
Atau pakai Python:
```powershell
python -m http.server 8080
```
Lalu buka `http://localhost:8080` di browser.

## Cara Install di HP (Android / iOS)
Setelah di-host di HTTPS (misalnya Netlify, Vercel, Cloudflare Pages, atau GitHub Pages):
- **Android (Chrome)**: Buka link -> tap menu `⋮` -> **Install app / Tambahkan ke layar utama**.
- **iOS (Safari)**: Buka link -> tap tombol **Share** -> **Add to Home Screen**.

## Jika Nanti Mau Jadi APK / App Store
Struktur web statis ini siap dibungkus dengan **Capacitor** (`@capacitor/core`, `@capacitor/android`, `@capacitor/ios`) tanpa mengubah kode game.
