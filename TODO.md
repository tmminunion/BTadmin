# TODO Sinkronisasi BTadmin ↔ Adminpanel Web

Daftar pekerjaan sinkronisasi fitur terbaru Adminpanel Web ke aplikasi Flutter **BTadmin**:

- [x] **1. Backend API `btapi/AdminApp.php`**
  - [x] Tambah `wanotif_subscribe()` untuk tambah subscriber WA (1/banyak nomor, dedup, auto lookup nama).
  - [x] Tambah API Webhook & Auto-Table Manager: `webhooks_list()`, `webhook_save()`, `webhook_toggle()`, `webhook_delete()`, `webhook_test()`, `webhook_table_data()`, `webhook_retry_log()`.
  - [x] Sempurnakan `inbox_save()`: bersihkan `<head>`/`<style>`/HTML pada snippet Push FCM.
  - [x] Verifikasi `php -l` dan deploy ke produksi.
- [x] **2. BTadmin Wanotif (`native_wanotif_screen.dart`)**
  - [x] Tambah form **Tambah Subscriber WA** (Nama, Noreg opsional, Nomor WA) pada tab **Subscriber WA** bersama **Cabut Subscribe**.
- [x] **3. BTadmin Broadcast Inbox (`native_inbox_screen.dart`)**
  - [x] Tambah tombol **Paste HTML BEE / Studio** (`Clipboard`) dan **Copy HTML**.
- [x] **4. BTadmin Webhook & Auto-Table Manager (`native_webhook_screen.dart` + `admin_shell_screen.dart`)**
  - [x] Buat modul native `NativeWebhookScreen` (3 tab: Daftar Webhook + Test Ping + Lihat Tabel `bunp2332_prisma`, Form Tambah/Edit Outgoing & Incoming, Delivery Logs + Inspector Payload + Retry).
  - [x] Daftarkan modul `webhook` di `admin_shell_screen.dart`.
- [x] **5. Audit Logs (`native_logs_screen.dart`)**
  - [x] Verifikasi avatar default aman dari bad link (menggunakan `errorBuilder` fallback inisial).
- [x] **6. Finalisasi & Push**
  - [x] Tandai semua item selesai di `TODO.md`.
  - [x] Commit & push repo `BTadmin` ke GitHub (`main`) tanpa mengubah versi `pubspec.yaml`.

## Fase v1.3.3 — Kontrol Power ON/OFF Bailey 1 & 2 (2026-12-18)
- [x] **VM Bailey (`tiket-baileys`)**: Tambah persistent `runtime/bot_power.json`, endpoint `/bot-power` & `/local-power`, auto-OFF saat `401 Logout` / batas pairing, fix leak listener failover port `3132`, serta `bailey-monitor.sh` agar tidak spam alert saat bot sengaja OFF.
- [x] **Backend API (`bungtemin.net`)**: Tambah `\wanotif::setBotPower()` dan dukungan `field=bot_power` / `action=bot_power` + status `bot1_enabled`/`bot2_enabled` di `router/wanotif.php` & `router/btapi/AdminApp.php`.
- [x] **BTadmin APK (`v1.3.3+9`)**: Tambah switch **ON / OFF Bailey 1 & Bailey 2** di Tab Kontrol WA (`admin_shell_screen.dart`) dan tombol **Matikan / Nyalakan Bot 1 & 2** di modul Antrean WA & Bailey (`native_wanotif_screen.dart`) lengkap dengan dialog konfirmasi & alasan OFF.
- [x] **Unit Test & Release Build**: Update `test/widget_test.dart`, commit & push ke `main` untuk build APK otomatis di GitHub Actions.

## Fase v1.3.4 — Full-Page List Antrean WA & Subscriber WA (2026-12-18)
- [x] **Tab `Antrean WA` Full Page (`native_wanotif_screen.dart`)**: Ubah menjadi `CustomScrollView` + `SliverList` 1 halaman penuh tanpa ditumpuk card Beban Bailey di atas list; status Bailey diringkas jadi 1 strip tipis yang bisa di-tap ke tab **Kontrol Bailey**, dan header pencarian + filter ikut ter-scroll agar list antrean WA lega 100% layar.
- [x] **Tab Khusus `Kontrol Bailey` (Tab #5)**: Pisahkan seluruh kontrol Beban Bailey, Estimasi, Balancing Job, Dedup, All ke Bailey 1/2, Set Primary Bot 1/2, serta Power ON/OFF Bot 1 & 2 ke halaman tab tersendiri + shortcut ikon `tune` di AppBar.
- [x] **Tab `Subscriber WA` Full Page**: Pindahkan form Tambah Subscriber & Cabut Cepat via No. WA ke Modal Bottom Sheet agar daftar subscriber langsung tampil full page di atas.
- [x] **Release `v1.3.4+10`**: Bump `pubspec.yaml` dan push ke `main` untuk build APK otomatis di GitHub Actions.
- [x] **CI APK Delivery Reliability (`.github/workflows/build-apk.yml`)**: Tambah publikasi otomatis ke **GitHub Releases** (`softprops/action-gh-release@v2`) agar selalu ada link Direct APK instan meski mirror Google Drive (NUDB) mengembalikan HTTP 503, serta verifikasi HTTP status + `ok=true` untuk notifikasi Telegram (`curl -4 --retry 3`).
