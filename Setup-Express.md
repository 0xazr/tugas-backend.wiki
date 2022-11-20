Dalam folder `tugas-backend` buat lagi sebuah folder baru. Yang mana dalam contoh ini bernama `server` kemudian jalankan perintah berikut pada folder `server` di cmd

`$ npm init`

`$ npm i -g nodemon`

`$ npm i express body-parser cors firebase axios`

Selanjutnya, buat file `controller.js` dan isikan code berikut
```
import express from "express";
import bodyParser from "body-parser";

const router = express.Router();
router.use(bodyParser.json());

router.get("/", (req, res) => {
  res.send("Hello World!");
});

export default router;
```

Selanjutnya, buat file `app.js` kemudian isinya code berikut 

```
import express from "express";
import cors from "cors";
import router from "./controller.js";

const app = express();
const port = 3000;

app.use(cors());

app.use("/", router);

app.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```

Kemudian pada `package.json` di bagian scripts tambahkan berikut ini
```
  "main": "app.js",
  "scripts": {
    "start": "nodemon app.js"
  },
  "type": "module"
```

Untuk menjalankan program backend dalam hal ini `app.js`, maka jalankan perintah berikut pada folder `server`

`$ npm run start`