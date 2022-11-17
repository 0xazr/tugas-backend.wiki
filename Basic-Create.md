# Create pada Backend

# Consume API Create di Frontend

```
import { defineStore } from "pinia";
import axios from "axios";
import { initializeApp } from "firebase/app";
import {
  getFirestore,
  collection,
  onSnapshot,
} from "firebase/firestore";

// isikan firebaseConfig disini
const firebaseConfig = {};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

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