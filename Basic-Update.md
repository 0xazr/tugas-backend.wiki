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
        await axios.patch('http://127.0.0.1:3000/users/' + user.id, user);
        this.closeEditUserMenu();
      }
    },
});
```