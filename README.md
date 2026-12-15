# Kirana

Kirana adalah client Minecraft Java Edition 26.3 yang ringan, ditulis dengan Rust. Halaman ini hanya
berisi file pemasang; unduh dari bagian **Releases** di kanan.

## Windows

1. Unduh `Kirana-Setup-<versi>.exe` dari Releases terbaru.
2. Jalankan. Kalau Windows menampilkan **"Windows protected your PC"** (SmartScreen), klik
   **More info → Run anyway**. Peringatan ini muncul karena pemasang belum ditandatangani sertifikat
   berbayar, bukan karena berbahaya.
3. Pemasang tidak meminta hak administrator; Kirana dipasang untuk pengguna ini saja.
4. Buka Kirana, isi nama, lalu tekan **MAIN**. Pertama kali, Kirana mengunduh sendiri file
   Minecraft (dari Mojang), mesin game Kirana dan Java (sekitar 1,2 GB, beberapa menit).

**Kebutuhan:** Windows 10 atau 11 (64-bit), kartu grafis yang mendukung DirectX 12 atau Vulkan,
RAM 8 GB (16 GB disarankan), ruang kosong ±3 GB.

Dunia, setelan, dan data game tersimpan di `%APPDATA%\kirana` dan tidak ikut terhapus saat
Kirana di-uninstall.

## Kalau ada masalah

Kalau game berhenti mendadak, Kirana menawarkan **Kirim laporan** saat dibuka lagi: laporan itu
(tanpa kata sandi atau token) sampai ke kami supaya bisa diperbaiki. Kirana juga bertanya sekali
apakah boleh mengirim ringkasan performa (FPS, GPU, CPU, RAM) untuk membantu membuatnya lebih
cepat; bisa dimatikan di Pengaturan.

Kirana adalah proyek penggemar, tidak terkait dengan Mojang Studios atau Microsoft. Mesin gamenya
adalah versi ubahan dari [Horizon](https://github.com/horizon-rust/horizon) (LGPL-3.0-or-later);
kode perubahannya ada di [ClairePopol/kirana-mesin](https://github.com/ClairePopol/kirana-mesin).
