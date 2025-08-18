# 🚀 Fetch JSON

> **Aplikasi CRUD dengan Vue.js & Express.js**  
> *Dibuat dengan ❤️ oleh [Naufal Dzakwan](https://github.com/vl30)*

---

## 📋 Deskripsi Proyek

**Fetch JSON** adalah aplikasi web full-stack yang mendemonstrasikan implementasi operasi CRUD (Create, Read, Update, Delete) menggunakan teknologi modern. Proyek ini menggabungkan kekuatan Vue.js untuk frontend yang responsif dengan Express.js sebagai backend API yang robust.

### ✨ Fitur Utama

- 🎨 **Interface Modern**: Dibangun dengan Vue.js dan Bootstrap untuk tampilan yang responsif
- ⚡ **API RESTful**: Backend Express.js yang cepat dan efisien
- 💾 **Database JSON**: Penyimpanan data sederhana menggunakan file JSON
- 🔄 **CRUD Lengkap**: Create, Read, Update, dan Delete data dengan mudah
- 📱 **Responsive Design**: Tampilan yang optimal di semua device

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| **Frontend** | ![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white) |
| **Backend** | ![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white) |
| **Database** | ![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white) |

---

## 🚀 Instalasi dan Setup

### 📋 Prerequisites

Pastikan sistem Anda telah terinstall:
- Node.js (versi 20.x atau lebih baru)
- npm (biasanya sudah termasuk dengan Node.js)
- Git (optional)

### 1️⃣ Instalasi Node.js

#### 🪟 Windows

1. **Download Node.js**
   ```
   Kunjungi: https://nodejs.org/
   Download versi LTS (Long Term Support)
   ```

2. **Install Node.js**
   - Jalankan file installer `.msi` yang telah didownload
   - Ikuti wizard instalasi dengan klik "Next" hingga selesai
   - Pastikan checklist "Add to PATH" tercentang

3. **Verifikasi Instalasi**
   ```cmd
   # Buka Command Prompt dan jalankan:
   node --version
   npm --version
   ```

#### 🐧 Linux (Ubuntu/Debian)

1. **Update Package Manager**
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

2. **Install Node.js via NodeSource**
   ```bash
   # Install curl jika belum ada
   sudo apt install -y curl
   
   # Download dan setup NodeSource repository
   curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
   
   # Install Node.js
   sudo apt install -y nodejs
   ```

3. **Verifikasi Instalasi**
   ```bash
   node --version
   npm --version
   ```

### 2️⃣ Clone Repository

```bash
# Clone repo
git clone https://github.com/vl30/fetch

# Masuk ke direktori/folder proyek
cd fetch-json
```

### 3️⃣ Setup Backend (Express.js) dan Frontend (Vue.js)

```bash
#Sebelum mengikuti langkah langkah di bawah ini, setelah buka folder proyek buka terlebih dahulu terminal di vscode

#Pertama tama setalah masuk ke terminal di vscode nya instal module terlebih dahulu
npm i

#Setelah selesai, lalu jalankan backend nya dahulu
node backend/server.js

#Setelah selesai, lalu jalankan frontend nya
npm run dev

Server backend akan berjalan di port :3301
Dan untuk frontend akan berjalan di port :5173
```

---

## 📁 Struktur Proyek secara singkat

```
fetch-json/
├── 📂 backend/
│   ├── 📄 server.js           # Index backend
│   ├── 📂 db/
│   │   └── 📄 ...             # Database JSON
│── 📂 src/
│   │── 📄 Dashboard.js
│   │── 📄 Login.js
│   │── 📄 Register.js
│   │── 📄 App.vue   
│   │   └── 📂 components/
│   │       ├── 📄 Dashboard.vue  
│   │       ├── 📄 Login.vue  
│   │       └── 📄 Register.vue 
│   └── 📂 public/
│       └── 📄 index.html     # Template HTML
│── 📄 package.json           # Package nya
└── 📄 README.md             # Dokumentasi ini

```

---

### 🔧 API Endpoints (contoh)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| `GET` | `/api/jawal` | Mengambil semua data jawal |
| `GET` | `/api/jadwal/:id` | Mengambil data jadwal berdasarkan ID |
| `POST` | `/api/jadwal` | Membuat data jadwal baru |
| `PUT` | `/api/jadwal/:id` | Mengupdate data jadwal berdasarkan ID |
| `DELETE` | `/api/jadwal/:id` | Menghapus data jadwal berdasarkan ID |

## 🤝 Kontribusi

Kontribusi sangat diterima! Berikut cara berkontribusi:

1. **Fork** repository ini
2. **Create** branch fitur baru (`git checkout -b fitur-amazing`)
3. **Commit** perubahan (`git commit -m 'Menambah fitur amazing'`)
4. **Push** ke branch (`git push origin fitur-amazing`)
5. **Create** Pull Request

---

## 🙏 Ucapan terima kasih untuk:

- 💙 **Vue.js Team** - untuk framework frontend yang amazing
- 💚 **Express.js Team** - untuk framework backend yang powerful
- 🎨 **Bootstrap Team** - untuk styling yang beautiful
- 🌟 **Open Source Community** - untuk inspirasi dan dukungan

---

<div align="center">

### ⭐ Jika proyek ini membantu, jangan lupa kasih star ya! ⭐

**Made with 💻 and ☕ by Naufal Dzakwan**

</div>
