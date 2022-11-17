Untuk langkah awal buat sebuah folder baru, dimana untuk menyimpan semua file dalam langkah - langkah ini. Dalam contoh kali ini akan dibuat folder bernama `tugas-backend`.

## Setup Express

Dalam folder `tugas-backend` buat lagi sebuah folder baru. Yang mana dalam contoh ini bernama `server` kemudian jalankan perintah berikut pada folder `server` di cmd

`$ npm init`

`$ npm i -g nodemon`

`$ npm i express body-parser cors firebase axios`

* body-parser

Body-parser digunakan untuk mengambil data dari form pada framework Express. 
Body-parser dapat dicari lebih lanjut di [Link berikut](https://www.npmjs.com/package/body-parser).


* cors

Cross-origin resource sharing (CORS) adalah fitur keamanan browser yang membatasi permintaan HTTP lintas asal yang dimulai dari skrip yang berjalan di browser sehingga untuk menggunakan REST API yang menerima permintaan HTTP lintas asal yang tidak sederhana, harus mengaktifkan CORS dengan cara menginstall cors. 
Cors dapat dicari lebih lanjut di [Link berikut](https://www.npmjs.com/package/cors).

* axios

Axios digunakan untuk melakukan request data melalui http. 
Axios dapat dicari lebih lanjut di [Link berikut](https://www.npmjs.com/package/axios).


Untuk mencoba menggunakan express, buatlah file bernama `index.js` kemudian isikan code berikut

```
let express = require('express');
let app = express();

let port = 800;

app.get('/', function(req, res) {
    res.send("hello world!");
});

app.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```

Kemudian jalankan perintah `nodemon index.js` pada terminal atau cmd. Selanjutnya buka browser dan ketikkan `localhost:800` sehingga akan muncul sebagai berikut

![localhost](https://drive.google.com/file/d/1h0QwprVmshLTtUrrGowzw41hiTh5XyAp/view?usp=share_link)


## Setup Vue

Selanjutnya pada kembali ke folder `tugas-backend` jalankan perintah berikut pada cmd

`$ npm init vue@latest`

kemudian jalankan perintah yang di highlight hijau.

`$ cd frontend`

`$ npm install`

Sehingga pada akhirnya struktur folder menjadi

```
tugas-backend
-- server
-- frontend
```

## Setup Firebase