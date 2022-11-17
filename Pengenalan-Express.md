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

import firebase from 'firebase/compat/app';
import 'firebase/compat/firestore';
import { getAuth, signInWithEmailAndPassword } from 'firebase/auth';

// isikan firebaseConfig disini
const firebaseConfig = {}; 

const firebaseApp = firebase.initializeApp(firebaseConfig);
const auth = getAuth(firebaseApp);

const db = firebaseApp.firestore();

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

Untuk menjalankan program backend dalam hal ini `index.js`, maka jalankan perintah berikut pada folder `server`

`$ nodemon test`

# Setup Vue

Selanjutnya pada kembali ke folder `tugas-backend` lalukan git clone dari repository berikut. Kemudian jalankan perintah berikut pada folder yang `fronted`.

`$ npm i`

`$ npm run dev`

Sehingga pada akhirnya struktur folder menjadi

```
tugas-backend
-- server
-- frontend
```

# Setup Firebase

Pada folder `frontend` copy code berikut pada `src/stores/index.js`

```
import { defineStore } from "pinia";
import axios from "axios";
import { initializeApp } from "firebase/app";
import {
  getFirestore,
  collection,
  onSnapshot,
} from "firebase/firestore";

// isikan firebaseConfig disini
const firebaseConfig = {};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

export const useApp = defineStore({
    id: "App",
    state: () => ({}),
    actions: {},
});
```