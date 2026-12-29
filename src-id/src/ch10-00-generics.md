# Tipe Generik, Trait, dan Lifetime

Setiap bahasa pemrograman memiliki alat untuk menangani duplikasi konsep secara
efektif. Di Rust, salah satu alat tersebut adalah _generics_ (generik):
pengganti abstrak untuk tipe konkret atau properti lainnya. Kita dapat
mengekspresikan perilaku generik atau bagaimana mereka berhubungan dengan
generik lain tanpa mengetahui apa yang akan menggantikannya saat mengompilasi
dan menjalankan kode.

Fungsi dapat menerima parameter bertipe generik tertentu, alih-alih tipe konkret
seperti `i32` atau `String`, dengan cara yang sama seperti fungsi menerima
parameter dengan nilai yang tidak diketahui untuk menjalankan kode yang sama
pada beberapa nilai konkret. Faktanya, kita sudah menggunakan generik di Bab 6
dengan `Option<T>`, Bab 8 dengan `Vec<T>` dan `HashMap<K, V>`, serta Bab 9 dengan
`Result<T, E>`. Dalam bab ini, Anda akan mengeksplorasi cara mendefinisikan
tipe, fungsi, dan method Anda sendiri menggunakan generik!

Pertama, kita akan meninjau cara mengekstrak sebuah fungsi untuk mengurangi
duplikasi kode. Kemudian kita akan menggunakan teknik yang sama untuk membuat
fungsi generik dari dua fungsi yang hanya berbeda pada tipe parameternya. Kita
juga akan menjelaskan cara menggunakan tipe generik dalam definisi struct dan
enum.

Selanjutnya, Anda akan mempelajari cara menggunakan _trait_ untuk mendefinisikan
perilaku secara generik. Anda dapat menggabungkan trait dengan tipe generik
untuk membatasi tipe generik agar hanya menerima tipe yang memiliki perilaku
tertentu, bukan sembarang tipe.

Terakhir, kita akan membahas _lifetime_: variasi dari generik yang memberi
informasi kepada kompiler tentang bagaimana reference berhubungan satu sama
lain. Lifetime memungkinkan kita memberi kompiler cukup informasi tentang nilai
yang dipinjam (_borrowed_) sehingga kompiler dapat memastikan reference akan
valid dalam lebih banyak situasi daripada yang dapat dilakukannya tanpa bantuan
kita.

## Menghapus Duplikasi dengan Mengekstrak Fungsi

Generik memungkinkan kita mengganti tipe tertentu dengan placeholder yang
mewakili berbagai tipe untuk menghapus duplikasi kode. Namun, sebelum mendalami
sintaks generik, mari kita lihat terlebih dahulu cara menghapus duplikasi tanpa
melibatkan tipe generik, yaitu dengan mengekstrak fungsi yang mengganti nilai
spesifik dengan placeholder yang mewakili banyak nilai. Setelah itu, kita akan
menerapkan teknik yang sama untuk mengekstrak fungsi generik! Dengan mempelajari
cara mengenali kode duplikat yang dapat diekstrak menjadi fungsi, Anda akan mulai
mengenali kode duplikat yang dapat menggunakan generik.

Kita mulai dengan program singkat di Daftar 10-1 yang mencari angka terbesar
dalam sebuah daftar.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

<span class="caption">Daftar 10-1: Mencari angka terbesar dalam sebuah daftar
angka</span>

Kita menyimpan daftar bilangan bulat dalam variabel `number_list` dan menaruh
reference ke angka pertama dalam daftar tersebut ke dalam variabel bernama
`largest`. Kita kemudian melakukan iterasi melalui semua angka dalam daftar, dan
jika angka saat ini lebih besar daripada angka yang disimpan di `largest`, kita
mengganti reference di variabel tersebut. Namun, jika angka saat ini lebih kecil
dari atau sama dengan angka terbesar yang pernah dilihat sejauh ini, variabel
tersebut tidak berubah, dan kode berlanjut ke angka berikutnya dalam daftar.
Setelah memeriksa semua angka dalam daftar, `largest` seharusnya merujuk ke
angka terbesar, yang dalam kasus ini adalah 100.

Sekarang kita ditugaskan untuk mencari angka terbesar dalam dua daftar angka
yang berbeda. Untuk melakukannya, kita dapat memilih untuk menduplikasi kode di
Daftar 10-1 dan menggunakan logika yang sama di dua tempat berbeda dalam
program, seperti yang ditunjukkan pada Daftar 10-2.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

<span class="caption">Daftar 10-2: Kode untuk mencari angka terbesar dalam
_dua_ daftar angka</span>

Meskipun kode ini berfungsi, menduplikasi kode itu melelahkan dan rentan
terhadap kesalahan. Kita juga harus ingat untuk memperbarui kode di beberapa
tempat saat kita ingin mengubahnya.

Untuk menghilangkan duplikasi ini, kita akan membuat abstraksi dengan
mendefinisikan fungsi yang beroperasi pada daftar bilangan bulat apa pun yang
diberikan melalui parameter. Solusi ini membuat kode kita lebih jelas dan
memungkinkan kita mengekspresikan konsep mencari angka terbesar dalam daftar
secara abstrak.

Pada Daftar 10-3, kita mengekstrak kode yang mencari angka terbesar ke dalam
fungsi bernama `largest`. Lalu kita memanggil fungsi tersebut untuk mencari
angka terbesar di kedua daftar dari Daftar 10-2. Kita juga dapat menggunakan
fungsi ini pada daftar nilai `i32` lainnya yang mungkin kita miliki di masa
mendatang.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

<span class="caption">Daftar 10-3: Kode yang diabstraksikan untuk mencari angka
terbesar dalam dua daftar</span>

Fungsi `largest` memiliki parameter bernama `list`, yang mewakili slice konkret
nilai `i32` apa pun yang mungkin kita berikan ke fungsi tersebut. Hasilnya,
saat kita memanggil fungsi ini, kode dijalankan pada nilai spesifik yang kita
berikan.

Singkatnya, berikut adalah langkah-langkah yang kita ambil untuk mengubah kode
dari Daftar 10-2 menjadi Daftar 10-3:

1. Mengidentifikasi kode yang terduplikasi.
2. Mengekstrak kode yang terduplikasi ke dalam badan fungsi dan menentukan input
   serta nilai kembalian kode tersebut pada signature fungsi.
3. Memperbarui kedua bagian kode yang terduplikasi agar memanggil fungsi
   tersebut sebagai gantinya.

Selanjutnya, kita akan menggunakan langkah-langkah yang sama ini dengan generik
untuk mengurangi duplikasi kode. Dengan cara yang sama seperti badan fungsi
dapat beroperasi pada `list` yang abstrak alih-alih nilai spesifik, generik
memungkinkan kode beroperasi pada tipe yang abstrak.

Sebagai contoh, misalkan kita memiliki dua fungsi: satu yang mencari item
terbesar dalam slice nilai `i32` dan satu lagi yang mencari item terbesar dalam
slice nilai `char`. Bagaimana kita menghilangkan duplikasi tersebut? Mari kita
cari tahu!
