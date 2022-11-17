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
    state: () => ({}),
    actions: {},
});
```