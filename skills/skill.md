# 🛠️ Rencana Eksekusi Projek & Struktur Kode Jasa Web E-commerce

Dokumen ini berfungsi sebagai peta jalan (*roadmap*) teknis dan arsitektur kode untuk membangun website jasa pembuatan toko online. Gaya desain mengacu penuh pada estetika minimalis, bersih (*clean layout*), menggunakan tipografi sans-serif modern, serta sistem tab navigasi adaptif sesuai preferensi yang Anda tentukan.

---

## 🗂️ 1. Struktur Arsitektur File Projek

Kelola seluruh file di dalam satu folder induk agar proses unggah data (*deploy*) ke **Netlify** dapat langsung berjalan otomatis tanpa galat struktur.

```text
├── index.html                  # Halaman Utama (Skala Nasional: Fokus Jasa Web E-commerce)
├── jasa-website-bogor.html      # Landing Page SEO Lokal (Fokus Target UMKM & Pebisnis Bogor)
├── css/
│   └── style.css               # Kode Desain Utama (Tata letak, warna, tipografi, responsivitas)
└── blog/
    ├── index.html              # Halaman Feed Utama Blog
    ├── kenapa-brand-besar-pindah-ke-website.html
    ├── biaya-marketplace-mencekik-seller.html
    ├── pentingnya-multi-channel-penjualan-website.html
    └── solusi-website-katalog-whatsapp.html
```

---

## 🌐 2. Kode Dokumen Utama HTML (`index.html`)

Salin seluruh blok kode di bawah ini ke dalam file `index.html`. Kode ini sudah mengintegrasikan optimasi SEO dasar, pemanggilan *Google Fonts* modern (Plus Jakarta Sans), serta arsitektur komponen kartu harga yang presisi.

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jasa Pembuatan Website E-commerce & Toko Online Profesional</title>
    <meta name="description" content="Pilih paket website toko online dan e-commerce terbaik untuk bisnis Anda. Transparan, cepat, ramah SEO, dan tanpa biaya tersembunyi.">
    
    <!-- Integrasi Desain Eksternal -->
    <link rel="stylesheet" href="css/style.css">
    
    <!-- Google Fonts: Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
</head>
<body>

    <!-- SECTION PRICING -->
    <section class="pricing-section">
        <div class="container">
            
            <!-- Komponen Teks Judul -->
            <div class="pricing-header">
                <h2>Investasi Tepat untuk Bisnis Digital Anda</h2>
                <p>Pilih paket yang paling sesuai dengan kebutuhan Anda. Semua harga transparan, tanpa biaya tersembunyi.</p>
            </div>

            <!-- Komponen Navigasi Tab Filter (Gaya Kapsul/Pill) -->
            <div class="tab-container">
                <button class="tab-btn">Landing Page</button>
                <button class="tab-btn">Company Profile</button>
                <button class="tab-btn">Travel & Tour</button>
                <button class="tab-btn active">Toko Online</button>
                <button class="tab-btn">Aplikasi Kustom</button>
                <button class="tab-btn">Add-Ons & Server</button>
            </div>

            <!-- Komponen Grid Kartu Paket -->
            <div class="pricing-grid">
                
                <!-- Kartu Paket: Basic -->
                <div class="price-card">
                    <h3 class="package-name">Basic</h3>
                    <p class="package-desc">Langkah pertama untuk membawa produk Anda ke pasar online tanpa kompleksitas sistem.</p>
                    <div class="package-price">Rp2.250.000</div>
                    <ul class="feature-list">
                        <li><span class="check-icon">✓</span> Katalog Produk Simpel (20 Produk)</li>
                        <li><span class="check-icon">✓</span> Tombol Beli via WhatsApp</li>
                        <li><span class="check-icon">✓</span> Banner Promo & Testimoni</li>
                    </ul>
                </div>

                <!-- Kartu Paket: Pro (Penanda Rekomendasi/Terpopuler) -->
                <div class="price-card popular">
                    <div class="badge">Paling Diminati</div>
                    <h3 class="package-name">Pro</h3>
                    <p class="package-desc">Toko online canggih dengan fitur manajemen produk dan pengalaman belanja yang mudah.</p>
                    <div class="package-price">Rp5.400.000</div>
                    <ul class="feature-list">
                        <li><span class="check-icon">✓</span> Katalog Dinamis (100+ Produk)</li>
                        <li><span class="check-icon">✓</span> Filter & Search Produk</li>
                        <li><span class="check-icon">✓</span> Checkout via WhatsApp</li>
                    </ul>
                </div>

                <!-- Kartu Paket: Elite -->
                <div class="price-card">
                    <h3 class="package-name">Elite</h3>
                    <p class="package-desc">Solusi e-commerce profesional dengan performa tinggi dan sistem pembayaran otomatis.</p>
                    <div class="package-price">Rp10.800.000</div>
                    <ul class="feature-list">
                        <li><span class="check-icon">✓</span> Sistem E-commerce Lengkap</li>
                        <li><span class="check-icon">✓</span> Payment Gateway & Hitung Ongkir Otomatis</li>
                    </ul>
                </div>

            </div>

        </div>
    </section>

</body>
</html>
```

---

## 🎨 3. Kode Lembar Gaya CSS (`css/style.css`)

Salin seluruh parameter pengaturan gaya berikut ke dalam file `css/style.css`. Kode CSS ini telah dioptimalkan agar responsif di perangkat seluler dan menggunakan struktur *CSS Grid*.

```css
/* --- Aturan Reset Dasar --- */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Plus Jakarta Sans', sans-serif;
}

body {
    background-color: #f8fafc; /* Latar dasar abu-abu netral sangat terang */
    color: #1e293b;
    padding: 80px 0;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
}

/* --- Judul & Sub-judul Atas --- */
.pricing-header {
    text-align: center;
    margin-bottom: 40px;
}

.pricing-header h2 {
    font-size: 2.25rem;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 16px;
    letter-spacing: -0.025em;
}

.pricing-header p {
    color: #64748b;
    font-size: 1.1rem;
    max-width: 650px;
    margin: 0 auto;
    line-height: 1.6;
}

/* --- Area Navigasi Tab Filter --- */
.tab-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 56px;
}

.tab-btn {
    background-color: #f1f5f9;
    border: 1px solid transparent;
    color: #475569;
    padding: 10px 22px;
    font-size: 0.95rem;
    font-weight: 500;
    border-radius: 100px;
    cursor: pointer;
    transition: all 0.25s ease-in-out;
}

.tab-btn:hover {
    background-color: #e2e8f0;
    color: #0f172a;
}

/* Kondisi Gaya saat Tombol Aktif */
.tab-btn.active {
    background-color: #0f172a;
    color: #ffffff;
}

/* --- Grid & Arsitektur Kartu --- */
.pricing-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 32px;
    align-items: stretch;
}

.price-card {
    background-color: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    padding: 40px 32px;
    position: relative;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.02), 0 2px 4px -1px rgba(0, 0, 0, 0.02);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.price-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.05), 0 10px 10px -5px rgba(0, 0, 0, 0.02);
}

/* Pembeda Visual Kartu Populer */
.price-card.popular {
    border: 2px solid #2563eb; /* Aksen tepi biru tipis */
}

/* Elemen Penanda Badge */
.badge {
    position: absolute;
    top: 24px;
    right: 24px;
    background-color: #0f172a;
    color: #ffffff;
    font-size: 0.75rem;
    font-weight: 600;
    padding: 6px 14px;
    border-radius: 100px;
}

/* Elemen Tipografi Internal Kartu */
.package-name {
    font-size: 1.5rem;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 12px;
}

.package-desc {
    color: #64748b;
    font-size: 0.95rem;
    line-height: 1.5;
    margin-bottom: 32px;
    min-height: 48px; /* Menyelaraskan batas bawah paragraf teks */
}

.package-price {
    font-size: 2.25rem;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 32px;
    border-bottom: 1px solid #f1f5f9;
    padding-bottom: 24px;
    letter-spacing: -0.02em;
}

/* Elemen Daftar Fitur Layanan */
.feature-list {
    list-style: none;
}

.feature-list li {
    color: #334155;
    font-size: 0.95rem;
    margin-bottom: 16px;
    display: flex;
    align-items: center;
}

.check-icon {
    color: #10b981; /* Representasi ikon centang hijau */
    font-weight: 700;
    margin-right: 12px;
}

/* --- Media Queries (Adaptasi Layar Kecil) --- */
@media (max-width: 768px) {
    body {
        padding: 48px 0;
    }
    
    .pricing-header h2 {
        font-size: 1.75rem;
    }
    
    .pricing-grid {
        grid-template-columns: 1fr;
    }
}
```
