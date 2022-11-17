# Apa itu API?
API adalah singkatan dari Application Programming Interface. API sendiri merupakan interface yang dapat menghubungkan satu aplikasi dengan aplikasi lainnya. Dengan kata lain, peran API adalah sebagai perantara antar berbagai aplikasi berbeda, baik dalam satu platform yang sama atau pun lintas platform.

Perumpamaan yang bisa digunakan untuk menjelaskan API adalah seorang pelayan di restoran. Tugas pelayan tersebut adalah menghubungkan tamu restoran dengan juru masak. Jadi, tamu cukup memesan makanan sesuai daftar menu yang ada dan pelayan memberitahukannya ke juru masak. Nantinya, pelayan akan kembali ke tamu tadi dengan masakan yang sudah siap sesuai pesanan.

<img src="https://res.cloudinary.com/practicaldev/image/fetch/s--jtauvUNI--/c_imagga_scale,f_auto,fl_progressive,h_720,q_auto,w_1280/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/qvaysugwhd9mge3pxr7j.png" alt="Gambaran tentang API" width="500">

# Mengapa perlu API?
Application Programming Interface sebagai perantara antar berbagai aplikasi berbeda, baik dalam satu platform yang sama atau pun lintas platform.
Manfaat yang didapatkan apabila menggunakan API :
- Memudahkan membangun aplikasi yang fungsional
- Pengembangan aplikasi lebih efisien
- Meringankan beban server

# Konsep-konsep yang perlu dipahami sebelum membuat API
## Penjelasan singkat tentang HTTP Request
Ketika seseorang mengakses sebuah website menggunakan browser, contohnya seperti ketika mengakses halaman Google, yang sebenarnya terjadi adalah kita mengirimkan HTTP Request kepada server Google. Contoh dari HTTP Request yang sangat sederhana adalah seperti ini :
```
GET / HTTP/1.1
Host: google.com
```
Penjelasan dari HTTP Request di atas :
- `GET` adalah HTTP method yang digunakan. Ada berbagai macam HTTP method, diantaranya `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, dan lain sebagainya. Untuk penjelasan lebih lengkapnya ada [disini](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods).
- `/` adalah path yang diminta.
- `HTTP/1.1` adalah versi HTTP yang dipakai.
- `Host` header adalah sebagai informasi tambahan bagi server yang dituju.

## Penjelasan singkat tentang CORS
Cross-origin resource sharing (CORS) adalah fitur keamanan browser yang membatasi permintaan HTTP lintas asal yang dimulai dari skrip yang berjalan di browser sehingga untuk menggunakan REST API yang menerima permintaan HTTP lintas asal yang tidak sederhana, harus mengaktifkan CORS dengan cara menginstall cors.

# Source
[https://dev.to/hackthisfall/what-is-api-explained-in-easy-way-5aih](https://dev.to/hackthisfall/what-is-api-explained-in-easy-way-5aih)