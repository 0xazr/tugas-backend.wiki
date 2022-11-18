# Mengapa perlu untuk menggunakan _permissions_ pada Firestore?
Apabila tidak menggunakan _permissions_ pada Firestore milik kita, terdapat kemungkinan bahwa seseorang bisa mendapatkan hak penuh untuk `Create`, `Read`, `Update`, `Delete` pada Firestore milik kita, dengan syarat orang tersebut mempunyai config Firestore milik kita. Untuk itulah, agar aplikasi kita lebih aman, kita dapat menggunakan _permissions_.

# Cara setting permissions pada Firestore
1. Buka [Firebase console](https://console.firebase.google.com/).
2. Pilih project atau klik **Add Project** apabila ingin membuat project baru.
3. Pada sidebar di sebelah kiri layar, pilih **Build** (dropdown menu), kemudian pilih **Authentication**.
4. Apabila teman-teman belum pernah membuat Authentication, maka akan muncul tombol **Get Started**, klik tombol tersebut.
5. Pada tab **Sign-in Method**, untuk project kali ini kita akan menggunakan custom email dan password. Pilih **Native Providers** > **Email/Password**.
6. Klik enable pada pada **Email/Password**, kemudian klik **Save**.
7. Klik pada tab **Users** di sebelah tab **Sign-in Method**.
8. Klik tombol **Add User**, kemudian akan diminta untuk mengisikan email dan password. Isi saja terserah (tidak perlu email aktif), misal Email : `admin@tutorial-backend.gov`, Password : `s3cretp4ssw0rd` (jangan sampai lupa dengan password yang telah dibuat). Jika sudah klik `Add User`.

<img src="https://user-images.githubusercontent.com/54212814/202702278-0cf88708-317e-4e8a-a94d-aaf94972fd74.png" alt="User Credentials" width="800">

9. Pada sidebar di sebelah kiri layar, pilih **Build** (dropdown menu), kemudian pilih **Firestore Database**.
10. Pilih project yang akan dipakai, apa bila belum ada silahkan klik **Create database**.
11. Klik tab **Rules** di sebelah tab **Data**.
12. Kemudian isikan code berikut :
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write, delete, update: if
          request.auth != null;
    }
  }
}
```
Penjelasan : 
- `allow read: if true;` Izinkan untuk **read** pada database tanpa syarat apa pun.
- `allow write, delete, update: if request.auth != null;` Izinkan untuk **write**, **delete**, **update** pada database, jika request menggunakan autentikasi.
13. Kemudian klik **publish**. 

<img src="https://user-images.githubusercontent.com/54212814/202702757-37544ac0-9e38-4a2d-ac1f-deebb0a1ddd5.png" alt="Setting permissions firestore" width="800"/>

14. Sekarang, request untuk **write**, **delete**, **update**, terhadap database hanya bisa dilakukan jika menggunakan autentikasi.
14. Untuk menggunakan autentikasi, kita dapat menggunakan fungsi [getAuth, signInWithEmailAndPassword](https://firebase.google.com/docs/auth/web/password-auth#sign_in_a_user_with_an_email_address_and_password) yang ada pada modul `firebase/auth`.
15. Tambahkan kode berikut pada file `config.js` di folder `/server`.

Tambahkan kode ini setelah `import "firebase/compat/firestore";`
```
import { getAuth, signInWithEmailAndPassword } from "firebase/auth";
```
Tambahkan kode ini setelah `export const auth = getAuth(firebaseApp);`
```
const email = "admin@tutorial-backend.gov"; // ganti sesuai email untuk autentikasi yang telah kalian buat tadi
const password = "s3cretp4ssw0rd"; // ganti sesuai password untuk autentikasi yang telah kalian buat tadi

signInWithEmailAndPassword(auth, email, password)
  .then((userCredential) => {
    const user = userCredential.user;
  })
  .catch((error) => {
    const errorCode = error.code;
    const errorMessage = error.message;
  });
```
16. Sekarang, request untuk **write**, **delete**, **update**, terhadap database dapat dilakukan kembali.