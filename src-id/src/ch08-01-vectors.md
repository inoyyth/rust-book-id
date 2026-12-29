## Menyimpan Daftar Nilai dengan Vector

Tipe koleksi pertama yang akan kita lihat adalah `Vec<T>`, yang juga dikenal
sebagai _vector_. Vector memungkinkan Anda menyimpan lebih dari satu nilai dalam
satu struktur data yang menempatkan semua nilai secara berdekatan satu sama
lain di memori. Vector hanya dapat menyimpan nilai dengan tipe yang sama.
Vector berguna ketika Anda memiliki daftar item, seperti baris-baris teks dalam
sebuah file atau harga barang-barang di keranjang belanja.

### Membuat Vector Baru

Untuk membuat vector kosong baru, kita memanggil fungsi `Vec::new`, seperti yang
ditunjukkan pada Daftar 8-1.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

<span class="caption">Daftar 8-1: Membuat vector baru yang kosong untuk
menampung nilai bertipe `i32`</span>

Perhatikan bahwa kita menambahkan anotasi tipe di sini. Karena kita tidak
memasukkan nilai apa pun ke dalam vector ini, Rust tidak mengetahui jenis elemen
apa yang ingin kita simpan. Ini adalah poin penting. Vector diimplementasikan
menggunakan generik; kita akan membahas cara menggunakan generik dengan tipe
Anda sendiri di Bab 10. Untuk saat ini, ketahuilah bahwa tipe `Vec<T>` yang
disediakan oleh pustaka standar dapat menampung tipe apa pun. Saat kita membuat
vector untuk menampung tipe tertentu, kita dapat menentukan tipenya di dalam
tanda kurung siku (`< >`). Pada Daftar 8-1, kita telah memberi tahu Rust bahwa
`Vec<T>` dalam `v` akan menampung elemen bertipe `i32`.

Lebih seringnya, Anda akan membuat `Vec<T>` dengan nilai awal dan Rust akan
menyimpulkan tipe nilai yang ingin Anda simpan, sehingga Anda jarang perlu
melakukan anotasi tipe ini. Rust menyediakan makro `vec!` yang praktis, yang
akan membuat vector baru berisi nilai-nilai yang Anda berikan. Daftar 8-2
membuat `Vec<i32>` baru yang berisi nilai `1`, `2`, dan `3`. Tipe integer-nya
adalah `i32` karena itu adalah tipe integer bawaan (*default*), seperti yang
telah kita bahas di bagian [“Tipe Data”][data-types]<!-- ignore --> pada Bab 3.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

<span class="caption">Daftar 8-2: Membuat vector baru yang berisi beberapa
nilai</span>

Karena kita telah memberikan nilai awal `i32`, Rust dapat menyimpulkan bahwa
tipe `v` adalah `Vec<i32>`, dan anotasi tipe tidak diperlukan. Selanjutnya, kita
akan melihat cara memodifikasi vector.

### Memperbarui Vector

Untuk membuat vector lalu menambahkan elemen ke dalamnya, kita dapat
menggunakan method `push`, seperti yang ditunjukkan pada Daftar 8-3.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

<span class="caption">Daftar 8-3: Menggunakan method `push` untuk menambahkan
nilai ke dalam vector</span>

Seperti halnya variabel apa pun, jika kita ingin dapat mengubah nilainya, kita
perlu membuatnya dapat diubah (_mutable_) menggunakan kata kunci `mut`, seperti
yang dibahas di Bab 3. Angka-angka yang kita masukkan semuanya bertipe `i32`, dan
Rust menyimpulkannya dari data tersebut, sehingga kita tidak memerlukan anotasi
`Vec<i32>`.

### Membaca Elemen Vector

Ada dua cara untuk merujuk ke nilai yang disimpan dalam vector: melalui
pengindeksan (*indexing*) atau menggunakan method `get`. Pada contoh-contoh
berikut, kita telah menambahkan anotasi tipe dari nilai yang dikembalikan oleh
fungsi-fungsi tersebut agar lebih jelas.

Daftar 8-4 menunjukkan kedua cara mengakses nilai dalam vector, dengan sintaks
pengindeksan dan method `get`.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

<span class="caption">Daftar 8-4: Menggunakan sintaks pengindeksan atau method
`get` untuk mengakses item dalam vector</span>

Perhatikan beberapa detail di sini. Kita menggunakan nilai indeks `2` untuk
mendapatkan elemen ketiga karena vector diindeks dengan angka, dimulai dari nol.
Menggunakan `&` dan `[]` memberi kita reference ke elemen pada nilai indeks
tersebut. Ketika kita menggunakan method `get` dengan indeks yang diteruskan
sebagai argumen, kita mendapatkan `Option<&T>` yang dapat kita gunakan bersama
`match`.

Alasan Rust menyediakan dua cara untuk merujuk ke suatu elemen ini adalah agar
Anda dapat memilih bagaimana perilaku program saat Anda mencoba menggunakan
nilai indeks di luar rentang elemen yang ada. Sebagai contoh, mari kita lihat
apa yang terjadi ketika kita memiliki vector berisi lima elemen lalu kita
mencoba mengakses elemen pada indeks 100 dengan masing-masing teknik, seperti
yang ditunjukkan pada Daftar 8-5.

```rust,should_panic,panics
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

<span class="caption">Daftar 8-5: Mencoba mengakses elemen pada indeks 100
dalam vector yang berisi lima elemen</span>

Saat kita menjalankan kode ini, metode `[]` yang pertama akan menyebabkan
program mengalami panik karena merujuk ke elemen yang tidak ada. Metode ini
paling tepat digunakan ketika Anda ingin program Anda berhenti mendadak
(*crash*) jika ada upaya untuk mengakses elemen melewati akhir vector.

Ketika method `get` diberi indeks yang berada di luar vector, ia mengembalikan
`None` tanpa mengalami panik. Anda sebaiknya menggunakan method ini jika
pengaksesan elemen di luar rentang vector sesekali dapat terjadi dalam keadaan
normal. Kode Anda kemudian akan memiliki logika untuk menangani apakah hasilnya
`Some(&element)` atau `None`, seperti yang dibahas di Bab 6. Misalnya, indeks
tersebut bisa berasal dari seseorang yang memasukkan angka. Jika mereka tidak
sengaja memasukkan angka yang terlalu besar dan program mendapatkan nilai
`None`, Anda dapat memberi tahu pengguna berapa banyak item yang ada di vector
saat ini dan memberi mereka kesempatan lain untuk memasukkan nilai yang valid.
Hal itu jauh lebih ramah pengguna daripada membuat program crash karena salah
ketik!

Ketika program memiliki reference yang valid, *borrow checker* menegakkan aturan
ownership dan borrowing (yang dibahas di Bab 4) untuk memastikan reference ini
dan reference lainnya ke isi vector tetap valid. Ingat aturan yang menyatakan
bahwa Anda tidak boleh memiliki reference yang dapat diubah (*mutable*) dan
reference yang tidak dapat diubah (*immutable*) dalam cakupan yang sama. Aturan
tersebut berlaku pada Daftar 8-6, di mana kita memegang reference immutable ke
elemen pertama dalam vector dan mencoba menambahkan elemen ke bagian akhir.
Program ini tidak akan berjalan jika kita juga mencoba merujuk ke elemen
tersebut nanti di dalam fungsi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

<span class="caption">Daftar 8-6: Mencoba menambahkan elemen ke vector sambil
memegang reference ke suatu item</span>

Mengompilasi kode ini akan menghasilkan kesalahan berikut:

```console
{{#include ../../listings/ch08-common-collections/listing-08-06/output.txt}}
```

Kode pada Daftar 8-6 mungkin terlihat seharusnya dapat berjalan: mengapa
reference ke elemen pertama harus peduli dengan perubahan di akhir vector?
Kesalahan ini disebabkan oleh cara kerja vector: karena vector menempatkan nilai
secara berdekatan satu sama lain di memori, menambahkan elemen baru ke akhir
vector mungkin memerlukan pengalokasian memori baru dan penyalinan elemen-elemen
lama ke ruang baru, jika tidak ada cukup ruang untuk menempatkan semua elemen
secara berdekatan di tempat vector saat ini disimpan. Dalam kasus tersebut,
reference ke elemen pertama akan menunjuk ke memori yang telah dibebaskan
(*deallocated*). Aturan borrowing mencegah program berakhir dalam situasi
seperti itu.

> Catatan: Untuk informasi lebih lanjut tentang detail implementasi tipe
> `Vec<T>`, lihat [“The Rustonomicon”][nomicon].

### Melakukan Iterasi pada Nilai-Nilai dalam Vector

Untuk mengakses setiap elemen dalam vector secara bergantian, kita akan
melakukan iterasi melalui semua elemen daripada menggunakan indeks untuk
mengaksesnya satu per satu. Daftar 8-7 menunjukkan cara menggunakan loop `for`
untuk mendapatkan reference immutable ke setiap elemen dalam vector bernilai
`i32` dan mencetaknya.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

<span class="caption">Daftar 8-7: Mencetak setiap elemen dalam vector dengan
melakukan iterasi pada elemen-elemennya menggunakan loop `for`</span>

Kita juga dapat melakukan iterasi pada reference mutable ke setiap elemen dalam
vector mutable untuk membuat perubahan pada semua elemen. Loop `for` pada
Daftar 8-8 akan menambahkan `50` ke setiap elemen.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

<span class="caption">Daftar 8-8: Melakukan iterasi pada reference mutable ke
elemen-elemen dalam vector</span>

Untuk mengubah nilai yang dirujuk oleh reference mutable, kita harus menggunakan
operator dereference `*` untuk mencapai nilai di dalam `i` sebelum kita dapat
menggunakan operator `+=`. Kita akan membahas lebih lanjut tentang operator
dereference di bagian [“Mengikuti Pointer ke Nilai dengan Operator
Dereference”][deref]<!-- ignore --> pada Bab 15.

Melakukan iterasi pada vector, baik secara immutable maupun mutable, aman karena
aturan borrow checker. Jika kita mencoba menyisipkan atau menghapus item di
dalam badan loop `for` pada Daftar 8-7 dan Daftar 8-8, kita akan mendapatkan
kesalahan kompiler yang mirip dengan yang kita dapatkan pada kode di Daftar 8-6.
Reference ke vector yang dipegang oleh loop `for` mencegah modifikasi secara
bersamaan terhadap keseluruhan vector.

### Menggunakan Enum untuk Menyimpan Beberapa Tipe

Vector hanya dapat menyimpan nilai dengan tipe yang sama. Hal ini bisa terasa
kurang praktis; pasti ada kasus penggunaan di mana kita perlu menyimpan daftar
item dengan tipe yang berbeda. Untungnya, varian-varian dari sebuah enum
didefinisikan di bawah tipe enum yang sama, jadi ketika kita membutuhkan satu
tipe untuk merepresentasikan elemen dari berbagai tipe, kita dapat
mendefinisikan dan menggunakan enum!

Misalnya, katakanlah kita ingin mengambil nilai dari sebuah baris dalam
spreadsheet di mana beberapa kolom di baris tersebut berisi integer, beberapa
berisi angka floating-point, dan beberapa berisi string. Kita dapat
mendefinisikan enum yang varian-variannya akan menampung tipe nilai yang
berbeda, dan semua varian enum tersebut akan dianggap bertipe sama: yaitu tipe
enum itu sendiri. Kemudian kita dapat membuat vector untuk menampung enum
tersebut sehingga, pada akhirnya, vector itu menampung berbagai tipe. Kita telah
mendemonstrasikannya pada Daftar 8-9.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

<span class="caption">Daftar 8-9: Mendefinisikan `enum` untuk menyimpan nilai
dengan tipe berbeda dalam satu vector</span>

Rust perlu mengetahui tipe apa saja yang akan ada di dalam vector pada waktu
kompilasi sehingga ia tahu persis berapa banyak memori di heap yang dibutuhkan
untuk menyimpan setiap elemen. Kita juga harus eksplisit mengenai tipe apa saja
yang diizinkan dalam vector ini. Jika Rust mengizinkan vector menampung tipe apa
pun, akan ada kemungkinan satu atau lebih tipe tersebut menyebabkan kesalahan
pada operasi yang dilakukan terhadap elemen vector. Menggunakan enum ditambah
ekspresi `match` berarti Rust akan memastikan pada waktu kompilasi bahwa setiap
kemungkinan kasus telah ditangani, seperti yang dibahas di Bab 6.

Jika Anda tidak mengetahui himpunan lengkap tipe yang akan didapatkan program
pada waktu proses (*runtime*) untuk disimpan dalam vector, teknik enum tidak
akan berhasil. Sebagai gantinya, Anda dapat menggunakan *trait object*, yang
akan kita bahas di Bab 17.

Sekarang setelah kita membahas beberapa cara paling umum untuk menggunakan
vector, pastikan untuk meninjau [dokumentasi API][vec-api]<!-- ignore --> untuk
melihat banyak method berguna lainnya yang didefinisikan pada `Vec<T>` oleh
pustaka standar. Misalnya, selain `push`, ada method `pop` yang menghapus dan
mengembalikan elemen terakhir.

### Men-drop Vector Juga Men-drop Elemen-Elemennya

Seperti `struct` lainnya, sebuah vector dibebaskan ketika keluar dari cakupan,
seperti yang diberi anotasi pada Daftar 8-10.

```rust
{{#rustdoc_include ../../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

<span class="caption">Daftar 8-10: Menunjukkan di mana vector dan
elemen-elemennya di-drop</span>

Ketika vector di-drop, seluruh isinya juga ikut di-drop, yang berarti integer
yang ditampungnya akan dibersihkan. Borrow checker memastikan bahwa setiap
reference ke isi vector hanya digunakan selama vector itu sendiri masih valid.

Mari kita beralih ke tipe koleksi berikutnya: `String`!

[data-types]: ch03-02-data-types.html#tipe-data
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator
