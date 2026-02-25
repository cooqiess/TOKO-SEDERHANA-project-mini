KELOMPOK 1 DATABASE
NAMA KELOMPOK : - ARZIZAH DWIYANTI DASOPANG
                - BILQIS RIF'AT SAFAA
                - DIMAS RAMADHAN


# TOKO-SEDERHANA-project-mini
Toko Sederhana Database (DDL Documentation)

Database ini dijalankan menggunakan:

XAMPP for Windows

MariaDB 10.4.32

Command Line (MySQL Client)

Masuk ke MySQL melalui terminal:

cd c:\xampp
mysql -u root

1. Membuat Database
-CREATE DATABASE toko_sederhana;
-USE toko_sederhana;

📖 Penjelasan:

CREATE DATABASE → Membuat database baru

USE → Mengaktifkan database yang akan digunakan

2. Membuat Tabel Pelanggan
CREATE TABLE pelanggan(
    id_pelanggan INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100),
    alamat VARCHAR(100)
);

 - Struktur:

-- id_pelanggan → Primary Key & Auto Increment

-- nama → Nama pelanggan

-- alamat → Alamat pelanggan

 3. Membuat Tabel Produk

- Awalnya dibuat dengan nama produkk:

CREATE TABLE produkk(
    id_produk INT PRIMARY KEY AUTO_INCREMENT,
    nama VARCHAR(100),
    harga INT
);

 Struktur:

id_produk → Primary Key

-- nama → Nama produk

-- harga → Harga produk

 4. Membuat Tabel Pesanan
CREATE TABLE pesanan(
    id_pesanan INT PRIMARY KEY AUTO_INCREMENT,
    id_pelanggan INT,
    id_produk INT,
    jumlah INT,
    FOREIGN KEY(id_pelanggan) REFERENCES pelanggan(id_pelanggan),
    FOREIGN KEY(id_produk) REFERENCES produkk(id_produk)
);

 Penjelasan:

-- id_pelanggan → Relasi ke tabel pelanggan

-- id_produk → Relasi ke tabel produk

-- jumlah → Jumlah barang yang dipesan

Menggunakan Foreign Key untuk menjaga integritas data

 5. ALTER TABLE
Mengubah nama kolom pada tabel produk
ALTER TABLE produkk
CHANGE nama nama_produk VARCHAR(100);

 - Penjelasan:
Mengganti nama kolom nama menjadi nama_produk.

Menambahkan kolom email pada tabel pelanggan
ALTER TABLE pelanggan
ADD COLUMN email VARCHAR(100);

 - Penjelasan:
Menambahkan field baru email ke tabel pelanggan.

 6. RENAME TABLE

Mengganti nama tabel produkk menjadi data_produk:

RENAME TABLE produkk TO data_produk;

 - Penjelasan:
Mengubah nama tabel tanpa menghapus isi datanya.

 7. Melihat Struktur Tabel

Untuk melihat struktur tabel:

DESCRIBE pelanggan;
DESCRIBE data_produk;

Untuk melihat isi tabel:

SELECT * FROM pelanggan;
SELECT * FROM data_produk;
SELECT * FROM pesanan;

 - Jenis Query yang Digunakan -

Query yang digunakan dalam project ini termasuk:

- CREATE DATABASE

- CREATE TABLE

- ALTER TABLE

- RENAME TABLE

- DESCRIBE

-* Kesimpulan *-

Database toko_sederhana memiliki:

* 1 Database

* 3 Tabel:

* - pelanggan

* - data_produk

*- pesanan -*

* - Relasi antar tabel menggunakan Foreign Key.

* - Modifikasi struktur menggunakan ALTER.

* - Perubahan nama tabel menggunakan RENAME.






Dokumentasi Query DML dan VIEW

Database:toko_sederhana`
---

1.  Data Manipulation Language (DML)

DML digunakan untuk **mengelola data di dalam tabel**, seperti menambah, mengubah, menghapus, dan menampilkan data.

---

## 🔹 A. INSERT (Menambahkan Data)

### 📌 Menambahkan Data ke Tabel `produk`

sql
INSERT INTO produk (id_produk, nama_produk, harga)
VALUES (1, 'Mouse', 200000);

INSERT INTO produk (id_produk, nama_produk, harga)
VALUES (2, 'Keyboard', 100000);

INSERT INTO produk (id_produk, nama_produk, harga)
VALUES (3, 'Monitor', 1000000);

INSERT INTO produk (id_produk, nama_produk, harga)
VALUES (4, 'Webcam', 30000);

INSERT INTO produk (id_produk, nama_produk, harga)
VALUES (5, 'Webcam', 30000);
```

**Penjelasan:**
Query di atas digunakan untuk menambahkan data produk ke dalam tabel `produk`.

---

### 📌 Menambahkan Data ke Tabel `pesanan`

sql
INSERT INTO pesanan (id_pesanan, id_pelanggan, id_produk, jumlah)
VALUES (1,1,2,3);

INSERT INTO pesanan (id_pesanan, id_pelanggan, id_produk, jumlah)
VALUES (2,1,1,1);

INSERT INTO pesanan (id_pesanan, id_pelanggan, id_produk, jumlah)
VALUES (3,2,2,2);

INSERT INTO pesanan (id_pesanan, id_pelanggan, id_produk, jumlah)
VALUES (4,3,3,1);

INSERT INTO pesanan (id_pesanan, id_pelanggan, id_produk, jumlah)
VALUES (5,2,1,2);
```

**Penjelasan:**
Data pesanan ditambahkan dengan menghubungkan `id_pelanggan` dan `id_produk` menggunakan foreign key.

---

## 🔹 B. SELECT (Menampilkan Data)

### 📌 Menampilkan Semua Data Produk

sql
SELECT * FROM produk;


### 📌 Menampilkan Semua Data Pesanan

sql
SELECT * FROM pesanan;


**Penjelasan:**
`SELECT` digunakan untuk melihat isi tabel.

---

## 🔹 C. Query Analisis (Barang Paling Sering Dibeli)

sql
SELECT
    produk.nama_produk,
    SUM(pesanan.jumlah) AS total_terjual
FROM pesanan
INNER JOIN produk
ON pesanan.id_produk = produk.id_produk
GROUP BY produk.nama_produk
ORDER BY total_terjual DESC
LIMIT 1;
```

### 📌 Penjelasan Query:

* `INNER JOIN` → Menggabungkan tabel pesanan dan produk
* `SUM(jumlah)` → Menjumlahkan total pembelian
* `GROUP BY` → Mengelompokkan berdasarkan nama produk
* `ORDER BY DESC` → Mengurutkan dari terbesar
* `LIMIT 1` → Mengambil produk paling laris

### 📌 Hasil:

Produk yang paling sering dibeli adalah **Keyboard** dengan total pembelian 5.

---

# 2️⃣ VIEW (Virtual Table)

VIEW digunakan untuk membuat **laporan atau query kompleks menjadi lebih sederhana**.

---

## 🔹 A. Membuat VIEW

```sql
CREATE VIEW laporan_penjualan AS
SELECT
    pelanggan.nama,
    produk.nama_produk,
    pesanan.jumlah,
    produk.harga,
    (pesanan.jumlah * produk.harga) AS total_bayar
FROM pesanan
INNER JOIN pelanggan
ON pesanan.id_pelanggan = pelanggan.id_pelanggan
INNER JOIN produk
ON pesanan.id_produk = produk.id_produk;
```

📌 Penjelasan:

 Menggabungkan 3 tabel: `pesanan`, `pelanggan`, dan `produk`
 Menghitung total bayar menggunakan:

  ```
  jumlah × harga
  ```
 View ini menyimpan query laporan penjualan


B. Menampilkan VIEW

sql
SELECT * FROM laporan_penjualan;


Hasil:

Menampilkan laporan penjualan lengkap tanpa perlu menulis ulang query JOIN.



C. Menghapus VIEW

sql
DROP VIEW laporan_penjualan;


---

 Kesimpulan

 - DML digunakan untuk mengelola data (INSERT, SELECT, dll).
 - Query agregasi dapat digunakan untuk mencari produk paling laris.
 - VIEW mempermudah pembuatan laporan tanpa harus menulis ulang query yang panjang.
 - View bersifat virtual dan tidak menyimpan data secara fisik.




1. INNER JOIN
Query:
SELECT nama_pelanggan, nama_produk
FROM pesanan
INNER JOIN pelanggan
  ON pesanan.id_pelanggan = pelanggan.id_pelanggan
INNER JOIN produk
  ON pesanan.id_produk = produk.id_produk;

    -->Penjelasan:
-Mengambil data dari tabel pesanan
-Menggabungkan dengan tabel pelanggan
-Menggabungkan dengan tabel produk
-Menggunakan kondisi ON untuk mencocokkan id yang sama

-->Hasil:
Menampilkan pelanggan yang sudah melakukan pembelian beserta produk yang dibeli. Hanya data yang saling berhubungan yang tampil.

2. LEFT JOIN

Query:
SELECT nama_pelanggan, nama_produk
FROM pelanggan
LEFT JOIN pesanan
  ON pelanggan.id_pelanggan = pesanan.id_pelanggan
LEFT JOIN produk
  ON pesanan.id_produk = produk.id_produk;

    -->Penjelasan:

Semua data dari tabel pelanggan ditampilkan Jika pelanggan belum membeli produk, maka kolom produk bernilai NULL

   --->Hasil:

Menampilkan semua pelanggan, baik yang sudah membeli maupun yang belum membeli.LEFT JOIN = semua data dari tabel kiri tetap tampil.

3. RIGHT JOIN

Query:
SELECT nama_pelanggan, nama_produk
FROM pesanan
RIGHT JOIN produk
  ON pesanan.id_produk = produk.id_produk
LEFT JOIN pelanggan
  ON pesanan.id_pelanggan = pelanggan.id_pelanggan;

        --->Penjelasan:

Semua data dari tabel produk ditampilkan Jika produk belum pernah dibeli, maka nama pelanggan bernilai NULL

    --->Hasil:

Menampilkan semua produk, baik yang sudah terjual maupun yang belum terjual. RIGHT JOIN = semua data dari tabel kanan tetap tampil.

  --->Kesimpulan

1.INNER JOIN → hanya data yang cocok di semua tabel

2.LEFT JOIN → semua data dari tabel kiri tampil

3.RIGHT JOIN → semua data dari tabel kanan tampil

JOIN digunakan untuk menggabungkan beberapa tabel yang memiliki relasi melalui primary key dan foreign key.
