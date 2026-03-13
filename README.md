# Text Encoder/Decoder

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-stable-green.svg)

🔐 **Transformasi teks dengan berbagai metode encoding dan enkripsi dalam satu aplikasi web yang modern dan elegan.**

Aplikasi web single-file yang memungkinkan Anda untuk meng-encode dan decode teks menggunakan 12+ metode berbeda, dari basic encoding seperti Binary dan Hexadecimal hingga cipher klasik seperti Caesar dan ROT13, serta fungsi hash kriptografis SHA-256 dan SHA-1.

---

## ✨ Fitur Utama

- 🎨 **Desain Modern** - Dark theme dengan animasi smooth dan gradient accent
- ⚡ **Real-time Processing** - Encode/decode instan tanpa delay
- 📱 **Responsive Design** - Bekerja sempurna di desktop, tablet, dan mobile
- 🔧 **12+ Metode** - Dukungan untuk berbagai encoding dan cipher methods
- 📋 **One-Click Copy** - Salin hasil ke clipboard dengan satu klik
- 🔄 **Swap Function** - Tukar input dan output dengan mudah
- ⌨️ **Keyboard Shortcuts** - Ctrl+Enter untuk encode, Ctrl+Shift+Enter untuk decode
- ♿ **Accessible** - Mendukung reduced motion dan focus indicators
- 🚀 **No Build Required** - Langsung pakai, tidak perlu install dependencies

---

## 📋 Metode yang Didukung

### Basic Encoding
| Metode | Deskripsi | Decode |
|--------|-----------|--------|
| **Binary** | Konversi ke representasi binary 8-bit (0 dan 1) | ✅ Ya |
| **Hexadecimal** | Konversi ke format heksadesimal (0-9, A-F) | ✅ Ya |
| **ASCII Code** | Tampilkan kode ASCII desimal per karakter | ✅ Ya |
| **Unicode** | Unicode code points (U+XXXX) untuk semua karakter | ✅ Ya |

### Text Encoding
| Metode | Deskripsi | Decode |
|--------|-----------|--------|
| **Base64** | Encoding untuk transfer data biner via text | ✅ Ya |
| **URL Encoding** | Encode karakter khusus untuk URL (%XX) | ✅ Ya |
| **HTML Entity** | Konversi karakter ke entity HTML (&#xxx;) | ✅ Ya |

### Cipher / Transformation
| Metode | Deskripsi | Decode |
|--------|-----------|--------|
| **Caesar Cipher** | Cipher klasik dengan shift huruf custom | ✅ Ya |
| **ROT13** | Caesar cipher dengan shift tetap 13 | ✅ Ya (sama) |
| **Reverse Text** | Balik urutan karakter | ✅ Ya (sama) |

### Hash (One-Way)
| Metode | Deskripsi | Decode |
|--------|-----------|--------|
| **SHA-256** | Hash kriptografis 256-bit (64 karakter hex) | ❌ Tidak |
| **SHA-1** | Hash kriptografis 160-bit (40 karakter hex) | ❌ Tidak |

---

## 🚀 Cara Penggunaan

### Quick Start

1. **Buka aplikasi** - Buka file `index.html` di browser modern (Chrome, Firefox, Edge, Safari)
2. **Masukkan teks** - Ketik atau paste teks yang ingin di-encode/di-decode di kolom "Input Text"
3. **Pilih metode** - Pilih metode encoding/decoding dari dropdown
4. **Klik Encode/Decode** - Tekan tombol yang sesuai atau gunakan keyboard shortcut
5. **Salin hasil** - Klik "Copy" untuk menyalin hasil ke clipboard

### Keyboard Shortcuts

| Shortcut | Aksi |
|----------|------|
| `Ctrl + Enter` | Encode teks |
| `Ctrl + Shift + Enter` | Decode teks |

### Contoh Penggunaan

**Encode ke Binary:**
```
Input: "Hello"
Method: Binary
Output: "01001000 01100101 01101100 01101100 01101111"
```

**Decode dari Base64:**
```
Input: "SGVsbG8gV29ybGQh"
Method: Base64
Output: "Hello World!"
```

**Caesar Cipher (Shift 3):**
```
Input: "ABC"
Method: Caesar Cipher (Shift: 3)
Output: "DEF"
```

---

## 🛠️ Tech Stack

- **HTML5** - Semantic markup dengan accessibility features
- **CSS3** - Custom properties, gradients, animations
- **Vanilla JavaScript** - ES6+ modern syntax, no frameworks
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Google Fonts** - JetBrains Mono + Space Grotesk

### Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Edge 90+
- ✅ Safari 14+

---

## 📁 Struktur Project

```
text-encoder-decoder/
├── index.html          # Main application (single-file)
├── README.md           # Dokumentasi (file ini)
├── LICENSE             # MIT License
└── .gitignore          # Git ignore rules
```

---

## 🌐 Deployment

Aplikasi ini adalah **static single-file HTML**, sehingga sangat mudah untuk di-deploy:

### Vercel (Recommended)

1. Push repository ke GitHub
2. Login ke [Vercel](https://vercel.com)
3. Import repository GitHub Anda
4. Deploy otomatis!

### Netlify

1. Login ke [Netlify](https://netlify.com)
2. Drag & drop folder project atau connect GitHub
3. Deploy selesai dalam hitungan detik

### GitHub Pages

1. Buka repository GitHub
2. Settings → Pages
3. Pilih branch `main` dan folder `/ (root)`
4. Save dan tunggu beberapa menit

**Tidak perlu build command atau konfigurasi khusus!**

---

## 🔒 Keamanan & Privasi

- ✅ **100% Client-Side** - Semua processing dilakukan di browser Anda
- ✅ **No Server** - Tidak ada data yang dikirim ke server
- ✅ **No Tracking** - Tidak ada analytics atau tracking scripts
- ✅ **No Cookies** - Tidak menyimpan data lokal

**Catatan:** Untuk fungsi hash (SHA-256, SHA-1), hasil adalah one-way dan tidak dapat di-decode kembali.

---

## 📄 License

Project ini dilisensikan di bawah **MIT License** - lihat file [LICENSE](LICENSE) untuk detail lengkap.

### Ringkasan License

✅ **Boleh:**
- Menggunakan untuk keperluan pribadi
- Menggunakan untuk keperluan komersial
- Memodifikasi code
- Mendistribusikan
- Menggunakan dalam project pribadi/komersial

⚠️ **Kondisi:**
- Sertakan copyright notice dan license notice pada semua copies

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Jika Anda menemukan bug atau memiliki ide fitur baru:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buka Pull Request

---

## 🙏 Acknowledgments

- [Tailwind CSS](https://tailwindcss.com) - Utility-first CSS framework
- [Google Fonts](https://fonts.google.com) - JetBrains Mono & Space Grotesk
- [Crypto Web API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) - Untuk fungsi hash

---

## 📬 Contact

**Author:** Ikyletwar

**GitHub:** [@Ikyletwar](https://github.com/Ikyletwar)

**Repository:** [github.com/Ikyletwar/text-encoder-decoder](https://github.com/Ikyletwar/text-encoder-decoder)

---

<div align="center">

**Made with ❤️ by Ikyletwar**

Jika project ini bermanfaat, jangan lupa kasih ⭐️ ya!

</div>
