# Document Center v2.0 – Enterprise Approval & eSign

![Document Center](https://img.shields.io/badge/version-2.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

Sistem manajemen dokumen berbasis web dengan fitur approval workflow dan electronic signature (eSign). Aplikasi ini dirancang untuk membantu organisasi dalam mengelola dokumen SOP, kebijakan, prosedur, dan dokumen internal lainnya dengan proses persetujuan yang terstruktur.

## ✨ Fitur Utama

### 📄 Manajemen Dokumen
- **CRUD Dokumen Lengkap** - Tambah, edit, lihat, dan kelola dokumen
- **Kategorisasi** - SOP, Prosedur, Kebijakan, Internal Memo, Peraturan Perusahaan
- **Versioning** - Pelacakan versi dokumen
- **Status Management** - Draft, Active, Obsolete
- **Tagging & Search** - Pencarian cepat dengan tag dan filter

### ✅ Approval Workflow
- **Multi-Level Approval** - Workflow approval bertingkat sesuai role
- **Customizable Workflow** - Konfigurasi workflow per kategori dokumen
- **Approval Queue** - Antrian dokumen yang menunggu persetujuan
- **Real-time Status** - Tracking status approval secara real-time
- **Role-based Access** - Akses berdasarkan role pengguna

### ✍️ Electronic Signature (eSign)
- **Digital Signature** - Tanda tangan elektronik untuk dokumen
- **PIN/OTP Simulation** - Simulasi autentikasi untuk eSign
- **Audit Trail** - Pencatatan lengkap siapa dan kapan menandatangani
- **Signature ID** - ID unik untuk setiap tanda tangan

### 📊 Dashboard & Reporting
- **Dashboard Interaktif** - Statistik dokumen dan approval
- **Activity Log** - Log aktivitas lengkap semua aksi
- **Recent Documents** - Dokumen terbaru yang diupdate
- **Analytics** - Analisis dokumen yang disetujui dalam 30 hari terakhir

### 🎨 User Interface
- **Modern Design** - UI modern dengan glassmorphism effect
- **Dark/Light Mode** - Toggle tema gelap dan terang
- **Responsive** - Tampilan optimal di desktop dan mobile
- **Smooth Animations** - Animasi halus untuk UX yang lebih baik

## 🚀 Demo

<img width="1588" height="781" alt="image" src="https://github.com/user-attachments/assets/e162d249-38eb-42fe-a53a-7cfc86285438" />


Buka file `index.html` di browser modern untuk mencoba aplikasi.

## 📋 Persyaratan

- Browser modern (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- LocalStorage support

## 🔧 Instalasi

1. Clone repository ini:
```bash
git clone https://github.com/username/document-center.git
```

2. Buka folder project:
```bash
cd document-center
```

3. Buka `index.html` di browser:
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Atau gunakan live server untuk development:
```bash
# Jika menggunakan VS Code Live Server
# Klik kanan pada index.html > Open with Live Server
```

## 📖 Cara Penggunaan

### 1. Setup User & Role
- Buka menu **Users & Role**
- Set nama dan role user aktif (Admin, HR, IT, Manager, Director, dll)
- Role menentukan akses approval dan menu admin

### 2. Konfigurasi Workflow
- Buka menu **Workflow Setup**
- Pilih kategori dokumen
- Tentukan urutan role approval (contoh: HR, Manager, Director, CISO)
- Simpan workflow

### 3. Tambah Dokumen
- Klik **Tambah Dokumen** atau menu **Form Dokumen**
- Isi informasi dokumen (judul, nomor, kategori, departemen, dll)
- Simpan dokumen

### 4. Submit for Approval
- Edit dokumen yang ingin diajukan
- Ubah status menjadi **Active**
- Klik **Submit for Approval**
- Workflow akan otomatis dimulai

### 5. Approve/Reject Dokumen
- Buka menu **Approval Queue**
- Lihat dokumen yang menunggu approval sesuai role Anda
- Klik dokumen untuk melihat detail
- Approve atau Reject sesuai kebutuhan

### 6. eSign Dokumen
- Buka detail dokumen
- Klik tombol **eSign**
- Masukkan PIN/OTP (simulasi)
- Tanda tangan elektronik akan tercatat

## 🗂️ Struktur Data

Data disimpan di **localStorage** browser dengan struktur:

```javascript
{
  documents: [],      // Array dokumen
  workflows: {},      // Konfigurasi workflow per kategori
  currentUser: {},    // User dan role aktif
  activityLog: [],    // Log aktivitas
  settings: {}        // Pengaturan aplikasi
}
```

## 💾 Export & Import Data

### Export Data
- Buka menu **Pengaturan**
- Klik **Export Data**
- File JSON akan terdownload

### Import Data
- Buka menu **Pengaturan**
- Klik **Import Data (Replace)**
- Pilih file JSON yang sudah di-export
- Data akan menggantikan data lokal

### Reset Data
- Buka menu **Pengaturan**
- Klik **Reset Semua Data**
- Data akan dihapus dan diisi dengan contoh dummy

## 🎨 Kustomisasi

### Mengubah Nama Perusahaan
1. Buka menu **Pengaturan**
2. Ubah **Nama Perusahaan**
3. Simpan pengaturan

### Mengubah Logo
1. Buka menu **Pengaturan**
2. Masukkan **Logo URL**
3. Simpan pengaturan

### Tema
Toggle dark/light mode dengan tombol tema di topbar atau menu pengaturan.

## 🔐 Keamanan

⚠️ **PENTING**: Aplikasi ini adalah **demo/prototype** yang menyimpan data di localStorage browser.

Untuk production:
- Implementasikan backend dengan database
- Tambahkan autentikasi & authorization yang proper
- Gunakan HTTPS
- Implementasikan enkripsi untuk data sensitif
- Gunakan real eSign service provider

## 🛠️ Teknologi

- **HTML5** - Struktur aplikasi
- **CSS3** - Styling dengan custom properties & animations
- **Vanilla JavaScript** - Logic aplikasi tanpa framework
- **Font Awesome 6.6.0** - Icon library
- **Google Fonts (Inter)** - Typography
- **LocalStorage API** - Data persistence

## 📱 Browser Support

| Browser | Version |
|---------|---------|
| Chrome  | ≥ 90    |
| Firefox | ≥ 88    |
| Safari  | ≥ 14    |
| Edge    | ≥ 90    |

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

## 📧 Kontak

Untuk informasi lebih lanjut atau mendapatkan **aplikasi full-featured**:

- **Email**: cs@tambak7.com
- **WhatsApp**: 085121223535

## 🙏 Acknowledgments

- [Font Awesome](https://fontawesome.com) - Icon library
- [Google Fonts](https://fonts.google.com) - Typography
- Inspirasi dari berbagai sistem DMS enterprise

---

**Document Center v2.0** - Built with ❤️ for better document management
