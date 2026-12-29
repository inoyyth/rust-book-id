## Menjalankan Kode pada Pembersihan dengan Trait `Drop`

Trait kedua yang penting bagi pola smart pointer adalah `Drop`, yang
memungkinkan Anda menyesuaikan apa yang terjadi ketika suatu nilai hendak keluar
dari cakupan. Anda dapat menyediakan implementasi untuk trait `Drop` pada tipe
apa pun, dan kode tersebut dapat digunakan untuk melepaskan sumber daya seperti
file atau koneksi jaringan.

Kami memperkenalkan `Drop` dalam konteks smart pointer karena fungsionalitas
trait `Drop` hampir selalu digunakan saat mengimplementasikan sebuah smart
pointer. Sebagai contoh, ketika sebuah `Box<T>` di-drop, ia akan
mendealokasikan ruang di heap yang ditunjuk oleh box tersebut.

Di beberapa bahasa pemrograman, untuk beberapa tipe, pemrogram harus memanggil
kode untuk membebaskan memori atau sumber daya setiap kali mereka selesai
menggunakan instance dari tipe tersebut. Contohnya termasuk file handle,
socket, atau lock. Jika mereka lupa, sistem bisa menjadi kelebihan beban dan
mengalami crash. Di Rust, Anda dapat menentukan bahwa potongan kode tertentu
dijalankan kapan pun suatu nilai keluar dari cakupan, dan kompiler akan
menyisipkan kode ini secara otomatis. Akibatnya, Anda tidak perlu berhati-hati
menempatkan kode pembersihan di mana-mana dalam program setiap kali instance
dari tipe tertentu selesai digunakan—Anda tetap tidak akan membocorkan sumber
daya!

Anda menentukan kode yang akan dijalankan ketika nilai keluar dari cakupan
dengan mengimplementasikan trait `Drop`. Trait `Drop` mengharuskan Anda
mengimplementasikan satu method bernama `drop` yang mengambil reference mutable
ke `self`. Untuk melihat kapan Rust memanggil `drop`, mari kita implementasikan
`drop` dengan pernyataan `println!` untuk saat ini.

Daftar 15-14 menunjukkan struct `CustomSmartPointer` yang satu-satunya
fungsionalitas khususnya adalah mencetak `Dropping CustomSmartPointer!` ketika
instance-nya keluar dari cakupan, untuk menunjukkan kapan Rust menjalankan
fungsi `drop`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

<span class="caption">Daftar 15-14: Struct `CustomSmartPointer` yang
mengimplementasikan trait `Drop` tempat kita meletakkan kode pembersihan</span>

Trait `Drop` sudah termasuk dalam prelude, jadi kita tidak perlu membawanya ke
dalam cakupan. Kita mengimplementasikan trait `Drop` pada `CustomSmartPointer`
dan menyediakan implementasi untuk method `drop` yang memanggil `println!`.
Badan fungsi `drop` adalah tempat Anda meletakkan logika apa pun yang ingin
Anda jalankan ketika instance dari tipe Anda keluar dari cakupan. Di sini kita
mencetak sejumlah teks untuk mendemonstrasikan secara visual kapan Rust akan
memanggil `drop`.

Dalam `main`, kita membuat dua instance `CustomSmartPointer` lalu mencetak
`CustomSmartPointers created`. Di akhir `main`, instance `CustomSmartPointer`
kita akan keluar dari cakupan, dan Rust akan memanggil kode yang kita letakkan
di method `drop`, mencetak pesan terakhir kita. Perhatikan bahwa kita tidak
perlu memanggil method `drop` secara eksplisit.

Ketika kita menjalankan program ini, kita akan melihat output berikut:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

Rust secara otomatis memanggil `drop` untuk kita ketika instance kita keluar
dari cakupan, menjalankan kode yang kita tentukan. Variabel di-drop dalam urutan
terbalik dari pembuatannya, sehingga `d` di-drop sebelum `c`. Tujuan contoh ini
adalah memberi Anda panduan visual tentang cara kerja method `drop`; biasanya
Anda akan menentukan kode pembersihan yang perlu dijalankan oleh tipe Anda
alih-alih pesan cetak.

### Men-drop Nilai Lebih Awal dengan `std::mem::drop`

Sayangnya, tidak mudah untuk menonaktifkan fungsionalitas `drop` otomatis.
Menonaktifkan `drop` biasanya tidak diperlukan; inti utama dari trait `Drop`
adalah bahwa hal itu ditangani secara otomatis. Namun sesekali, Anda mungkin
ingin membersihkan suatu nilai lebih awal. Salah satu contohnya adalah saat
menggunakan smart pointer yang mengelola lock: Anda mungkin ingin memaksa
method `drop` yang melepaskan lock sehingga kode lain dalam cakupan yang sama
dapat memperoleh lock tersebut. Rust tidak mengizinkan Anda memanggil method
`drop` milik trait `Drop` secara manual; sebaliknya Anda harus memanggil fungsi
`std::mem::drop` yang disediakan oleh pustaka standar jika ingin memaksa suatu
nilai di-drop sebelum akhir cakupannya.

Jika kita mencoba memanggil method `drop` milik trait `Drop` secara manual
dengan memodifikasi fungsi `main` dari Daftar 15-14, seperti yang ditunjukkan
pada Daftar 15-15, kita akan mendapatkan error kompiler:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

<span class="caption">Daftar 15-15: Mencoba memanggil method `drop` dari trait
`Drop` secara manual untuk membersihkan lebih awal</span>

Ketika kita mencoba mengompilasi kode ini, kita akan mendapatkan error ini:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

Pesan error ini menyatakan bahwa kita tidak diizinkan memanggil `drop` secara
eksplisit. Pesan error tersebut menggunakan istilah _destructor_, yang merupakan
istilah pemrograman umum untuk fungsi yang membersihkan sebuah instance. Sebuah
_destructor_ beranalogi dengan _constructor_, yang membuat sebuah instance.
Fungsi `drop` di Rust adalah salah satu bentuk destructor tertentu.

Rust tidak mengizinkan kita memanggil `drop` secara eksplisit karena Rust tetap
akan memanggil `drop` secara otomatis pada nilai tersebut di akhir `main`. Hal
ini akan menyebabkan error _double free_ karena Rust akan mencoba membersihkan
nilai yang sama dua kali.

Kita tidak dapat menonaktifkan penyisipan `drop` otomatis ketika suatu nilai
keluar dari cakupan, dan kita tidak dapat memanggil method `drop` secara
eksplisit. Jadi, jika kita perlu memaksa suatu nilai dibersihkan lebih awal,
kita menggunakan fungsi `std::mem::drop`.

Fungsi `std::mem::drop` berbeda dari method `drop` dalam trait `Drop`. Kita
memanggilnya dengan meneruskan nilai yang ingin kita paksa drop sebagai
argumen. Fungsi ini ada di prelude, jadi kita dapat memodifikasi `main` di Daftar
15-15 untuk memanggil fungsi `drop`, seperti yang ditunjukkan pada Daftar 15-16:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

<span class="caption">Daftar 15-16: Memanggil `std::mem::drop` untuk men-drop
nilai secara eksplisit sebelum keluar dari cakupan</span>

Menjalankan kode ini akan mencetak hal berikut:

```console
{{#include ../../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

Teks `` Dropping CustomSmartPointer with data `some data`! `` dicetak di antara
teks `CustomSmartPointer created.` dan `CustomSmartPointer dropped before the
end of main.`, yang menunjukkan bahwa kode method `drop` dipanggil untuk
men-drop `c` pada titik tersebut.

Anda dapat menggunakan kode yang ditentukan dalam implementasi trait `Drop`
dengan berbagai cara untuk membuat pembersihan menjadi nyaman dan aman:
misalnya, Anda dapat menggunakannya untuk membuat alokator memori Anda sendiri!
Dengan trait `Drop` dan sistem ownership Rust, Anda tidak perlu ingat untuk
membersihkan karena Rust melakukannya secara otomatis.

Anda juga tidak perlu khawatir tentang masalah yang timbul akibat tidak sengaja
membersihkan nilai yang masih digunakan: sistem ownership yang memastikan
reference selalu valid juga memastikan bahwa `drop` hanya dipanggil sekali
ketika nilai tersebut tidak lagi digunakan.

Sekarang setelah kita memeriksa `Box<T>` dan beberapa karakteristik smart
pointer, mari kita lihat beberapa smart pointer lain yang didefinisikan dalam
pustaka standar.
