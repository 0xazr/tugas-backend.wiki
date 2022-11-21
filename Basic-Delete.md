# Run Program

Pada folder `frontend` jalankan perintah berikut pada terminal

`$ npm run dev`

Buka terminal baru, kemudian pindah ke folder `server` dan jalankan perintah berikut

`$ npm run start`

# Delete pada Backend

Pada file `controller.js` didalam folder `server` tambahkan code berikut.

```
router.delete("/users/:id", (req, res) => {
  try {
    db.collection("users")
      .doc(req.params.id)
      .delete()
      .then(() => {
        res.send({
          status: true,
          message: "Data berhasil dihapus",
        });
      });
  } catch (error) {
    res.send({
      status: false,
      message: "Data gagal dihapus",
    });
  }
});
```

# Consume API Delete di Frontend

Tambahkan function `deleteUser` pada actions di folder `src/stores/index.js`.

```
// .....

export const useApp = defineStore({
    id: "App",
    state: () => ({}),
    actions: {
      async deleteUser(user_id) {
        await axios.delete('http://127.0.0.1:3000/users/' + user_id)
        .then((response) => {
          if(response.status) {
            Swal.fire({
              title: 'Success!',
              text: `Succesesfully delete user ${this.users.find(user => user.id === user_id).nama}`,
              icon: 'success',
              timer: 1500,
              showConfirmButton: false,
            });
          }
        }, (error) => {
          Swal.fire({
            title: 'Error!',
            text: `Seems like there is an error while deleting user ${this.users.find(user => user.id === user_id).nama}<br>${error}`,
            icon: 'error',
            timer: 1500,
            showConfirmButton: false,
          });
        }
        );
      },
    },
});
```