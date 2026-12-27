## SQL HOME
SQL (Structured Query Language) adalah bahasa standar untuk menyimpan,memanipulasi, dan mengambil data dalam basis data.Sql dapat digunakan pada berbagai sistem database, seperti MySQL, SQL Server, MS Access, Oeacle, PostgreSQL,dan lainnya.
### 5 Contoh SQL HOME: SELECT * FROM Customers;
1. Menampilkan seluruh kolom dan data dari tabel Mahasiswa.

SELECT * FROM Mahasiswa;

2. Menampilan kolom Nama saja.

SELECT Nama FROM Mahasiswa;

3. Menampilkan data mahasiswa berdasarkan NIM tertentu.
  
SELECT * FROM Mahasiswa

WHERE NIM = '1251170019'

4. Menambahkan satu data mahasiswa ke dalam tabel.

INSERT INTO Mahasiswa (NIM, Nama)

VALUES ('1251170019' , 'Ian');

5. Mengurutkan data mahasiswa berdasarkan nama dari A sampai Z
 
SELECT * FROM Mahasiswa

ORDER BY Nama ASC;
