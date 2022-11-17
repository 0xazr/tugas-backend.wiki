# Update pada Backend

# Consume API Update di Frontend

Tambahkan function `editUser` pada actions.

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