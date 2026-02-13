Untuk proyek ini, saya menerapkan Modular Pattern, yang merupakan standar arsitektur utama dalam ekosistem NestJS.

Saya memilih pattern ini karena:

1. Encapsulation:
   Setiap fitur (seperti Auth, Users, dan Posts) diisolasi ke dalam modulnya masing-masing. Hal ini memastikan bahwa logika bisnis untuk pengelolaan user tidak bercampur aduk dengan logika postingan, sehingga kode menjadi lebih rapi dan terstruktur.

2. Separation of Concerns:
   Dengan pattern ini, saya memisahkan tanggung jawab secara jelas:
   Controller: Hanya bertanggung jawab untuk menangani HTTP Request dan Response.
   Service: Berisi seluruh logika bisnis utama (seperti proses hashing password dengan bcrypt).
   Entity: Mendefinisikan struktur tabel database SQL menggunakan TypeORM.
   DTO (Data Transfer Object): Mengatur skema data yang masuk agar valid dan konsisten.

3. Scalability:
   Sebagai mahasiswa Sistem Informasi, saya memahami pentingnya aplikasi yang dapat berkembang. Dengan arsitektur modular, menambah fitur baru di masa depan (misalnya fitur Comments atau Likes) dapat dilakukan tanpa merusak kode yang sudah ada.

4. Reusability:
   Fitur ekspor-impor modul di NestJS memungkinkan UsersService digunakan oleh AuthService secara efisien. Ini mempermudah proses autentikasi karena kita bisa memanggil fungsi pencarian user yang sudah ada tanpa menulis ulang kodenya.

5. Maintainability:
   Pemisahan ini memudahkan proses debugging dan testing. Jika terjadi kesalahan pada proses login, saya cukup fokus memeriksa AuthModule tanpa perlu khawatir mengganggu fungsionalitas di modul lain.
