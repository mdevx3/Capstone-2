# Data Analysis SaaS Amazon — Capstone Module 2
**Author / Penulis:** Darrell Lokadeva Lim

---

## English

### Background
Amazon, operating as a Software as a Service (SaaS) provider, maintains a global sales database. To sustain business growth, the company relies on various sales strategies, one of which is offering discounts. While discounts can boost sales volume, they carry the risk of eroding profit margins if applied without careful control.

### Problem Statement
The company discovered anomalies in its transaction data: some discounted orders resulted in losses. The extent of the damage was unknown, making it critical to understand **how significantly discounts affect profitability**.

### Analysis Goals
- How does discounting impact profit?
- If it does, which customer segments and products contribute most to the company's losses?

### Dataset
**Source:** [AWS SaaS Sales – Kaggle](https://www.kaggle.com/datasets/nnthanh101/aws-saas-sales)

The dataset represents transactions from a fictional B2B SaaS company (AWS-styled). Each row is one product line within an order.

| Column | Description |
|---|---|
| Row ID | Unique transaction identifier |
| Order ID | Unique order identifier |
| Order Date | Date the order was placed |
| Date Key | Numeric date representation (YYYYMMDD) |
| Contact Name | Name of the person who placed the order |
| Country | Country of the order |
| City | City of the order |
| Region | Sales region (EMEA, AMER, APJ) |
| Subregion | Sub-region (e.g., NAMER, EU-WEST) |
| Customer | Company name of the customer |
| Customer ID | Unique customer identifier |
| Industry | Customer's industry sector |
| Segment | Customer segment (SMB, Strategic, Enterprise) |
| Product | Product ordered |
| License | License key for the product |
| Sales | Total sales value of the transaction |
| Quantity | Total number of items ordered |
| Discount | Discount applied to the transaction |
| Profit | Profit earned from the transaction |

**Size:** 9,994 rows × 19 columns | No missing values | No duplicate rows

### Libraries
```
pandas | numpy | matplotlib | seaborn | missingno | scipy
```

### Methodology
1. **Data Understanding** — Profiling dimensions, data types, and descriptive statistics.
2. **Data Cleaning** — Type corrections (`Order Date` → `datetime`; `Customer ID`, `Date Key` → `str`), and subregion reassignment (e.g., Israel → MEA, EU countries properly categorised).
3. **Descriptive Analysis** — Comparing discounted vs. non-discounted transaction groups across profit, margin, and loss rate.
4. **Inferential Analysis** — D'Agostino-Pearson normality test, Mann-Whitney U test (non-parametric), and Spearman correlation.
5. **Drill-Down** — Loss breakdown by discount level, customer segment, and product.

### Key Findings

| Finding | Detail |
|---|---|
| Discount is the sole cause of losses | 100% of 1,871 loss-making transactions had a discount applied; 0% of 4,798 non-discounted transactions resulted in a loss |
| Statistically significant | Mann-Whitney U: p ≈ 0; median profit drops from $16.00 (no discount) to $3.34 (with discount); rank-biserial effect size ≈ 0.50 |
| Negative correlation | Spearman ρ = −0.54 (p ≈ 0) — higher discounts consistently yield lower profit |
| Critical threshold at 30% | Margin is +11.8% at 20% discount but turns to −10.1% at 30%; loss rate jumps from 13.7% to 91.6% |
| SMB segment most affected | Highest transaction volume + thinnest margin per transaction ($25.84) — most vulnerable to aggressive discounting |
| Top loss product | ContactMatcher: −$70,923 (more than twice the second-highest, Big Ol Database at −$30,119) |

### Recommendations
1. **Cap discounts at 20%** — discounts ≥ 30% account for ~$135K (89%) of all losses; any exception requires manager approval.
2. **Rework the SMB discount strategy** — replace deep discounts with non-margin-eroding incentives (bundling, extended trials, service tiers).
3. **Differentiate product fixes** — for ContactMatcher, Big Ol Database, and OneView, a 20% cap resolves most losses; FinanceHub loses money even at 10%–30% discounts, indicating a base pricing / cost structure problem requiring re-pricing rather than a discount cap.
4. **Implement early-warning alerts** — auto-flag transactions with discounts ≥ 30% or negative projected margins before they are finalised.

---

## Bahasa Indonesia

### Latar Belakang
Amazon, sebagai perusahaan yang menyediakan layanan *Software as a Service* (SaaS), memiliki basis data penjualan berskala global. Dalam upaya mempertahankan pertumbuhan bisnis, perusahaan menerapkan berbagai strategi penjualan, salah satunya adalah pemberian diskon. Namun strategi ini dapat menjadi bumerang jika tidak dikendalikan dengan tepat karena berisiko menggerus margin keuntungan.

### Pernyataan Masalah
Perusahaan menemukan anomali pada data transaksinya: sebagian pesanan yang diberi diskon justru menghasilkan kerugian. Karena tingkat keparahan dampaknya belum diketahui, perusahaan perlu memahami **seberapa besar pengaruh pemberian diskon terhadap profitabilitas**.

### Tujuan Analisis
- Bagaimana dampak pemberian diskon terhadap profit?
- Jika berdampak, segmen pelanggan dan produk mana yang paling memicu kerugian?

### Dataset
**Sumber:** [AWS SaaS Sales – Kaggle](https://www.kaggle.com/datasets/nnthanh101/aws-saas-sales)

Dataset ini merepresentasikan transaksi dari perusahaan SaaS B2B fiktif (bernuansa AWS). Setiap baris adalah satu lini produk dalam sebuah pesanan.

| Kolom | Keterangan |
|---|---|
| Row ID | ID unik tiap transaksi |
| Order ID | ID unik tiap pesanan |
| Order Date | Tanggal pesanan dibuat |
| Date Key | Representasi numerik tanggal (YYYYMMDD) |
| Contact Name | Nama orang yang melakukan pemesanan |
| Country | Negara tempat pesanan |
| City | Kota tempat pesanan |
| Region | Wilayah penjualan (EMEA, AMER, APJ) |
| Subregion | Sub-wilayah (mis. NAMER, EU-WEST) |
| Customer | Nama perusahaan pelanggan |
| Customer ID | ID unik pelanggan |
| Industry | Sektor industri pelanggan |
| Segment | Segmen pelanggan (SMB, Strategic, Enterprise) |
| Product | Produk yang dipesan |
| License | Kunci lisensi produk |
| Sales | Total nilai penjualan transaksi |
| Quantity | Total jumlah item dalam transaksi |
| Discount | Diskon yang diterapkan |
| Profit | Keuntungan yang diperoleh dari transaksi |

**Ukuran:** 9.994 baris × 19 kolom | Tidak ada *missing value* | Tidak ada data duplikat

### Library yang Digunakan
```
pandas | numpy | matplotlib | seaborn | missingno | scipy
```

### Metodologi
1. **Data Understanding** — Pemahaman dimensi data, tipe kolom, dan statistik deskriptif.
2. **Data Cleaning** — Koreksi tipe data (`Order Date` → `datetime`; `Customer ID`, `Date Key` → `str`) serta penyesuaian subregion (mis. Israel → MEA, pemetaan ulang negara-negara Eropa).
3. **Analisis Deskriptif** — Perbandingan kelompok transaksi berdiskon vs. tanpa diskon berdasarkan profit, margin, dan tingkat kerugian.
4. **Analisis Inferensial** — Uji normalitas D'Agostino-Pearson, uji Mann-Whitney U (non-parametrik), dan korelasi Spearman.
5. **Drill-Down** — Penelusuran kerugian berdasarkan tingkat diskon, segmen pelanggan, dan produk.

### Temuan Utama

| Temuan | Detail |
|---|---|
| Diskon adalah satu-satunya penyebab kerugian | 100% dari 1.871 transaksi yang merugi memiliki diskon; 0% dari 4.798 transaksi tanpa diskon menghasilkan kerugian |
| Perbedaan signifikan secara statistik | Mann-Whitney U: p ≈ 0; median profit turun dari $16,00 (tanpa diskon) menjadi $3,34 (dengan diskon); *effect size* rank-biserial ≈ 0,50 |
| Korelasi negatif | Spearman ρ = −0,54 (p ≈ 0) — semakin besar diskon, semakin rendah profit |
| Ambang batas kritis di 30% | Margin masih +11,8% di diskon 20%, tetapi anjlok ke −10,1% di diskon 30%; tingkat transaksi rugi melonjak dari 13,7% menjadi 91,6% |
| Segmen SMB paling terdampak | Volume transaksi terbesar + margin per transaksi tersempit ($25,84) — paling rentan terhadap diskon agresif |
| Produk kerugian terbesar | ContactMatcher: −$70.923 (lebih dari dua kali lipat posisi kedua, Big Ol Database −$30.119) |

### Rekomendasi
1. **Tetapkan batas diskon di 20%** — diskon ≥ 30% menyumbang ~$135 ribu (89%) dari total kerugian; pengecualian wajib melalui persetujuan manajerial.
2. **Rombak strategi diskon untuk segmen SMB** — ganti potongan harga besar-besaran dengan insentif non-tunai yang tidak menggerus margin (bundling, perpanjangan masa uji coba, atau tingkatan layanan).
3. **Pisahkan solusi per produk** — untuk ContactMatcher, Big Ol Database, dan OneView, batas 20% sudah memangkas mayoritas kerugian; FinanceHub merugi bahkan pada diskon 10%–30%, yang menandakan masalah harga dasar/struktur biaya yang memerlukan *re-pricing*, bukan sekadar pembatasan diskon.
4. **Terapkan pemantauan dini** — pasang *alert* otomatis untuk transaksi berdiskon ≥ 30% atau bermargin proyeksi negatif sebelum transaksi difinalisasi.

---

## Project Structure / Struktur Proyek

```
Capstone-2/
├── Darrell_Capstone Module 2.ipynb      # Notebook utama (Bahasa Indonesia)
├── Darrell_Capstone Module 2_EN.ipynb   # Notebook terjemahan (English)
├── SaaS-Sales.csv                       # Dataset (tidak disertakan di repo)
└── README.md                            # Dokumentasi ini
```
