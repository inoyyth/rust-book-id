## Mengontrol Bagaimana Tes Dijalankan

Sama seperti `cargo run` mengompilasi kode Anda lalu menjalankan binari yang
dihasilkan, `cargo test` mengompilasi kode Anda dalam mode tes dan menjalankan
binari tes yang dihasilkan. Perilaku default dari binari yang dihasilkan oleh
`cargo test` adalah menjalankan semua tes secara paralel dan menangkap output
yang dihasilkan selama proses pengujian, mencegah output tersebut ditampilkan
dan mempermudah membaca output yang berkaitan dengan hasil tes. Namun, Anda
dapat menentukan opsi baris perintah untuk mengubah perilaku default ini.

Beberapa opsi baris perintah ditujukan untuk `cargo test`, dan beberapa lainnya
untuk binari tes yang dihasilkan. Untuk memisahkan kedua jenis argumen ini, Anda
mencantumkan argumen yang ditujukan untuk `cargo test`, diikuti dengan pemisah
`--`, dan kemudian argumen yang ditujukan untuk binari tes. Menjalankan `cargo
test --help` menampilkan opsi yang dapat Anda gunakan dengan `cargo test`, dan
menjalankan `cargo test -- --help` menampilkan opsi yang dapat Anda gunakan
setelah pemisah.

### Menjalankan Tes secara Paralel atau Berurutan

Ketika Anda menjalankan beberapa tes, secara default tes-tes tersebut berjalan
secara paralel menggunakan thread, yang berarti tes selesai lebih cepat dan
Anda mendapatkan umpan balik lebih cepat. Karena tes-tes berjalan pada waktu
yang bersamaan, Anda harus memastikan tes Anda tidak bergantung satu sama lain
atau pada status bersama (*shared state*) apa pun, termasuk lingkungan bersama,
seperti direktori kerja saat ini (*current working directory*) atau variabel
lingkungan (*environment variable*).

Sebagai contoh, katakanlah setiap tes Anda menjalankan kode yang membuat file
di disk bernama _test-output.txt_ dan menulis beberapa data ke file tersebut.
Kemudian setiap tes membaca data di file itu dan menegaskan bahwa file
tersebut berisi nilai tertentu, yang berbeda di setiap tes. Karena tes-tes
berjalan pada saat yang sama, satu tes mungkin menimpa file tersebut di antara
waktu tes lain menulis dan membaca file. Tes kedua kemudian akan gagal, bukan
karena kodenya salah melainkan karena tes-tes tersebut saling mengganggu saat
berjalan secara paralel. Satu solusi adalah memastikan setiap tes menulis ke
file yang berbeda; solusi lainnya adalah menjalankan tes satu per satu.

Jika Anda tidak ingin menjalankan tes secara paralel atau jika Anda menginginkan
kontrol yang lebih terperinci atas jumlah thread yang digunakan, Anda dapat
mengirimkan flag `--test-threads` beserta jumlah thread yang ingin Anda gunakan
ke binari tes. Perhatikan contoh berikut:

```console
$ cargo test -- --test-threads=1
```

Kita mengatur jumlah thread tes menjadi `1`, yang memberi tahu program untuk
tidak menggunakan paralelisme sama sekali. Menjalankan tes menggunakan satu
thread akan memakan waktu lebih lama daripada menjalankannya secara paralel,
tetapi tes-tes tersebut tidak akan saling mengganggu jika berbagi status.

### Menampilkan Output Fungsi

Secara default, jika suatu tes lulus, pustaka pengujian Rust menangkap apa pun
yang dicetak ke standard output. Misalnya, jika kita memanggil `println!` dalam
sebuah tes dan tes tersebut lulus, kita tidak akan melihat output `println!` di
terminal; kita hanya akan melihat baris yang menunjukkan tes tersebut lulus.
Jika sebuah tes gagal, kita akan melihat apa pun yang dicetak ke standard
output bersama bagian lain dari pesan kegagalan.

Sebagai contoh, Daftar 11-10 memiliki fungsi sederhana yang mencetak nilai
parameternya dan mengembalikan 10, serta satu tes yang lulus dan satu tes yang
gagal.

<span class="filename">Nama file: src/lib.rs</span>

```rust,panics,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

<span class="caption">Daftar 11-10: Tes untuk fungsi yang memanggil
`println!`</span>

Ketika kita menjalankan tes ini dengan `cargo test`, kita akan melihat output
berikut:

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

Perhatikan bahwa tidak ada bagian dalam output ini yang menampilkan `I got
the value 4`, yang merupakan teks yang dicetak ketika tes yang lulus berjalan.
Output tersebut telah ditangkap. Output dari tes yang gagal, `I got the value
8`, muncul di bagian ringkasan output tes, yang juga menampilkan penyebab
kegagalan tes.

Jika kita ingin melihat nilai yang dicetak untuk tes yang lulus juga, kita
dapat memberi tahu Rust untuk turut menampilkan output dari tes yang berhasil
dengan `--show-output`.

```console
$ cargo test -- --show-output
```

Ketika kita menjalankan tes pada Daftar 11-10 lagi dengan flag
`--show-output`, kita melihat output berikut:

```console
{{#include ../../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Menjalankan Sebagian Tes Berdasarkan Nama

Terkadang, menjalankan seluruh rangkaian tes (*test suite*) dapat memakan waktu
lama. Jika Anda sedang mengerjakan kode di area tertentu, Anda mungkin hanya
ingin menjalankan tes yang berkaitan dengan kode tersebut. Anda dapat memilih
tes mana yang akan dijalankan dengan meneruskan nama atau nama-nama tes yang
ingin Anda jalankan sebagai argumen ke `cargo test`.

Untuk mendemonstrasikan cara menjalankan sebagian tes, pertama-tama kita akan
membuat tiga tes untuk fungsi `add_two` kita, seperti yang ditunjukkan pada
Daftar 11-11, lalu memilih mana yang akan dijalankan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

<span class="caption">Daftar 11-11: Tiga tes dengan tiga nama berbeda</span>

Jika kita menjalankan tes tanpa meneruskan argumen apa pun, seperti yang kita
lihat sebelumnya, semua tes akan berjalan secara paralel:

```console
{{#include ../../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Menjalankan Satu Tes

Kita dapat meneruskan nama fungsi tes mana saja ke `cargo test` untuk hanya
menjalankan tes tersebut:

```console
{{#include ../../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Hanya tes dengan nama `one_hundred` yang berjalan; dua tes lainnya tidak cocok
dengan nama itu. Output tes memberi tahu kita bahwa kita memiliki tes lain yang
tidak dijalankan dengan menampilkan `2 filtered out` di bagian akhir.

Kita tidak dapat menentukan nama beberapa tes dengan cara ini; hanya nilai
pertama yang diberikan ke `cargo test` yang akan digunakan. Namun, ada cara untuk
menjalankan beberapa tes sekaligus.

#### Memfilter untuk Menjalankan Beberapa Tes

Kita dapat menentukan sebagian dari nama tes, dan setiap tes yang namanya cocok
dengan nilai tersebut akan dijalankan. Misalnya, karena dua dari nama tes kita
mengandung `add`, kita dapat menjalankan keduanya dengan menjalankan `cargo
test add`:

```console
{{#include ../../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

Perintah ini menjalankan semua tes dengan `add` pada namanya dan menyaring
keluar tes bernama `one_hundred`. Perhatikan juga bahwa modul tempat suatu tes
berada menjadi bagian dari nama tes tersebut, sehingga kita dapat menjalankan
semua tes dalam suatu modul dengan memfilter berdasarkan nama modulnya.

### Mengabaikan Beberapa Tes Kecuali Diminta Secara Khusus

Terkadang beberapa tes tertentu bisa memakan waktu sangat lama untuk
dieksekusi, sehingga Anda mungkin ingin mengecualikannya pada sebagian besar
eksekusi `cargo test`. Daripada mencantumkan semua tes yang ingin Anda jalankan
sebagai argumen, Anda dapat menganotasi tes yang memakan waktu lama tersebut
menggunakan atribut `ignore` untuk mengecualikannya, seperti yang ditunjukkan
di sini:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs}}
```

Setelah `#[test]` kita menambahkan baris `#[ignore]` pada tes yang ingin kita
kecualikan. Sekarang ketika kita menjalankan tes kita, `it_works` berjalan,
tetapi `expensive_test` tidak:

```console
{{#include ../../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

Fungsi `expensive_test` tercantum sebagai `ignored`. Jika kita ingin
menjalankan hanya tes yang diabaikan, kita dapat menggunakan `cargo test --
--ignored`:

```console
{{#include ../../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

Dengan mengontrol tes mana yang dijalankan, Anda dapat memastikan hasil `cargo
test` Anda tetap cepat. Ketika Anda berada pada titik di mana masuk akal untuk
memeriksa hasil tes yang bertanda `ignored` dan Anda memiliki waktu untuk
menunggu hasilnya, Anda dapat menjalankan `cargo test -- --ignored` sebagai
gantinya. Jika Anda ingin menjalankan semua tes baik yang diabaikan maupun
tidak, Anda dapat menjalankan `cargo test -- --include-ignored`.
