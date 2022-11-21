# Run Program

Pada folder `frontend` jalankan perintah berikut pada terminal

`$ npm run dev`

Buka terminal baru, kemudian pindah ke folder `server` dan jalankan perintah berikut

`$ npm run start`

# Create pada Backend

Pada file `controller.js` di folder `server` tambahkan code berikut

```
router.post("/users", (req, res) => {
  try {
    var nama = req.body.nama;
    var email = req.body.email;

    db.collection("users").add({
      nama: nama,
      email: email,
    });

    res.send({
      status: true,
      message: "Data berhasil disimpan",
    });
  } catch (error) {
    res.send({
      status: false,
      message: "Data gagal disimpan",
    });
  }
});
```

# Consume API Create di Frontend

Tambahkan function `addUser` pada actions di `src/stores/index.js`.

```
// .....

export const useApp = defineStore({
    id: "App",
    state: () => ({
      users: [],
      menu: {
        edit_user: {
          show: false,
          data: {},
        }
      },
      input: {
        user: {}
      }
    }),
    actions: {
      async addUser(user) {
        await axios.post('http://127.0.0.1:3000/users', {
          nama: user.name,
          email: user.email
        })
        .then((response) => {
          if(response.status) {
            Swal.fire({
              title: 'Success!',
              text: `Succesesfully added user ${user.name}`,
              icon: 'success',
              timer: 1500,
              showConfirmButton: false,
            });
          }
        }, (error) => {
          Swal.fire({
            title: 'Error!',
            text: `Seems like there is an error while adding user ${user.name}<br>${error}`,
            icon: 'error',
            timer: 1500,
            showConfirmButton: false,
          });
        });
        this.input.user.name = '';
        this.input.user.email = '';
      },
    },
});
```