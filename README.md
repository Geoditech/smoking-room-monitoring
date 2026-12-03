# Smoking Room Monitoring — Web Dashboard

Sistem monitoring real-time untuk ruang pengasapan ikan: suhu, kelembapan relatif (RH), dan gas CO ditampilkan di dashboard web dan dicatat per sesi ke Google Sheets. Sesi dapat dimulai/dihentikan lewat **toggle switch fisik** atau lewat **dashboard web** (mode operasi).

Versi firmware saat ini: **v1.3.0**

---

## 1. Objek & Metrik yang Dipantau

| Metrik | Sumber | Satuan | Catatan |
|---|---|---|---|
| **Suhu ruang** | PT100 3-wire via MAX31865 (utama), SHT20 (cadangan) | °C | Rentang valid −50…400 °C. Bila PT100/MAX31865 tidak terbaca, suhu otomatis memakai SHT20 |
| **Kelembapan relatif (RH)** | SHT20 (I2C) | %RH | Pemeriksaan CRC; dicoba ulang tiap 5 dtk bila gagal |
| **Gas CO** | MICS-5524 (ADC, via pembagi tegangan) | ppm (kalibrasi aktif), mV (tegangan sensor) | Model pangkat `ppm = A·(Rs/R0)^B`; lihat bagian 8 |
| **Status sesi** | Toggle switch (GPIO32) **atau** perintah dashboard | — | Sumber perintah ditentukan oleh mode operasi (bagian 3) |
| **Kesehatan sensor** | Bitmask `flt` | — | Bit 1 suhu, 2 RH, 4 CO out-of-range, 8 CO pemanasan |
| **Konektivitas** | RSSI Wi-Fi, status broker, antrian webhook, penyebab reset terakhir | — | Untuk diagnosa di dashboard |

Tidak ada ambang alarm atau notifikasi otomatis (push/email). Panel notifikasi di dashboard hanya merangkum status sensor dan koneksi **saat ini** (mis. sensor tidak terbaca, CO masih pemanasan, broker putus). Nilai yang tidak terbaca ditampilkan **"—"** (tidak pernah nol).

---

## 2. Arsitektur Sistem & Alur Data

```mermaid
flowchart LR
  A[PT100 + MAX31865] --> ESP[ESP32]
  B[SHT20] --> ESP
  C[MICS-5524 + pembagi] --> ESP
  D[Toggle switch] --> ESP
  ESP -- "MQTT TLS :8883<br/>telemetry tiap 3–5 dtk" --> MQTT[(EMQX Cloud)]
  MQTT -- "WSS :8084" --> RT[Dashboard Real-Time]
  RT -- "cmd/mode, cmd/state" --> MQTT
  MQTT -- "cmd/#" --> ESP
  ESP -- "HTTPS POST<br/>tiap 1 menit" --> GAS[Google Apps Script]
  GAS --> SS[(Google Sheets<br/>1 tab per sesi)]
  SS -- "gviz JSON" --> HIST[Dashboard Riwayat]
  GAS -- "?action=sessions" --> HIST
```

**Alur ringkas:**
1. ESP32 membaca ketiga sensor tiap 1 detik.
2. **Saat sesi aktif**, telemetry dikirim ke broker MQTT (TLS). Dashboard Real-Time berlangganan via WebSocket.
3. Satu baris data per menit dikirim ke Google Apps Script → ditulis ke tab baru di Google Sheets.
4. Dashboard Riwayat membaca daftar sesi dari Apps Script dan data barisnya via Google Visualization API (`gviz`).
5. Wi-Fi/broker putus: sesi tetap berjalan, data masuk antrian RAM (120 slot ≈ 2 jam) dan dikirim ulang otomatis (jeda coba ulang 6–48 dtk).
6. Perintah dari dashboard (mode & ON/OFF) dikirim lewat MQTT; ESP32 membalas status mode dan status aktif (retained) sehingga dashboard yang baru dibuka langsung sinkron.

---

## 3. Mode Operasi (MANUAL / WEB)

Firmware v1.3.0 menambahkan dua mode yang menentukan siapa yang berhak memulai/mengakhiri sesi.

| Mode | ON/OFF diikuti dari | Switch fisik | Perintah ON/OFF web |
|---|---|---|---|
| **MANUAL** (default saat boot) | Switch fisik GPIO32 | Berlaku | **Ditolak** |
| **WEB** | Dashboard | **Diabaikan** | Berlaku |

Aturan penting:
- Mode awal saat perangkat menyala selalu **MANUAL**. Status ON/OFF dari web hanya disimpan di RAM, sehingga setelah boot = **OFF**.
- Di mode MANUAL, bila switch sudah ON saat listrik menyala, perangkat menahan diri di status `WAIT_SWITCH_OFF` sampai switch digeser OFF (mencegah sesi baru tak sengaja setelah listrik padam). Pengaman ini tidak berlaku di mode WEB.
- Perintah mode diproses lebih dulu, baru perintah ON/OFF.

### Topik MQTT

Semua topik berawalan `smokehouse/<DEVICE_ID>/`.

| Topik | Arah | Isi | Retained |
|---|---|---|---|
| `telemetry` | perangkat → dashboard | JSON pembacaan sensor (hanya saat sesi aktif) | Tidak |
| `status` | perangkat → dashboard | JSON: state, versi firmware, ID sesi, RSSI, antrian, penyebab reset | Ya |
| `status/mode` | perangkat → dashboard | teks `MANUAL` / `WEB` | Ya |
| `status/active` | perangkat → dashboard | teks `ON` / `OFF` | Ya |
| `cmd/mode` | dashboard → perangkat | teks `MANUAL` / `WEB` | Tidak |
| `cmd/state` | dashboard → perangkat | teks `ON` / `OFF` | Tidak |

Topik `cmd/*` sengaja tidak retained agar perintah tidak "menempel" di broker.

---

## 4. Fitur Utama Dashboard

### Dashboard Real-Time (`index.html`)
Tiga tab tanpa muat ulang halaman (koneksi MQTT tetap hidup): **Dashboard**, **Monitoring**, **Perangkat**; ditambah tautan ke **Riwayat**.

- **Update 3–5 detik** via MQTT WebSocket.
- Kartu metrik (Suhu, RH, CO) dan **tiga grafik terpisah** (Chart.js, 300 titik ≈ 20 menit). CO ditampilkan dalam **ppm** bila perangkat terkalibrasi, atau mV bila tidak.
- Tile ringkasan status (sensor, broker, sesi) dengan indikator normal / peringatan / kritis, plus filter tampilan berdasarkan kategori dan status.
- **Panel kontrol sesi**: pilih mode MANUAL/WEB dan tombol ON/OFF. Tombol ON/OFF hanya aktif di mode WEB, dan baru aktif setelah dashboard menerima status dari perangkat.
- Banner status perangkat: `IDLE`, `SESSION_ACTIVE`, `WAIT_SWITCH_OFF`, `OFFLINE`.
- Tab Perangkat: ID sesi, waktu mulai, durasi, perangkat/firmware, status broker, kekuatan Wi-Fi (dBm), antrian ke Google Sheets, waktu data terakhir, penyebab reset terakhir, serta tombol **Buka Google Sheets**.
- Menandai "tidak ada data baru" bila tidak ada pesan > `STALE_AFTER_S`.
- Responsif (desktop & ponsel).

### Dashboard Riwayat (`riwayat.html`)
- Daftar sesi (dari Apps Script) — pilih untuk melihat detail.
- Grafik histori per sesi + statistik **min / rata-rata / maks**.
- Tabel lengkap baris per menit.
- Tautan **buka tab Google Sheets** dan **unduh CSV**.

### Backend (Google Apps Script)
- Webhook `POST` untuk `start` / `data` / `stop` dengan token.
- **Anti-duplikat** (START per `sid`, DATA per `seq`, STOP sekali).
- API `?action=sessions` (publik, hanya baca) dan `?action=ping`.
- Kolom tab sesi: `Waktu`, `Suhu (°C)`, `RH (%RH)`, `CO (mV)`, `CO (ppm)`, `Status Data`, `Seq`.
- Kolom **Status Data** berisi `OK` atau kombinasi `FAULT SUHU`, `FAULT RH`, `FAULT CO`, `CO PEMANASAN`, `OFFLINE (tersimpan lalu dikirim)`.
- Nilai disimpan sebagai **angka** agar aman dari locale koma/titik.

### Ketahanan
- Reconnect Wi-Fi/MQTT non-blocking, watchdog 30 dtk. Jaringan berjalan di task terpisah (core 0) sehingga pembacaan sensor tidak terganggu.
- Baris saat offline ditandai di kolom Status dan `ts` tetap waktu ukur asli.
- Webhook yang ditolak permanen (mis. token salah) dihitung dan ditampilkan sebagai status, bukan diulang terus-menerus.
- Data rahasia (token, akun publish) **tidak** pernah dikirim ke dashboard publik.

---

## 5. Konfigurasi Environment

Proyek ini **tidak menggunakan file `.env`**. Konfigurasi dipisah menjadi **dua file** (firmware → rahasia; dashboard → publik) plus **Script Properties** di Apps Script.

### 5.1 `firmware/smokehouse/secrets.h` — **RAHASIA**, jangan di-commit

Salin dari `secrets.example.h`:

```cpp
#define WIFI_SSID       "nama-wifi"
#define WIFI_PASSWORD   "password-wifi"

#define MQTT_HOST       "<broker>.emqxsl.com"   // nama domain, bukan IP
#define MQTT_PORT       8883                    // EMQX Serverless: hanya TLS
#define MQTT_USE_TLS    1
#define MQTT_USER       "smk_device"
#define MQTT_PASS       "<password device>"
// opsional: sertifikat CA broker (PEM) agar sertifikat server diverifikasi
// #define MQTT_CA_CERT "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"

#define WEBHOOK_URL     "https://script.google.com/macros/s/<ID>/exec"
#define WEBHOOK_TOKEN   "<sama dengan Script Property TOKEN>"

#define DEVICE_ID       "smk-01"
```

Jangan memakai tanda kutip ganda (`"`) atau backslash (`\`) di dalam nilai. Tanpa `MQTT_CA_CERT`, koneksi tetap terenkripsi tetapi sertifikat server **tidak diverifikasi**. Pastikan `.gitignore` memuat `secrets.h` (sudah ada).

### 5.2 `web/config.js` — **PUBLIK**, ikut terbit di GitHub Pages

```js
window.APP_CONFIG = {
  DEVICE_ID: "smk-01",                   // sama dengan DEVICE_ID di firmware
  MQTT: {
    URL:      "wss://<broker>.emqxsl.com:8084/mqtt",
    USERNAME: "smk_dashboard",           // akun dashboard (lihat ACL di bagian 6)
    PASSWORD: "<password dashboard>"
  },
  SHEETS: {
    SPREADSHEET_ID: "<ID spreadsheet>",
    WEB_APP_URL:    "https://script.google.com/macros/s/<ID>/exec"
  },
  STALE_AFTER_S:    15,    // detik tanpa data → "tidak ada data baru"
  CHART_MAX_POINTS: 300    // titik grafik real-time
};
```

> **Jangan** pernah mengisi token webhook atau akun `smk_device` di sini.
>
> ⚠️ **Perhatian keamanan:** karena file ini publik dan akun `smk_dashboard` kini boleh mengirim perintah `cmd/*`, **siapa pun yang membuka dashboard dapat mengganti mode dan memulai/menghentikan sesi**. Pakai password yang kuat (bukan sederhana seperti `12345678`), batasi ACL seketat mungkin, dan pertimbangkan menaruh dashboard di balik autentikasi bila dipakai di lingkungan produksi.

### 5.3 Apps Script — Script Properties

| Property | Isi |
|---|---|
| `TOKEN` | Teks acak 32 karakter, harus sama dengan `WEBHOOK_TOKEN` firmware |
| `SPREADSHEET_ID` | (opsional) bila skrip tidak dibuat dari dalam Spreadsheet |

### 5.4 Ringkasan variabel penting

| Variabel | Lokasi | Rahasia? |
|---|---|---|
| Wi-Fi SSID/password | `secrets.h` | Ya |
| Akun EMQX `smk_device` | `secrets.h` | Ya |
| `WEBHOOK_URL`, `WEBHOOK_TOKEN` | `secrets.h` + Script Properties | Ya |
| Akun EMQX `smk_dashboard` | `web/config.js` | Publik |
| `SPREADSHEET_ID`, `WEB_APP_URL` | `web/config.js` | Publik |

### 5.5 Konfigurasi runtime lewat Serial Monitor

Konfigurasi firmware bisa diubah **tanpa kompilasi ulang** lewat Serial Monitor (115200 baud, akhiri dengan Enter) dan disimpan permanen di NVS.

| Perintah | Fungsi |
|---|---|
| `help` | Tampilkan bantuan |
| `show` | Tampilkan konfigurasi aktif |
| `status` | Tampilkan mode, state, koneksi, antrian, dan pembacaan terakhir |
| `cal` | Kalibrasi suhu satu titik PT100 terhadap SHT20 (sesi harus OFF) |
| `set <kunci> <nilai>` | Ubah konfigurasi, mis. `set pub_ms 3000` |
| `unset <kunci>` | Kembali ke nilai default dari kode / `secrets.h` |
| `reset` | Hapus **semua** penimpaan konfigurasi |
| `reboot` | Mulai ulang (perubahan berlaku setelah reboot) |

Kunci yang tersedia: `wifi_ssid`, `wifi_pass`, `mqtt_host`, `mqtt_port`, `mqtt_tls`, `mqtt_user`, `mqtt_pass`, `webhook_url`, `webhook_token`, `device_id`, `pub_ms`, `log_ms`, `co_mode`, `co_a`, `co_b`, `co_r0`, `co_rl`, `temp_off`, `rh_off`.

---

## 6. Instalasi Singkat

1. **EMQX Cloud Serverless** — buat dua akun dan atur Authorization mode *whitelist* (Allow per user + Deny-all di *All Users*). Topik berawalan `smokehouse/<DEVICE_ID>/`:

   | Akun | Publish | Subscribe |
   |---|---|---|
   | `smk_device` | `telemetry`, `status`, `status/mode`, `status/active` | `cmd/mode`, `cmd/state` |
   | `smk_dashboard` | `cmd/mode`, `cmd/state` | `telemetry`, `status`, `status/mode`, `status/active` |

2. **Google Sheets + Apps Script** — tempel `gsheet/Code.gs` dan `appsscript.json`, isi Script Property `TOKEN`, jalankan `setup()`, deploy sebagai Web App (*Execute as Me*, *Anyone*), lalu bagikan Spreadsheet sebagai *Viewer*.
3. **Firmware** — isi `secrets.h`, pasang library **Adafruit MAX31865** (beserta Adafruit BusIO) dan **PubSubClient**, lalu unggah ke ESP32 (Arduino IDE, board *ESP32 Dev Module*, ESP32 Arduino core 2.0.14+ atau 3.x).
4. **Dashboard** — isi `web/config.js`, uji lokal (`python -m http.server`), aktifkan GitHub Pages dengan source **GitHub Actions**.
5. **Uji ujung-ke-ujung (mode MANUAL)** — geser switch ON → tab baru di Sheets + grafik bergerak → geser OFF → sesi `FINISHED` di Riwayat.
6. **Uji mode WEB** — di panel kontrol pilih **WEB**, tekan **ON** → sesi mulai dan switch fisik diabaikan → tekan **OFF** → sesi selesai. Pindah kembali ke **MANUAL** dan pastikan tombol ON/OFF web nonaktif.

---

## 7. Struktur Repositori

```
smoking-room-monitoring/
├── firmware/smokehouse/
│   ├── smokehouse.ino
│   ├── secrets.example.h    # contoh
│   └── secrets.h            # (buatan Anda, di-gitignore)
├── gsheet/
│   ├── Code.gs
│   └── appsscript.json
├── web/
│   ├── index.html  script.js
│   ├── riwayat.html riwayat.js
│   ├── common.js   config.js
│   └── style.css   unika.png
└── .github/workflows/
    └── jekyll-gh-pages.yml
```

---

## 8. Kalibrasi Sensor

### Suhu (PT100 vs SHT20)
Jalankan `cal` di Serial Monitor saat sesi OFF. Syarat: kedua probe di suhu yang sama, stabil minimal 5 menit sejak boot, suhu < 100 °C. Firmware mengambil 30 sampel, menghitung `offset = rata-rata SHT20 − rata-rata PT100`, lalu menyimpannya sebagai `temp_off` (langsung berlaku tanpa reboot). Hasil ditolak bila sebaran terlalu besar (std dev > 0,5 °C) atau offset > 20 °C (indikasi wiring/sensor rusak).

> SHT20 berada di kotak ESP32 sehingga bisa lebih hangat 2–5 °C akibat panas board. Untuk akurasi tinggi, pakai ice bath (0 °C) atau air mendidih sebagai acuan.

### Gas CO (MICS-5524)
Kalibrasi sudah ditulis di kode dan **aktif secara default** (`co_mode = 2`, model pangkat):

```
Rs  = RL · (Vcc / Vout − 1)
ppm = A · (Rs / R0)^B
```

| Parameter | Nilai default | Sumber |
|---|---|---|
| `RL` | 10 kΩ | Modul |
| `R0` | 218,3 kΩ | Rs di udara bersih dari AOUT = 219 mV (Vcc 5 V; 22,7 °C, 78% RH) |
| `A`, `B` | 4,40 ; −1,18 | Dibaca dari kurva CO datasheet (25 °C, 50% RH) |

Catatan:
- Ketelitian pembacaan kurva datasheet sekitar **10–15%**; ini bukan kalibrasi dengan gas acuan.
- Di udara bersih (Rs/R0 = 1) hasilnya ≈ 4,4 ppm, yaitu titik nol efektif.
- Sensor butuh pemanasan ±2 menit sejak boot; selama itu nilai ditandai `CO PEMANASAN`.
- `co_mode = 0` menonaktifkan ppm (dashboard menampilkan mV), `co_mode = 1` memakai model linear `ppm = A·mV + B`. Parameter dapat diubah lewat `set co_a`, `set co_b`, `set co_r0`, `set co_rl`.

---

## 9. Status

- Kode lengkap; jalur data (firmware + broker + Sheets + dashboard) pernah **terverifikasi pada uji simulasi** tanpa sensor.
- Fitur **mode operasi MANUAL/WEB** (firmware v1.3.0) adalah penambahan terbaru dan perlu diuji ujung-ke-ujung pada perangkat.
- Kalibrasi CO masih berbasis kurva datasheet (±10–15%), belum diverifikasi dengan gas CO acuan.
- **Validasi perangkat keras dan uji lapangan belum dilakukan.**

---

## 10. Lisensi

Belum ditetapkan. Tambahkan `LICENSE` sebelum dipakai atau dibagikan pihak lain.
