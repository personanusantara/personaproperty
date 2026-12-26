Berikut saya tampilkan kembali analisis sebelumnya mengenai BPAMS (Bank Property & Asset Management System), termasuk analisis kebutuhan sistem, rekomendasi teknologi, database, modul operasional, pengelolaan invoice, Business Case, ROI, estimasi investasi, dan simulasi penghematan.

Saya susun menjadi satu dokumen terpadu agar seluruh pembahasan dapat disalin dan digunakan sebagai bahan proposal kepada manajemen atau direksi perbankan.

### ANALISIS BUSINESS CASE & ROI BPAMS

Bank Property & Asset Management System

Dokumen analisis – 7 Desember 2026

### 1\. Latar belakang dan tujuan BPAMS

BPAMS merupakan sistem terintegrasi untuk mengelola seluruh aset dan properti perbankan dalam satu platform terpusat.

Sistem ini dirancang untuk mendukung pengelolaan properti perbankan yang memiliki banyak lokasi cabang, kantor pusat, kantor wilayah, ATM, dan fasilitas pendukung lainnya.

Tujuan utamanya:

* Mengintegrasikan data seluruh properti dalam satu database.

* Mengontrol masa berlaku dokumen legalitas dan perizinan.

* Mengontrol masa kontrak sewa properti.

* Mengelola polis asuransi aset dan bangunan.

* Mengelola vendor dan kontrak kerja sama.

* Mengontrol invoice dan kewajiban pembayaran.

* Mengelola penggunaan dan alokasi ruangan.

* Memantau biaya operasional seluruh lokasi.

* Menyediakan dashboard untuk manajemen.

* Mengurangi biaya operasional melalui otomatisasi dan pengendalian.

### 2\. Asumsi dasar business case

Perhitungan menggunakan asumsi yang telah ditetapkan sebelumnya.

| Parameter                      | Asumsi      |
| ------------------------------ | ----------- |
| Jumlah lokasi properti         | 300 lokasi  |
| Karyawan pengelola             | 10 orang    |
| Biaya operasional/lokasi/bulan | Rp100 juta  |
| Target efisiensi               | 2%          |
| Cakupan sistem                 | All modules |
| Periode analisis               | 3 tahun     |

Total biaya operasional properti:

300 \\times Rp100.000.000
= Rp30.000.000.000/bulanRp30\\ miliar \\times 12
= Rp360\\ miliar/tahun

TOTAL BASELINE BIAYA OPERASIONAL

### Rp360 Miliar

Per tahun untuk 300 lokasi properti

### 3\. Rekomendasi teknologi BPAMS

Arsitektur teknologi yang direkomendasikan:

| Komponen              | Teknologi                                 |
| --------------------- | ----------------------------------------- |
| Runtime & Framework   | Node.js + FGTA5 Framework                 |
| Database utama        | PostgreSQL                                |
| Reporting & BI        | Metabase                                  |
| Object Storage / DMS  | RustFS                                    |
| Integrasi             | REST API                                  |

Rekomendasi arsitektur database

Database transaksi (PostgreSQL) digunakan untuk menyimpan data utama, seperti data properti, kontrak, invoice, vendor, dan approval.

Dokumen berukuran besar seperti PDF kontrak, sertifikat, polis asuransi, foto bangunan, dan dokumen pendukung disimpan pada object storage (RustFS), bukan seluruhnya dimasukkan ke database transaksi.

Dengan demikian, kapasitas dapat dikembangkan secara bertahap sesuai pertumbuhan data.

### 4\. Modul utama BPAMS

| No. | Modul                | Fungsi                               |
| --- | -------------------- | ------------------------------------ |
| 1   | Property & Asset     | Master data seluruh properti         |
| 2   | Legal & Licensing    | Pengelolaan izin dan legalitas       |
| 3   | Insurance            | Polis asuransi dan masa perlindungan |
| 4   | Lease Management     | Kontrak sewa properti                |
| 5   | Space Allocation     | Alokasi ruangan dan luas area        |
| 6   | Vendor Management    | Data dan histori vendor              |
| 7   | Invoice & Payment    | Tagihan dan pembayaran               |
| 8   | Dashboard & Reminder | Monitoring dan notifikasi            |

### 5\. Pengelolaan invoice dan payment reminder

BPAMS harus memiliki database kewajiban pembayaran agar tidak terjadi keterlambatan pembayaran maupun terlewatnya tagihan.

Kategori invoice yang perlu dimasukkan:

| No. | Kategori invoice             |
| --- | ---------------------------- |
| 1   | Rental / Sewa properti       |
| 2   | Service Charge               |
| 3   | Electricity                  |
| 4   | Water                        |
| 5   | Internet & Telecommunication |
| 6   | Insurance                    |
| 7   | Property Tax                 |
| 8   | Licensing & Permit           |
| 9   | Building Maintenance         |
| 10  | Security                     |
| 11  | Cleaning Service             |
| 12  | MEP Maintenance              |
| 13  | Landscaping                  |
| 14  | Professional Fee             |
| 15  | Project & Renovation         |
| 16  | Other Operational Expenses   |

Sistem reminder otomatis:

* H-30: Pemberitahuan awal.

* H-14: Pengingat kepada PIC.

* H-7: Pengingat lanjutan.

* H-3: Eskalasi kepada atasan.

* Tanggal jatuh tempo: Notifikasi pembayaran.

* Overdue: Peringatan keterlambatan dan eskalasi.

Setiap invoice perlu memiliki informasi nomor invoice, vendor, Property Code, kategori biaya, nilai sebelum VAT, VAT, nilai setelah VAT, tanggal invoice, tanggal jatuh tempo, status approval, status pembayaran, serta bukti pembayaran.

### 6\. Struktur database utama

Database BPAMS perlu menggunakan struktur relasional dengan Property Code sebagai identitas penghubung seluruh transaksi.

Tabel utama yang direkomendasikan:

| Nama tabel     | Informasi                  |
| -------------- | -------------------------- |
| tbl_property   | Data induk properti        |
| legal_document | Izin dan dokumen legal     |
| insurance      | Data polis asuransi        |
| lease          | Kontrak sewa               |
| vendor         | Data rekanan               |
| financial      | Biaya dan transaksi        |
| approval       | Histori persetujuan        |
| audit_log      | Histori aktivitas pengguna |

Setiap transaksi harus terhubung dengan Property Code sehingga pengguna dapat melihat seluruh histori suatu lokasi, mulai dari kontrak sewa, izin, asuransi, vendor, invoice, hingga pembayaran.

### Keamanan sistem

Karena sistem akan mengelola data perbankan, keamanan harus menjadi bagian utama desain.

Fitur yang diperlukan:

* Single Sign-On (SSO).

* Role-Based Access Control (RBAC).

* Multi-Factor Authentication (MFA).

* Audit trail seluruh aktivitas.

* Enkripsi data.

* Backup dan disaster recovery.

* Pemisahan hak akses berdasarkan divisi dan lokasi.

* Approval berjenjang sesuai kewenangan.

### 7\. Business Case – Potensi efisiensi biaya

Dengan baseline pengeluaran Rp360 miliar per tahun, penghematan operasional dapat dihitung berdasarkan persentase efisiensi.

Berikut simulasi tiga skenario.

| Skenario    | Efisiensi | Penghematan/tahun |
| ----------- | --------- | ----------------- |
| Konservatif | 1%        | Rp3,6 miliar      |
| Moderat     | 2%        | Rp7,2 miliar      |
| Optimistis  | 3%        | Rp10,8 miliar     |

Target utama business case adalah skenario moderat dengan efisiensi 2%.

### Sumber penghematan yang diharapkan

* Menghindari pembayaran denda keterlambatan.

* Menghindari kontrak sewa yang terlambat diperpanjang.

* Menghindari pembayaran invoice ganda.

* Mengoptimalkan penggunaan luas bangunan.

* Mengendalikan biaya maintenance.

* Mengoptimalkan negosiasi harga vendor.

* Mengurangi pekerjaan administrasi manual.

* Memastikan seluruh kewajiban pembayaran terpantau.

* Mengurangi risiko dokumen perizinan kedaluwarsa.

* Memperbaiki pengendalian anggaran seluruh lokasi.

### 8\. Estimasi investasi pengembangan BPAMS

Estimasi berikut merupakan asumsi perencanaan awal, bukan quotation vendor.

Estimasi investasi satu kali (CAPEX)

| Komponen investasi             | Estimasi     |
| ------------------------------ | ------------ |
| System analysis & requirement  | Rp300 juta   |
| UI/UX design                   | Rp200 juta   |
| Backend development            | Rp600 juta   |
| Frontend development           | Rp450 juta   |
| Database architecture          | Rp350 juta   |
| Modul property & asset         | Rp300 juta   |
| Modul legal, lease & insurance | Rp350 juta   |
| Modul vendor & invoice         | Rp300 juta   |
| Dashboard & reporting          | Rp200 juta   |
| Integration & API              | Rp150 juta   |
| Security & testing             | Rp150 juta   |
| Deployment & training          | Rp150 juta   |
| Total investasi awal           | Rp3,5 miliar |

### Estimasi biaya operasional teknologi

| Komponen                        | Biaya/tahun  |
| ------------------------------- | ------------ |
| Cloud infrastructure            | Rp350 juta   |
| Database & licensing            | Rp250 juta   |
| Maintenance & support           | Rp250 juta   |
| Security monitoring             | Rp150 juta   |
| Backup & disaster recovery      | Rp100 juta   |
| Enhancement & technical support | Rp100 juta   |
| Total OPEX teknologi            | Rp1,2 miliar |

Ringkasan kebutuhan investasi

CAPEX awal

Rp3,5 miliar

OPEX tahunan

Rp1,2 miliar

TCO selama 3 tahun

### Rp7,1 miliar

Rp3,5 miliar + (3 × Rp1,2 miliar), belum memperhitungkan inflasi dan pajak.

### 9\. Perhitungan ROI dan Net Benefit

Rumus yang digunakan:

Net\\ Benefit = Saving - OPEXROI = \\frac{Net\\ Benefit}{CAPEX+OPEX}
\\times 100\\%

### Perhitungan berdasarkan tiga skenario

| Parameter          | Konservatif | Moderat | Optimistis |
| ------------------ | ----------- | ------- | ---------- |
| Efisiensi          | 1%          | 2%      | 3%         |
| Gross saving/tahun | Rp3,6 M     | Rp7,2 M | Rp10,8 M   |
| OPEX/tahun         | Rp1,2 M     | Rp1,2 M | Rp1,2 M    |
| Net benefit/tahun  | Rp2,4 M     | Rp6 M   | Rp9,6 M    |
| CAPEX awal         | Rp3,5 M     | Rp3,5 M | Rp3,5 M    |
| Payback period     | 17,5 bulan  | 7 bulan | 4,4 bulan  |

### ROI steady-state

| Skenario    | ROI tahunan |
| ----------- | ----------- |
| Konservatif | 52,1%       |
| Moderat     | 204,2%      |
| Optimistis  | 356,3%      |

Perhitungan ROI steady-state menggunakan total biaya tahun pertama sebesar Rp4,7 miliar sebagai pembagi, yaitu CAPEX ditambah OPEX satu tahun.

### 10\. Simulasi implementasi bertahap (Ramp-up)

Dalam implementasi sesungguhnya, penghematan tidak langsung tercapai 100% pada tahun pertama.

Asumsi pencapaian manfaat:

| Tahun   | Realisasi manfaat |
| ------- | ----------------- |
| Tahun 1 | 50%               |
| Tahun 2 | 80%               |
| Tahun 3 | 100%              |

Hasil simulasi:

| Parameter   | Konservatif | Moderat    | Optimistis |
| ----------- | ----------- | ---------- | ---------- |
| ROI 3 tahun | 16,6%       | 133,2%     | 249,9%     |
| Payback     | 30,1 bulan  | 14,9 bulan | 10 bulan   |

Untuk skenario moderat, implementasi sistem diperkirakan dapat mencapai pengembalian investasi sekitar 14,9 bulan dengan asumsi ramp-up tersebut.

### 11\. Grafik proyeksi manfaat implementasi BPAMS

Perhitungan skenario moderat:

* Tahun 1: Gross saving Rp3,6 miliar dikurangi OPEX Rp1,2 miliar.

* Tahun 2: Gross saving Rp5,76 miliar dikurangi OPEX Rp1,2 miliar.

* Tahun 3: Gross saving Rp7,2 miliar dikurangi OPEX Rp1,2 miliar.

Total net benefit tiga tahun adalah Rp13,56 miliar.

Setelah dikurangi investasi awal Rp3,5 miliar, surplus kumulatif menjadi Rp10,06 miliar.

ROI tiga tahun:

ROI=\\frac{10,06}{7,1}\\times100\\%
=141,7\\%

Catatan: Angka ROI 141,7% merupakan perhitungan kumulatif berdasarkan asumsi ramp-up 50%–80%–100%. Angka ini berbeda dari ROI steady-state dan estimasi ramp-up sebelumnya karena menggunakan perhitungan arus manfaat dan biaya secara eksplisit.

### 12\. Manfaat strategis BPAMS untuk perbankan

Selain penghematan biaya, BPAMS memberikan manfaat strategis bagi perusahaan perbankan yang memiliki ratusan lokasi.

| Area                 | Manfaat                                         |
| -------------------- | ----------------------------------------------- |
| Financial Control    | Kontrol biaya seluruh cabang                    |
| Legal Compliance     | Mencegah izin dan dokumen kedaluwarsa           |
| Insurance Control    | Memastikan perlindungan aset                    |
| Lease Management     | Monitoring kontrak dan negosiasi sewa           |
| Vendor Management    | Transparansi performa dan harga vendor          |
| Payment Control      | Menghindari keterlambatan dan duplikasi invoice |
| Space Optimization   | Optimalisasi penggunaan ruang                   |
| Management Reporting | Informasi terpusat untuk pengambilan keputusan  |
| Risk Management      | Mengurangi risiko operasional                   |
| Audit & Compliance   | Histori transaksi dan approval terdokumentasi   |

### 13\. Contoh dashboard manajemen

Dashboard utama yang disarankan:

BPAMS – Executive Dashboard

Simulasi tampilan KPI untuk 300 lokasi

Total Properties

### 300

Annual Operating Cost

### Rp360 M

Target Efficiency

### 2%

Potential Saving

### Rp7,2 M

Monitoring yang ditampilkan

* Property status dan occupancy.

* Lease expiry monitoring.

* Insurance expiry monitoring.

* Legal document expiry.

* Invoice outstanding.

* Payment due date.

* Vendor performance.

* Operating cost per branch.

* Budget versus actual.

* Saving achievement.

### 14\. Tahapan implementasi

| Tahap | Aktivitas                    | Estimasi      |
| ----- | ---------------------------- | ------------- |
| 1     | Requirement gathering        | 2–4 minggu    |
| 2     | System design & architecture | 3–4 minggu    |
| 3     | Development                  | 3–5 bulan     |
| 4     | Integration & testing        | 1–2 bulan     |
| 5     | Pilot implementation         | 1 bulan       |
| 6     | Full deployment              | Bertahap      |
| 7     | Maintenance & enhancement    | Berkelanjutan |

Estimasi keseluruhan pengembangan awal sekitar 6–9 bulan, bergantung pada kompleksitas integrasi, kesiapan data, dan proses persetujuan internal.

### 15\. Rekomendasi kepada manajemen / direksi

BPAMS sebaiknya diposisikan bukan sekadar sebagai aplikasi pencatatan properti, melainkan sebagai strategic property management platform yang mengintegrasikan pengelolaan aset, legalitas, kontrak, vendor, keuangan, dan pengendalian risiko.

Dengan baseline biaya operasional Rp360 miliar per tahun, efisiensi sebesar 2% berpotensi menghasilkan penghematan Rp7,2 miliar per tahun.

Dibandingkan investasi awal sebesar Rp3,5 miliar dan OPEX teknologi Rp1,2 miliar per tahun, terdapat peluang bisnis yang menarik untuk pengembangan sistem ini.

Rekomendasi saya adalah menggunakan skenario moderat sebagai dasar pengajuan business case, sedangkan skenario konservatif dan optimistis digunakan sebagai analisis sensitivitas.

### 16\. Kesimpulan eksekutif

### BPAMS – Investment Summary

Total properti

### 300 lokasi

Annual expenditure

### Rp360 M

Initial investment

### Rp3,5 M

Annual technology OPEX

### Rp1,2 M

Target saving

### Rp7,2 M

Ramp-up payback

### 14,9 bulan

Potensi manfaat finansial

### Rp10,06 Miliar

Surplus kumulatif setelah CAPEX selama tiga tahun pada skenario moderat ramp-up.

Kesimpulan: BPAMS memiliki potensi menjadi salah satu instrumen strategis untuk meningkatkan efisiensi biaya, transparansi, pengendalian risiko, dan tata kelola properti perbankan secara menyeluruh.

Catatan mengenai salinan: Dokumen di atas merupakan rekonstruksi terpadu dari analisis sebelumnya, dengan penambahan rincian perhitungan agar konsisten. Angka-angka investasi dan penghematan merupakan asumsi business case, bukan hasil penawaran atau pengukuran aktual.

Kamu dapat menyalin seluruh isi jawaban ini untuk bahan pembahasan internal.