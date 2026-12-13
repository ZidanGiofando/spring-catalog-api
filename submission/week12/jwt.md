# Jawaban Praktik Week 12: Login dan Proteksi API dengan JWT

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT lebih cocok digunakan pada REST API karena tidak mengharuskan server menyimpan data session pengguna. Server hanya perlu memeriksa token yang dikirim oleh pengguna untuk memastikan bahwa token tersebut valid dan belum kedaluwarsa.

Dengan cara ini, backend menjadi lebih mudah dikembangkan karena beberapa server bisa memvalidasi token yang sama tanpa harus berbagi data session. JWT juga lebih fleksibel karena bisa digunakan pada berbagai platform, seperti website, aplikasi mobile, maupun Postman.

Meskipun begitu, JWT tidak selalu lebih baik dari session-based authentication. Session memiliki kelebihan dalam hal logout dan pencabutan akses karena data session bisa langsung dihapus dari server. Jadi, penggunaan JWT atau session tetap harus disesuaikan dengan kebutuhan aplikasi.

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key digunakan untuk membuat dan memvalidasi tanda tangan JWT. Jika secret key diketahui oleh orang lain, mereka bisa membuat token palsu yang berpotensi dianggap valid oleh aplikasi.

Oleh karena itu, secret key sebaiknya tidak ditulis langsung di dalam file `application.properties`, karena file tersebut bisa saja ikut terunggah ke GitHub ketika melakukan push project.

Solusinya adalah menyimpan secret key di environment variable, kemudian memanggilnya melalui `application.properties` menggunakan konfigurasi seperti `app.jwt.secret=${JWT_SECRET}`. Dengan begitu, nilai secret key tidak perlu ditulis langsung di dalam kode dan bisa dibedakan antara lingkungan pengembangan dan server produksi.

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

`JwtAuthenticationFilter` harus dijalankan lebih awal agar token JWT bisa diperiksa terlebih dahulu sebelum Spring Security melakukan pengecekan hak akses.

Filter ini bertugas membaca token dari header `Authorization`, memvalidasi token, kemudian mengambil informasi pengguna dan menyimpannya ke dalam `SecurityContext`.

Jika proses tersebut belum dilakukan ketika Spring Security memeriksa hak akses, sistem tidak akan mengenali pengguna yang sedang melakukan request. Akibatnya, request ke endpoint yang membutuhkan autentikasi bisa ditolak dengan status `401 Unauthorized`, meskipun pengguna sebenarnya sudah memiliki token yang valid.

Karena itu, `JwtAuthenticationFilter` ditempatkan sebelum `UsernamePasswordAuthenticationFilter` agar proses autentikasi berjalan sesuai urutannya.

## Question 4: Mengapa endpoint /api/auth/** harus public, sedangkan /api/products/** harus authenticated?

Endpoint `/api/auth/**` harus dibuat public karena digunakan untuk proses autentikasi, seperti login dan mendapatkan JWT. Ketika pengguna ingin login, mereka belum memiliki token. Jadi, endpoint tersebut harus bisa diakses tanpa autentikasi terlebih dahulu.

Sementara itu, endpoint `/api/products/**` harus menggunakan autentikasi karena berhubungan dengan data produk dan memiliki operasi seperti GET, POST, PUT, dan DELETE.

Dengan adanya proteksi JWT, hanya pengguna yang sudah login dan memiliki token valid yang bisa mengakses endpoint tersebut. Hal ini bertujuan untuk menjaga keamanan data agar tidak bisa diakses atau diubah oleh sembarang orang.

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Hal ini terjadi karena proses logout yang dilakukan di frontend hanya menghapus token JWT dari `localStorage` browser. Proses tersebut tidak menghapus atau membatalkan token yang sudah diterbitkan oleh server.

Pada sistem JWT yang bersifat stateless, server tidak menyimpan daftar token pengguna yang sedang aktif. Server hanya memeriksa tanda tangan token dan waktu kedaluwarsanya.

Jadi, apabila seseorang masih memiliki salinan token tersebut, token tetap bisa digunakan sampai masa berlakunya habis, yaitu 24 jam sesuai konfigurasi pada praktik ini.

Untuk mengatasi masalah tersebut, aplikasi bisa menggunakan beberapa cara, seperti mengatur masa berlaku access token menjadi lebih singkat, menggunakan refresh token, atau menerapkan token blacklist agar token tertentu bisa dibatalkan sebelum masa berlakunya habis.