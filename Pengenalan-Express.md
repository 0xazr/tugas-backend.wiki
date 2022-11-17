Untuk langkah awal buat sebuah folder baru, dimana untuk menyimpan semua file dalam langkah - langkah ini. Dalam contoh kali ini akan dibuat folder bernama `tugas-backend`.

# Setup Express

Dalam folder `tugas-backend` buat lagi sebuah folder baru. Yang mana dalam contoh ini bernama `server` kemudian jalankan perintah berikut pada folder `server` di cmd

`$ npm init`

`$ npm i -g nodemon`

`$ npm i express body-parser cors firebase axios`

Selanjutnya, buat file `index.js` kemudian isinya code berikut 

```
import bodyParser from 'body-parser';
import express from 'express';
import cors from 'cors';
import { body, validationResult } from 'express-validator';

const app = express();
const port = 3000;

app.use(cors());
app.use(bodyParser.json());

app.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```

Kemudian pada `package.json` di bagian scripts tambahkan berikut ini
```
"scripts": {
    "test": "nodemon index.js"
  },
```

# Setup Vue

Selanjutnya pada kembali ke folder `tugas-backend` lalukan git clone dari repository berikut.

Sehingga pada akhirnya struktur folder menjadi

```
tugas-backend
-- server
-- frontend
```

# Setup Firebase

Pada folder `server` 