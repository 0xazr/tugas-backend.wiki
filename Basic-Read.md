# Read pada Backend

# Consume API Read di Frontend

Tambahkan function `getUsers` pada actions.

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
