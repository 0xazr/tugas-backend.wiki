# Firestore Backend

Pada folder `server` buat file baru bernama `config.js` dan isikan code berikut.

```
import firebase from "firebase/compat/app";
import "firebase/compat/firestore";
import { getAuth, signInWithEmailAndPassword } from "firebase/auth";

// isikan firebaseConfig disini
const firebaseConfig = {};

const firebaseApp = firebase.initializeApp(firebaseConfig);
export const auth = getAuth(firebaseApp);

export const db = firebaseApp.firestore();
```

Kemudian pada file `controller.js` tambahkan code berikut

```
// ....
import { db, auth } from "./config.js";
```

# Firestore Frontend

Pada folder `frontend` copy code berikut pada `src/stores/index.js`.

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
      async getUsers() {
        // Isinya apa hayoo
      },
      async addUser(user) {
        // Isinya apa hayoo
      },
      async deleteUser(user_id) {
        // Isinya apa hayoo
      },
      async editUser(user) {
        // Isinya apa hayoo
      },
      showEditUserMenu(user_id) {
        let user = this.users.find(user => user.id === user_id);
        this.menu.edit_user.data = {
          id: user.id,
          nama: user.nama,
          email: user.email,
        };
        this.menu.edit_user.show = true;
      },
      closeEditUserMenu() {
        this.menu.edit_user.data = {};
        this.menu.edit_user.show = false;
      },
    },
});
```