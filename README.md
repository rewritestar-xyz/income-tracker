# income-tracker
# 💰 Tracker Pendapatan

Aplikasi web pencatat pendapatan mingguan: **pekerjaan utama** (jam kerja fleksibel per hari + lembur) dan **freelance** (kantong yang bisa di-rename). Dilengkapi dark mode, grafik perbandingan minggu ini vs minggu lalu, dan export PDF.

> 🔗 **Demo**: `https://<username>.github.io/income-tracker/`

## ✨ Fitur

| Fitur | Keterangan |
|---|---|
| 🌙 **Dark mode** | Toggle di pojok kanan atas, tersimpan otomatis |
| 📅 **Navigasi per minggu** | Senin–Sabtu, tombol ← → |
| ⏰ **Jam kerja fleksibel** | Tiap hari bisa beda jam (0 = libur, desimal 0.5 = 30 menit) |
| 💵 **Gaji per jam** | Diatur per minggu, otomatis diwarisi minggu berikutnya |
| 🕒 **Lembur per jam** | Input jam lembur per hari, tarif diatur sendiri |
| 🎯 **Kantong freelance** | Tambah, rename, hapus |
| 📊 **Ringkasan mingguan** | Total utama, freelance, total |
| 📈 **Chart comparison** | Bar chart harian: **Minggu Ini vs Minggu Lalu** |
| 🔀 **Delta box** | "▲ Naik 15% (+Rp 500.000) dari minggu lalu" |
| 📄 **Export PDF** | Laporan mingguan lengkap + grafik |
| 💾 **Auto-save** | Ke localStorage browser |

## 🚀 Cara Pakai

1. **Buka aplikasi** di browser
2. **Set gaji/jam & lembur/jam** untuk minggu ini
3. **Isi jam kerja** per hari (mis. 8, 4, 0 untuk libur)
4. **Isi jam lembur** per hari (kalau ada)
5. **Tambah kantong freelance** — ubah namanya, isi nominal
6. **Lihat ringkasan & chart** — otomatis update
7. **Export PDF** untuk arsip mingguan

## 📝 Catatan

- Data tersimpan **lokal di browser** (localStorage) — tidak sync antar device
- Gaji/jam minggu baru otomatis inherit dari minggu terakhir yang pernah diisi
- Buka di browser yang sama agar data tetap ada
- **Backup**: gunakan Export PDF per minggu

## 🔧 Teknologi

- HTML / CSS / JavaScript murni (tanpa build step)
- [Chart.js](https://www.chartjs.org/) — grafik (CDN jsDelivr)
- [jsPDF](https://github.com/parallax/jsPDF) — export PDF (CDN)

## 📄 Lisensi

MIT — lihat [LICENSE](./LICENSE)
