# Read pada Backend

Pada file `controller.js` didalam folder `server` tambahkan code berikut

```
router.get("/users", (req, res) => {
  try {
    db.collection("users")
      .get()
      .then((querySnapshot) => {
        let users = [];
        let id;
        querySnapshot.forEach((doc) => {
          id = doc.id;
          users.push({ id, ...doc.data() });
        });
        res.send(users);
      });
  } catch (error) {
    res.send(error);
  }
});
```

# Consume API Read di Frontend

Tambahkan function `getUsers` pada actions didalam folder `src/stores/index.js`.

```
// .....

export const useApp = defineStore({
    id: "App",
    state: () => ({}),
    actions: {
      async getUsers() {
        onSnapshot(collection(db, "users"), (querySnapshot) => {
          let users = [];
          querySnapshot.forEach((doc) => {
            users.push({ id: doc.id, ...doc.data() });
          });
          this.users = users;
        });
      },
    },
});
```
