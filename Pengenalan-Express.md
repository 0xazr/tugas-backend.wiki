Sebagai langkah awal pengenalan express js, maka buatlah sebuah folder baru. Kemudian jalankan perintah berikut di folder yang telah dibuat.

`$ npm init`

`$ npm i -g nodemon`

`$ npm i express`

Selanjutnya, buat file `index.js` kemudian isinya code berikut

```
let express = require('express');
let app = express();

let port = 3000;

app.get('/', function(req, res) {
    res.send("hello world!");
});

app.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```

Kemudian pada `package.json` di bagian scripts tambahkan berikut ini

```
"scripts": {
    "start": "nodemon index.js"
  },
```

Untuk menjalankannya ketikkan perintah berikut pada terminal atau cmd

`$ npm run start`

Selanjutnya buka ketikkan `localhost:3000` pada browser.