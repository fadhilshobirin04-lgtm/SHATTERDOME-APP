<div align="center">

# SHATTERDOME

**Smart Home Intelligent Agent untuk Android**

Agent bernama **Domi** yang memantau rumah lewat sensor, mengatur perangkat secara otomatis, dan bisa diajak ngobrol.

![Android](https://img.shields.io/badge/Android-10%2B-000000?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-000000?style=for-the-badge&logo=kotlin&logoColor=white)
![Versi](https://img.shields.io/badge/versi-1.3-000000?style=for-the-badge)

### [⬇️ Download APK](https://github.com/fadhilshobirin04-lgtm/SHATTERDOME-APP/releases/latest/download/Shatterdome-1.3.apk)

</div>

---

## ✨ Fitur

| | Fitur | Keterangan |
|---|---|---|
| 🧠 | **Agent rule-based** | Domi membaca sensor suhu, cahaya, dan kehadiran, lalu menyalakan/mematikan kipas, AC, dan lampu sesuai aturan RB-01 s.d. RB-08. Ada mode aman saat sensor bermasalah. |
| 💬 | **Chat dengan Domi** | Chatbot AI (Google Gemini) yang tahu kondisi rumah saat ini: suhu, cahaya, dan status perangkat. |
| 📡 | **Pindai jaringan** | Menemukan perangkat di Wi-Fi lewat mDNS, SSDP/UPnP, dan penyapuan IP: TV, Chromecast, speaker, printer, router, kamera, dan node ESP32. |
| 📺 | **Remote Android TV** | D-pad, OK, Home, Back, Power, volume, tombol media, dan pintasan YouTube/Netflix/Prime/Disney+. Pairing cukup sekali dengan kode di layar TV. |
| 🎬 | **Kontrol Google Cast** | Lihat yang sedang diputar, play/pause, seek, volume, buka aplikasi, dan putar link video di TV. |
| 🎵 | **Spotify Connect** | Kontrol musik di PS4, laptop, HP, speaker, atau TV yang memakai akun Spotify yang sama. |
| 📹 | **CCTV** | Tayangan snapshot dari kamera ESP32-CAM. |
| 🧪 | **Mode simulasi & demo** | Coba semua fitur tanpa perangkat keras: slider sensor dan paket perangkat virtual. |
| 🖤 | **Desain glass monokrom** | UI hitam-putih bergaya kaca dengan animasi: orb agent 3D, kartu miring saat disentuh, dan transisi pegas. |

---

## 📲 Cara install

1. Buka link **Download APK** di atas (atau scan QR code di booth).
2. Buka file `Shatterdome-1.3.apk` yang sudah terunduh.
3. Jika diminta, izinkan **"Instal aplikasi tidak dikenal"** untuk browser atau file manager.
4. Jika muncul peringatan **Play Protect**, pilih **Detail lainnya → Tetap instal**. Peringatan ini normal untuk aplikasi di luar Play Store.
5. Buka aplikasinya, sambungkan Wi-Fi, lalu beri nama agent-mu.

> **Syarat:** Android 10 atau lebih baru. Izinkan akses lokasi/perangkat sekitar agar pemindaian Wi-Fi berfungsi.

---

## 🚀 Coba tanpa perangkat keras

Tidak punya ESP32 atau smart TV? Semua fitur utama tetap bisa dicoba:

1. Buka tab **Gadget → Pairing perangkat baru → Tambah paket demo**. Lampu, kipas, AC, CCTV, dan sensor virtual akan ditambahkan.
2. Buka **Setelan**, lalu aktifkan **Mode simulasi**.
3. Di tab **Domi**, geser slider suhu dan cahaya, atau pilih skenario (*Gerah*, *Gelap*, *Rumah kosong*, *Sensor error*). Perhatikan Domi mengambil keputusan secara otomatis.

---

## 🛠️ Teknologi

- **Kotlin** + **Jetpack Compose** (Material 3)
- **Google Gemini API** untuk chatbot
- **Protokol Google Cast v2** dan **Android TV Remote v2**, diimplementasikan langsung tanpa library tambahan
- **Spotify Web API** (OAuth PKCE)
- **NSD/mDNS, SSDP**, dan pemindaian TCP untuk menemukan perangkat
- **ESP32** sebagai node sensor dan aktuator (HTTP)

---

## ❓ Pertanyaan umum

**Kenapa perangkat rumahku tidak muncul saat dipindai?**
Pastikan HP dan perangkat berada di Wi-Fi yang sama. Jaringan tamu atau hotspot dengan *isolasi klien* memblokir komunikasi antarperangkat.

**Remote TV tidak bisa pairing?**
Remote D-pad hanya untuk **Android TV / Google TV**. Chromecast biasa atau TV yang hanya mendukung Cast bisa dikontrol lewat tab **Media · Cast**.

**Chat Domi tidak menjawab?**
Domi butuh koneksi internet. Kuota AI versi pameran juga terbatas, jadi jika sedang habis, coba lagi beberapa saat kemudian.

---

<div align="center">

Dibuat oleh **Nabil Gani Ibrahim**
Universitas Bhayangkara Jakarta Raya · 2026

</div>
