# 🌱 AmarTaniFinal

**AmarTaniFinal** adalah aplikasi **e-commerce berbasis Laravel (Bagisto)** yang berfokus pada penjualan **produk pertanian** seperti pupuk, hasil tani, dan kebutuhan agribisnis lainnya.  
Project ini dikembangkan sebagai **projek akhir** sekaligus **implementasi konsep technopreneurship & digitalisasi UMKM pertanian**.

---

## 🚀 Fitur Utama

- 🛒 Sistem E-Commerce (produk, kategori, checkout)
- 👤 Manajemen User (Admin & Customer)
- 📦 Manajemen Produk & Stok
- 🧾 Riwayat Transaksi
- 🌐 Multi Bahasa (default Bagisto)
- 🔐 Autentikasi & Authorization
- 📱 Responsive Design

---

## 🛠️ Teknologi yang Digunakan

- **Backend** : Laravel 10 / 11  
- **E-Commerce Framework** : Bagisto  
- **Frontend** : Blade, Vite, Tailwind / Bootstrap  
- **Database** : MySQL  
- **Version Control** : Git & GitHub  

---

## 📂 Struktur Project (Ringkas)

AmarTaniFinal/
├── app/
├── config/
├── database/
├── packages/
├── public/
├── resources/
├── routes/
├── storage/
├── .env.example
├── composer.json
└── README.md


---

## ⚙️ Cara Instalasi & Menjalankan Project

### 1️⃣ Clone Repository
```bash
git clone https://github.com/azkiaalhikamm/AmarTaniFinal.git
cd AmarTaniFinal


cp .env.example .env
php artisan key:generate

DB_DATABASE=amar_tani
DB_USERNAME=root
DB_PASSWORD=

php artisan migrate --seed

php artisan serve
npm run dev

http://127.0.0.1:8000




