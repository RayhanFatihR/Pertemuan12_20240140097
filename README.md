# TimelineApp - Aplikasi Web untuk Menampilkan Foto

Aplikasi web Flask untuk menampilkan foto dalam format timeline/galeri yang responsif dan menarik.

![TimelineApp Banner](static/images/banner.jpg "TimelineApp - Galeri Foto Timeline")

## 📋 Fitur

- ✅ Antarmuka web modern dengan Bootstrap 5
- ✅ Tampilan responsif untuk berbagai ukuran layar
- ✅ Autentikasi pengguna dengan session
- ✅ Galeri foto timeline
- ✅ Styling kustom untuk tampilan optimal

## 📁 Struktur Proyek

```
Pertemuan10/
├── gabungan.py           # File utama aplikasi Flask
├── web02.py              # Alternatif aplikasi Flask
├── virus.py              # File tambahan
├── README.md             # File dokumentasi ini
├── static/
│   └── css/
│       └── styles.css    # Stylesheet kustom
└── templates/
    └── index.html        # Template halaman utama
```

## � Preview Aplikasi

![Screenshot Halaman Utama](photo/SS.png "Halaman Utama TimelineApp")

![Preview Galeri Foto](static/images/gallery-preview.jpg "Preview Galeri Foto")

## � Cara Menjalankan Aplikasi

### 1. Instalasi Dependencies
```bash
pip install flask
```

### 2. Jalankan Aplikasi
```bash
python gabungan.py
```

Aplikasi akan berjalan di: `http://localhost:5000`

## 🔧 Konfigurasi

### Path Database
Database SQLite akan disimpan di lokasi:
```
database.db
```

### Secret Key
Aplikasi menggunakan secret key untuk enkripsi session:
```python
app.secret_key = 'skenario_laten'
```

## 📝 Catatan Penggunaan

1. **Penamaan File**: Gunakan nama file tanpa spasi untuk menghindari masalah path
2. **Format Foto**: Gunakan format foto umum seperti JPG, PNG, WEBP
3. **Ukuran Foto**: Optimalkan ukuran file foto agar loading lebih cepat
4. **Folder Static**: Pastikan folder `static/images/` sudah dibuat sebelum menambah foto

### Contoh Foto di Galeri
![Foto Contoh 1](static/images/foto1.jpg "Foto Contoh 1")
![Foto Contoh 2](static/images/foto2.jpg "Foto Contoh 2")
![Foto Contoh 3](static/images/foto3.jpg "Foto Contoh 3")

## 🌐 URL Routes

| Route | Metode | Deskripsi |
|-------|--------|-----------|
| `/` | GET | Halaman utama dengan galeri foto |
| `/logout` | GET | Logout pengguna |

## 📦 Requirements

```
Flask==2.3.0
```

## 💡 Tips Tambahan

- Gunakan tool online untuk mengoptimalkan ukuran foto sebelum upload
- Implementasikan lazy loading untuk performa lebih baik
- Pertimbangkan menggunakan CDN untuk menyimpan foto dalam jumlah banyak

## 🤝 Kontribusi

Silakan modifikasi sesuai kebutuhan Anda.

## 📄 Lisensi

Project ini dibuat untuk tujuan pembelajaran.

---

**Dibuat pada**: 13 Mei 2026  
**Versi**: 1.0
