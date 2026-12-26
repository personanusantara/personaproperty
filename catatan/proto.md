### BPAMS – Full Enterprise Application (.NET MVC)

Kita akan membangun BPAMS sebagai aplikasi pengelolaan properti perbankan terintegrasi, bukan hanya dashboard monitoring.

Spesifikasi pengembangan:

| Komponen           | Keputusan                                               |
| ------------------ | ------------------------------------------------------- |
| Framework          | ASP.NET Core MVC                                        |
| Bahasa pemrograman | C#                                                      |
| .NET               | .NET 10 LTS                                             |
| Database           | Microsoft SQL Server                                    |
| UI                 | Bootstrap 5                                             |
| Grafik             | Chart.js                                                |
| Deployment         | Internal Data Center / Intranet                         |
| Pengguna           | Admin, Property Management, Finance, Branch, Management |
| Cakupan            | Full BPAMS                                              |

### 1\. Desain aplikasi

Aplikasi akan memiliki sidebar navigasi, header informasi pengguna, dashboard KPI, tabel monitoring, serta halaman input dan approval.

BPAMS

BANK PROPERTY & ASSET MANAGEMENT SYSTEM

INTERNAL

NAVIGATION

Dashboard

Property

Lease Contract

Insurance

Legal & Permit

Vendor

Invoice

Payment

Approval

Reports

Executive Dashboard

Property Management Overview / December 2026

Properties

### 300

Annual Cost

### Rp360 M

Potential Saving

### Rp7.2 M

Expiring Contracts

### 18

Property Compliance

Active

82%

Under Review

13%

Priority Alerts

4 Expired Documents18 Lease Expiring23 Payment Due

BPAMS – Proposed .NET MVC Desktop Interface

### 2\. Modul yang akan dibangun

| Modul            | Fitur utama                                  |
| ---------------- | -------------------------------------------- |
| Dashboard        | KPI, grafik, alert dan monitoring            |
| Property         | 300+ lokasi, luas, alamat, status            |
| Lease            | Kontrak sewa, histori dan renewal            |
| Insurance        | Polis, premi, masa perlindungan              |
| Legal & Permit   | Perizinan dan dokumen legal                  |
| Vendor           | Database, histori dan evaluasi vendor        |
| Invoice          | Tagihan, VAT, jatuh tempo                    |
| Payment          | Jadwal dan bukti pembayaran                  |
| Approval         | ES, CRS Head/SD, CFO/SF                      |
| Space Allocation | Alokasi luas dan penggunaan ruangan          |
| Reports          | Laporan biaya, expiry, vendor, dan efisiensi |
| Audit Trail      | Riwayat aktivitas pengguna                   |

Workflow approval akan mengikuti ketentuan bisnis yang telah dibahas: nilai invoice setelah VAT di atas Rp50 juta memerlukan eskalasi persetujuan hingga CFO/SF, dengan konfigurasi kewenangan yang dapat disesuaikan.

### 3\. Source code aplikasi

BPAMS_DotNet_MVC_Source.zip

20 source files · ASP.NET Core MVC

Created

Download source code BPAMS

### 4\. Isi source code

Paket awal sudah mencakup:

* Struktur project ASP.NET Core MVC.

* Database model SQL Server.

* Entity Framework Core.

* Dashboard dengan KPI database.

* Property Master Data dan form input.

* Invoice Monitoring dan form input.

* Perhitungan VAT.

* Penentuan rute approval berdasarkan nilai invoice.

* Desain sidebar dan dashboard Bootstrap.

* Chart.js.

* Panduan instalasi README.

Catatan: Ini adalah fondasi aplikasi yang dapat dikembangkan dan dijalankan setelah konfigurasi database. Belum merupakan BPAMS produksi lengkap. Modul Lease, Insurance, Legal, Vendor, Payment, Approval, Space Allocation, Reporting, dan Audit Trail masih perlu implementasi controller, halaman, workflow, dan pengujian.

### 5\. Cara menjalankan aplikasi

* Install .NET 10 SDK.

* Install SQL Server.

* Buka folder project di Visual Studio.

* Sesuaikan connection string SQL Server.

* Jalankan perintah:

bash
dotnet restore

dotnet tool install --global dotnet-ef

dotnet ef migrations add InitialCreate

dotnet ef database update

dotnet run


Aplikasi kemudian dapat diakses melalui alamat localhost yang ditampilkan oleh Visual Studio atau terminal.

### 6\. Tahap pengembangan selanjutnya

Saya merekomendasikan urutan pengembangan berikut:

* Database dan Security

    SSO, user management, hak akses, audit trail dan keamanan data perbankan.

* Property & Asset Master

    Database seluruh 300 lokasi dan identitas aset.

* Lease, Insurance & Legal

    Monitoring masa berlaku dan reminder otomatis.

* Vendor & Invoice Management

    Histori kontrak, nilai sebelum/sesudah VAT dan jadwal pembayaran.

* Approval Workflow

    ES → CRS Head/SD → CFO/SF sesuai limit kewenangan.

* Executive Reporting

    Dashboard biaya, efisiensi, risiko, dan performa seluruh cabang.

Target akhir: BPAMS menjadi aplikasi internal bank yang dapat digunakan oleh 10 pengelola pusat dan pengguna dari 300 lokasi, dengan database terpusat, kontrol akses, approval berjenjang, dan monitoring seluruh kewajiban properti.

Langkah berikutnya yang paling penting adalah menyelesaikan seluruh modul menjadi satu aplikasi utuh yang siap diuji di lingkungan internal bank (UAT), sebelum masuk ke deployment produksi.