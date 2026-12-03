# Lucky Number – Meet Your Jury
Grand Final Duta Kampus Politala 2026.

- `operator.html` – panel kontrol (pilih angka, reveal, riwayat, undo/reset, pengaturan)
- `display.html` – tampilan bersih untuk monitor acara (F / klik dua kali = fullscreen)
- `index.html` – halaman awal

Kedua halaman tersinkron lewat localStorage + BroadcastChannel, jadi harus dibuka di browser yang sama pada satu komputer. Pembagian juri hanya ada di halaman operator; display baru menerima nama juri saat reveal.
