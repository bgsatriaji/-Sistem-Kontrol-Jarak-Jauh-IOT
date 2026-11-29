# PANDUAN RINGKAS — dari ZIP sampai bukti tugas

**Pilihan tanpa instalasi lokal:** GitHub Codespaces (Node-RED Dashboard) + Wokwi (ESP32 virtual) + EMQX publik. Ini sesuai pilihan broker dan simulator dalam `10. CHALLENGE.pdf`.

## A. Upload folder ke GitHub

1. Ekstrak ZIP. Buka folder `Challenge-IoT-Level-1-2-EMQX-Wokwi-NodeRED`.
2. Buat repository GitHub **Public**, mis. `challenge-iot-10-level-1-2`.
3. Pilih **Add file > Upload files**, seret **SELURUH ISI folder**, bukan ZIP. Pastikan `.devcontainer/devcontainer.json`, `scripts/start.sh`, `Wokwi/Level-1/sketch.ino`, `Node-RED/level-1-flow.json` ada di repository. Folder tersembunyi `.devcontainer` penting agar Codespaces dapat menginstal Node-RED otomatis.
4. Jika browser sulit meng-upload `.devcontainer`, di Codespaces buat folder `.devcontainer` dari VS Code Explorer, salin isi file JSON dari paket, lalu commit & push sebelum pilih Rebuild Container.

## B. Codespaces (untuk Node-RED; tidak perlu instalasi di Windows)

1. Di repository GitHub, klik **Code > Codespaces > Create codespace on main**.
2. Pastikan konfigurasi Codespaces terbaca dari `.devcontainer/devcontainer.json` (Jika sudah dibuat sebelum upload, pilih Command Palette > Codespaces: Rebuild Container).
3. Tunggu proses **postCreateCommand** instal Node-RED; atau di terminal jalankan `bash scripts/setup.sh` bila setup otomatis tidak terjadi.
4. Gunakan default NIM 2410010272, atau ganti sekali dengan `python3 scripts/configure_nim.py NIM_ANDA` (angka 6-20 digit).
5. Ketik `bash scripts/start.sh 1` untuk Level 1. Untuk Level 2 ketik `bash scripts/start.sh 2` (satu level per waktu pada port 1880).
6. Di tab **PORTS**, cari 1880, klik **Open in Browser**, lalu gunakan `<alamat Codespaces>/ui` untuk dashboard, `<alamat Codespaces>/red/` untuk editor. **Jangan** tambah `/ui` setelah URL `#flow/...`.
7. Pastikan port 1880 tetap **Private**. Jika status `connected` tidak muncul pada MQTT node, baca `.logs/node-red.log` atau cek koneksi jaringan cloud ke `broker.emqx.io:1883`.

## C. Buat dua proyek Wokwi dari file yang disediakan

1. Buka https://wokwi.com/projects/new/esp32 dan login Wokwi.
2. Untuk proyek **Level 1**, ganti isi `sketch.ino` dengan isi `Wokwi/Level-1/sketch.ino`; ganti `diagram.json` dengan `Wokwi/Level-1/diagram.json`. Buat/pilih `libraries.txt`, tempel isi `Wokwi/Level-1/libraries.txt` atau instal lewat **Library Manager**: `PubSubClient` dan `DHT sensor library for ESPx`.
3. Simpan proyek Wokwi. Catat link `https://wokwi.com/projects/....` sebagai link Level 1.
4. Klik tombol **Start Simulation** (segitiga hijau). Buka **Serial Monitor**. Harus tampak `[MQTT] CONNECTED` dan `[PUB] iot/.../sensor/suhu -> .. C` setiap ~5 detik. Jika tidak, jangan klaim lulus; selidiki Wi-Fi/MQTT/library.
5. Buka dashboard Node-RED Level 1 (`/ui`). Lihat gauge 0-50; klik switch ON/OFF; LED fisik *virtual* di Wokwi GPIO2 harus mengikuti, `Status LED Wokwi` harus sama. Ambil screenshot.
6. Buat **proyek Wokwi BARU untuk Level 2** dengan ketiga file dari `Wokwi/Level-2/`. Simpan link Level 2. **Stop** simulasi Level 1 sebelum menjalankan Level 2 supaya topik tidak saling berebut.
7. Di Codespaces jalankan `bash scripts/start.sh 2`. Buka `/ui` dan jalankan simulasi Level 2. Coba switch LED GPIO2 dan slider PWM 0-255 untuk LED kedua di GPIO18.
8. Di Wokwi klik sensor **DHT22** dan ubah temperatur menjadi **36°C**, kemudian tunggu pembacaan berikutnya. Lihat alarm merah / pop-up di Node-RED dan output MQTT `iot/NIM/alarm/suhu` pada Serial Monitor. Kembalikan DHT22 ke 28°C: status normal.

**Perhatian:** `sketch.ino`, `diagram.json`, dan `libraries.txt` perlu ditempel ke editor Wokwi. Repository GitHub tidak otomatis menjadi proyek Wokwi publik. Simpan kedua proyek di akun Wokwi untuk mendapatkan **dua link proyek**.

## D. Buktikan dan kumpulkan

Untuk *setiap level*, siapkan:

- File `Node-RED/level-1-flow.json` atau `level-2-flow.json` (sudah dibuat).
- Berkas Wokwi `sketch.ino`, `diagram.json` (sudah dibuat).
- Screenshot **Serial Monitor Wokwi yang asli** (publish suhu dan terima perintah).
- Screenshot **dashboard Node-RED yang asli**.
- Link Wokwi Level 1 dan Level 2 (isi laporan dari link nyata).
- Kendala dan solusi yang benar-benar dialami (isi pada template laporan).
- **Video demo maksimal 2 menit**, menunjukkan perubahan suhu dan LED ON/OFF; untuk Level 2 juga PWM dan alarm.

Simpan bukti di folder `bukti/level-1/` dan `bukti/level-2/`. Hindari menyebut output contoh sebagai hasil tes aktual. Setelah semua bukti terkumpul, commit/push repository dan serahkan sesuai mekanisme dosen.

## E. Jika bermasalah

- Dashboard editor muncul, bukan UI: gunakan `/ui` setelah domain, bukan setelah `#flow/...`.
- Tidak ada data suhu: pastikan Wokwi masih **Start Simulation**, kode dan Node-RED memakai NIM identik, broker `broker.emqx.io`, port 1883, Wokwi tersambung Wi-Fi `Wokwi-GUEST`.
- Wokwi gagal MQTT: cek Public Gateway/akses internet Wokwi, ulang Start Simulation, lihat Serial Monitor. Koneksi broker publik dapat tidak stabil.
- Wokwi gagal compile: cek `libraries.txt` berisi kedua library, pastikan pilih **ESP32**.
- Level 2 alarm tidak muncul: sensor Wokwi harus **di atas 35°C**, misalnya 36°C, tidak cukup sama dengan 35°C.
- Flow Node-RED diedit melalui editor: **Export** dan simpan ulang file flow; jangan menganggap perubahan otomatis kembali ke GitHub, karena runtime disimpan di `.runtime/flows.json`.
- Jika level tak berubah: `bash scripts/start.sh 2` atau `1`, lalu refresh dashboard.
- Baca log cloud: `tail -60 .logs/node-red.log`.

## F. Daftar topik (ganti NIM di semua file bila dibutuhkan)

| Peran | Topik | Level |
|---|---|---|
| Publish suhu | `iot/2410010272/sensor/suhu` | 1 & 2 |
| Kontrol LED | `iot/2410010272/aktuator/led` | 1 & 2 |
| Feedback LED | `iot/2410010272/status/led` | 1 & 2 |
| Kontrol PWM | `iot/2410010272/aktuator/pwm` | 2 |
| Feedback PWM | `iot/2410010272/status/pwm` | 2 |
| Alarm suhu | `iot/2410010272/alarm/suhu` | 2 |
