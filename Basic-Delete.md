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
        await axios.delete('http://127.0.0.1:3000/users/' + user_id);
      },
    },
});
```