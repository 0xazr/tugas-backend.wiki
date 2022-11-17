## Routing

Saat kita membuat web, biasanya kita akan membuat banyak sekali URL Path. Routing merupakan teknik yang digunakan untuk meneruskan request dari URL Path ke callback yang kita tuju. Routing di Express JS bisa menggunakan object Application, dan menggunakan method sesuai dengan nama HTTP Method nya. Contoh URL Path: `localhost:800/user`

| Method | Description |
| ------------- | ------------- |
| app.connect(path, callback)  | HTTP Method CONNECT |
| app.get(path, callback) | HTTP Method GET |
| app.post(path, callback) | HTTP Method POST |
| app.put(path, callback) | HTTP Method PUT |
| app.delete(path, callback) | HTTP Method DELETE |
| app.options(path, callback) | HTTP Method OPTIONS |
| app.trace(path, callback) | HTTP Method TRACE |
| app.head(path, callback) | HTTP Method HEAD |
| app.patch(path, callback) | HTTP Method PATCH |
| app.all(path, callback) | Semua HTTP Method |

```
let express = require('express');
let app = express();

let port = 800;

// contoh penggunaan get
app.get('/', function(req, res) {
    res.send("hello world!");
});

app.listen(port, () => {
  console.log(`Listening on port ${port}`);
});
```