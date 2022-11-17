# Create pada Backend

# Consume API Create di Frontend

Tambahkan function `addUser` pada actions.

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
        });
        this.input.user.name = '';
        this.input.user.email = '';
      },
    },
});
```