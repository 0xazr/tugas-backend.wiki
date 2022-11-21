# Run Program

Pada folder `frontend` jalankan perintah berikut pada terminal

`$ npm run dev`

Buka terminal baru, kemudian pindah ke folder `server` dan jalankan perintah berikut

`$ npm run start`

# Update pada Backend

Pada file `controller.js` didalam folder `server` tambahkan code berikut

```
router.patch("/users/:id", (req, res) => {
  try {
    db.collection("users")
      .doc(req.params.id)
      .update({
        nama: req.body.nama,
        email: req.body.email,
      })
      .then(() => {
        res.send({
          status: true,
          message: "Data berhasil diubah",
        });
      });
  } catch (error) {
    res.send({
      status: false,
      message: "Data gagal diubah",
    });
  }
});

```

# Consume API Update di Frontend

Tambahkan function `editUser` pada actions didalam folder `src/stores/index.js`.

```
// .....

export const useApp = defineStore({
    id: "App",
    state: () => ({}),
    actions: {
      async editUser(user) {
        await axios.patch('http://127.0.0.1:3000/users/' + user.id, user)
        .then((response) => {
          if(response.status) {
            Swal.fire({
              title: 'Success!',
              text: `Succesesfully update user ${user.nama}`,
              icon: 'success',
              timer: 1500,
              showConfirmButton: false,
            });
          }
        }, (error) => {
          Swal.fire({
            title: 'Error!',
            text: `Seems like there is an error while updating user ${user.nama}<br>${error}`,
            icon: 'error',
            timer: 1500,
            showConfirmButton: false,
          });
        });
        this.closeEditUserMenu();
      }
    },
});
```