# Delete pada Backend

# Consume API Delete di Frontend

Tambahkan function `deleteUser` pada actions.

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