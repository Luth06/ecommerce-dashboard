# Dashboard Analisis E-Commerce Olist

Aplikasi dasbor interaktif berbasis **Python, Pandas, Plotly, dan Streamlit** untuk menganalisis performa penjualan, kualitas ulasan kategori, dampak keterlambatan pengiriman, sebaran geospasial, dan segmentasi pelanggan **RFM** pada *Brazilian E-Commerce Public Dataset by Olist*.

---

## Pertanyaan Bisnis

1. Bagaimana tren pesanan dan revenue bulanan, serta kapan puncak permintaannya?
2. Kategori produk mana yang menyumbang revenue terbesar, dan mana yang skor ulasannya di bawah rata-rata platform?
3. Seberapa besar tingkat keterlambatan pengiriman per state, dan bagaimana hubungannya dengan skor ulasan pelanggan?
4. Bagaimana sebaran permintaan pembeli vs konsentrasi penjual antar-state memengaruhi waktu kirim?
5. Bagaimana profil segmen pelanggan berdasarkan **Recency, Frequency, Monetary (RFM)** untuk menentukan prioritas retensi?

---

## Dataset & Cakupan

- **Sumber:** Olist Brazilian E-Commerce Public Dataset (multi-tabel: `orders`, `order_items`, `customers`, `products`, `product_category_name_translation`, `order_reviews`, `order_payments`).
- **Dataset olahan (`main_data.csv`):** **109.872 baris item** dari **96.203 pesanan** berstatus *delivered* dan **93.096 pelanggan unik** pada periode **Januari 2017 – Agustus 2018** (20 bulan).
- **Definisi metrik di dasbor:**
  - *Revenue:* jumlah harga produk (`price`, tanpa ongkir) dalam Real Brasil (R$).
  - *Pesanan terlambat:* tanggal diterima melewati estimasi (`is_late = True`).
  - *RFM Monetary:* total belanja pelanggan (`price + freight_value`).

---

## Temuan Utama

Dari seluruh data (*semua state*, Jan 2017 – Agu 2018): total revenue produk **R$ 13,18 juta**, rata-rata nilai pesanan **R$ 137**, rata-rata review **4,16 / 5**, dan keterlambatan **8,1%**.

1. **Puncak Musiman di Black Friday:** Puncak penjualan jatuh pada **November 2017** (**R$ 987,6 ribu**, **7.288 pesanan**), lalu tren penjualan cenderung mendatar sepanjang 2018.
2. **Kategori Besar dengan Review di Bawah Rata-rata:** 10 kategori teratas menyumbang **62,5%** total revenue, dipimpin *Health Beauty* (R$ 1,23 jt; review 4,23) dan *Watches Gifts* (R$ 1,16 jt; review 4,12). Sebanyak **5 dari 10 kategori teratas** memiliki skor review di bawah rata-rata platform (4,16): *Watches Gifts* (4,12), *Bed Bath Table* (4,00), *Computers Accessories* (4,08), *Furniture Decor* (4,06), dan *Auto* (4,15).
3. **Keterlambatan Menurunkan Review Secara Tajam:** Pesanan terlambat memperoleh rata-rata review **2,57** vs **4,29** pada pesanan tepat waktu (**selisih 1,73 poin**). Berdasarkan *binning* durasi kirim, ulasan negatif (skor 1–2) melonjak dari **11,7%** (14–21 hari) menjadi **24,3%** (21–30 hari) dan **63,4%** (>30 hari, rata-rata review 2,24).
4. **Ketimpangan Lokasi Penjual vs Pembeli:** Tiga state terbesar (**SP, RJ, MG**) menyumbang **63,4%** revenue, sementara **64,4%** revenue penjual terkonsentrasi di **SP** (berbanding **38,4%** pembeli). Pengiriman lintas state memiliki median **12,8 hari** (terlambat 9,3%, review 4,09) dibanding satu state **6,5 hari** (terlambat 6,1%, review 4,27).
5. **Dominasi Pembeli Satu Kali & Segmen High-Value:** Sebanyak **97,0%** pelanggan hanya membeli 1 kali. Dua segmen *high-value* (**Promising High-Value** 15,4% dan **At Risk High-Value** 14,8%) hanya mencakup **30,2%** pelanggan namun menyumbang **55,7%** total pengeluaran.

---

## Metode Segmentasi RFM

Skor **R** (Recency) dan **M** (Monetary) dibagi menjadi kuantil **1–5** (skor lebih tinggi lebih baik), sedangkan **F** (Frequency) menggunakan binning manual (`1`, `2`, `≥ 3` pesanan) karena 97% pelanggan membeli 1 kali:

| Segmen | Aturan | % Pelanggan | % Pengeluaran |
| :--- | :--- | :---: | :---: |
| Promising High-Value | F = 1, R ≥ 4, M ≥ 4 | 15,4% | 28,2% |
| At Risk High-Value | F = 1, R ≤ 2, M ≥ 4 | 14,8% | 27,5% |
| Need Attention | F = 1, R = 3 | 19,4% | 17,8% |
| Hibernating | F = 1, R ≤ 2, M ≤ 3 | 24,2% | 10,6% |
| New Customers | F = 1, R ≥ 4, M ≤ 3 | 23,3% | 10,3% |
| Loyal Customers | F ≥ 2, R ≥ 3 | 1,9% | 3,7% |
| Dormant Repeat Buyers | F ≥ 2, R ≤ 2 | 1,1% | 1,9% |

Dasbor menyediakan filter periode dan state di sidebar serta tombol ekspor daftar segmen pelanggan ke CSV (`rfm_segments.csv`).

---

## Rekomendasi Bisnis

1. **Audit kategori ber-revenue tinggi dengan review rendah:** Prioritaskan pemeriksaan penjual, pengemasan, dan SLA pada *Bed Bath Table* (4,00), *Furniture Decor* (4,06), *Computers Accessories* (4,08), dan *Watches Gifts* (4,12).
2. **Kendalikan batas pengiriman 21 hari dan perluas sebaran gudang/penjual:** Tambah kapasitas kurir menjelang puncak November serta dorong akuisisi penjual atau *fulfillment* di luar SP (terutama RJ dan MG) untuk menekan durasi kirim lintas state.
3. **Fokus retensi pada dua segmen high-value:** Jalankan kampanye reaktivasi untuk *At Risk High-Value* (14,8% pelanggan, 27,5% pengeluaran) dan program pembelian kedua untuk *Promising High-Value* (15,4% pelanggan, 28,2% pengeluaran).

---

## Cara Menjalankan di Lokal

```bash
pip install -r requirements.txt
streamlit run dashboard.py
```

Buka browser di `http://localhost:8501`.

---

## Keterbatasan

- Analisis hanya mencakup pesanan berstatus *delivered* (pesanan dibatalkan atau belum terkirim tidak ikut dihitung).
- Hubungan keterlambatan pengiriman terhadap skor ulasan bersifat asosiasi observasional, bukan bukti kausal penuh (faktor seperti cacat produk atau deskripsi tidak sesuai tidak dipisahkan).
