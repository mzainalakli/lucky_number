# Lucky Number – Meet Your Jury
Grand Final Duta Kampus Politala 2026.

- `operator.html` – panel kontrol (pilih angka, reveal, riwayat, undo/reset, pengaturan)
- `display.html` – tampilan bersih untuk monitor acara (F / klik dua kali = fullscreen)
- `index.html` – halaman awal

Sinkronisasi:
- **Beda perangkat/browser**: lewat relay publik [ntfy.sh](https://ntfy.sh). Operator membuat *kode ruang* acak; buka tautan Display dari panel operator (atau buka `display.html` lalu isi kode ruang). Untuk relay sendiri, tambahkan `?relay=https://alamat-ntfy-anda` pada operator.html.
- **Browser yang sama**: tetap sinkron langsung lewat localStorage + BroadcastChannel (cadangan jika internet putus).
 Pembagian juri hanya ada di halaman operator; display baru menerima nama juri saat reveal.
