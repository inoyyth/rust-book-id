## Kesalahan yang Tidak Dapat Dipulihkan dengan `panic!`

Terkadang, hal buruk terjadi di dalam kode Anda, dan tidak ada yang bisa Anda
lakukan untuk mengatasinya. Dalam kasus seperti ini, Rust memiliki makro
`panic!`. Ada dua cara untuk menyebabkan kepanikan dalam praktik: dengan
melakukan tindakan yang membuat kode kita panik (seperti mengakses array
melewati batas akhirnya) atau dengan memanggil makro `panic!` secara eksplisit.
Dalam kedua kasus tersebut, kita menyebabkan kepanikan di dalam program kita.
Secara default, kepanikan ini akan mencetak pesan kegagalan, melakukan *unwind*,
membersihkan *stack*, lalu keluar. Melalui sebuah variabel lingkungan
(*environment variable*), Anda juga dapat meminta Rust menampilkan *call
stack* saat terjadi panik agar lebih mudah melacak sumber kepanikan tersebut.

> ### Melakukan Unwind pada Stack atau Menghentikan Paksa (Abort) sebagai Respons terhadap Panik
>
> Secara default, ketika terjadi panik, program mulai melakukan _unwinding_,
> yang berarti Rust menelusuri balik *stack* dan membersihkan data dari setiap
> fungsi yang ditemuinya. Namun, penelusuran balik dan pembersihan ini memakan
> banyak pekerjaan. Oleh karena itu, Rust memungkinkan Anda memilih alternatif
> untuk langsung melakukan _aborting_, yang mengakhiri program tanpa melakukan
> pembersihan.
>
> Memori yang tadinya digunakan oleh program kemudian harus dibersihkan oleh
> sistem operasi. Jika dalam proyek Anda perlu membuat biner hasil kompilasi
> sekecil mungkin, Anda dapat beralih dari *unwinding* ke *aborting* saat
> terjadi panik dengan menambahkan `panic = 'abort'` ke bagian `[profile]` yang
> sesuai di file _Cargo.toml_ Anda. Misalnya, jika Anda ingin langsung
> menghentikan program saat panik dalam mode rilis (*release*), tambahkan ini:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

Mari kita coba memanggil `panic!` dalam program sederhana:

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,panics
{{#rustdoc_include ../../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

Saat Anda menjalankan program tersebut, Anda akan melihat sesuatu seperti ini:

```console
{{#include ../../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

Pemanggilan `panic!` menyebabkan pesan kesalahan yang tercantum pada dua baris
terakhir. Baris pertama menampilkan pesan panik kita dan lokasi dalam kode
sumber tempat terjadinya panik: _src/main.rs:2:5_ menunjukkan bahwa itu berada
di baris kedua, karakter kelima dari file _src/main.rs_ kita.

Dalam kasus ini, baris yang ditunjukkan adalah bagian dari kode kita, dan jika
kita pergi ke baris tersebut, kita melihat pemanggilan makro `panic!`. Dalam
kasus lain, pemanggilan `panic!` mungkin berada di dalam kode yang dipanggil
oleh kode kita, dan nama file serta nomor baris yang dilaporkan oleh pesan
kesalahan akan berupa kode milik orang lain tempat makro `panic!` dipanggil,
bukan baris kode kita yang pada akhirnya memicu pemanggilan `panic!` tersebut.
Kita dapat menggunakan *backtrace* dari fungsi-fungsi yang menjadi asal
pemanggilan `panic!` untuk menemukan bagian kode kita yang menyebabkan masalah.
Kita akan membahas *backtrace* secara lebih rinci berikutnya.

### Menggunakan Backtrace `panic!`

Mari kita lihat contoh lain untuk mengetahui seperti apa rasanya ketika
pemanggilan `panic!` berasal dari sebuah pustaka (*library*) karena adanya bug
di dalam kode kita, bukan karena kode kita memanggil makro tersebut secara
langsung. Daftar 9-1 memiliki kode yang mencoba mengakses indeks dalam sebuah
vector di luar rentang indeks yang valid.

<span class="filename">Nama file: src/main.rs</span>

```rust,should_panic,panics
{{#rustdoc_include ../../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

<span class="caption">Daftar 9-1: Mencoba mengakses elemen melewati batas akhir
vector, yang akan menyebabkan pemanggilan ke `panic!`</span>

Di sini, kita mencoba mengakses elemen ke-100 dari vector kita (yang berada di
indeks 99 karena pengindeksan dimulai dari nol), padahal vector tersebut hanya
memiliki 3 elemen. Dalam situasi ini, Rust akan panik. Penggunaan `[]` seharusnya
mengembalikan sebuah elemen, tetapi jika Anda memberikan indeks yang tidak
valid, tidak ada elemen yang dapat dikembalikan Rust di sini yang benar.

Dalam bahasa C, mencoba membaca melewati batas akhir struktur data adalah
perilaku tidak terdefinisi (*undefined behavior*). Anda mungkin mendapatkan apa
pun yang ada di lokasi memori yang berkorespondensi dengan elemen tersebut
dalam struktur data, meskipun memori itu bukan milik struktur data tersebut. Ini
disebut _buffer overread_ dan dapat menyebabkan kerentanan keamanan jika
penyerang mampu memanipulasi indeks sedemikian rupa sehingga dapat membaca data
yang seharusnya tidak boleh mereka akses yang tersimpan setelah struktur data
tersebut.

Untuk melindungi program Anda dari kerentanan semacam ini, jika Anda mencoba
membaca elemen pada indeks yang tidak ada, Rust akan menghentikan eksekusi dan
menolak untuk melanjutkan. Mari kita coba dan lihat hasilnya:

```console
{{#include ../../listings/ch09-error-handling/listing-09-01/output.txt}}
```

Kesalahan ini menunjuk ke baris 4 pada `main.rs` kita tempat kita mencoba
mengakses indeks 99. Baris catatan berikutnya memberi tahu kita bahwa kita dapat
mengatur variabel lingkungan `RUST_BACKTRACE` untuk mendapatkan *backtrace*
mengenai apa tepatnya yang terjadi hingga menyebabkan kesalahan tersebut.
Sebuah _backtrace_ adalah daftar semua fungsi yang telah dipanggil untuk sampai
ke titik ini. *Backtrace* di Rust bekerja sebagaimana di bahasa lain: kunci
untuk membaca *backtrace* adalah memulai dari atas dan membaca hingga Anda
melihat file yang Anda tulis sendiri. Itulah titik tempat masalah berasal.
Baris-baris di atas titik tersebut adalah kode yang dipanggil oleh kode Anda;
baris-baris di bawahnya adalah kode yang memanggil kode Anda. Baris sebelum dan
sesudah ini mungkin mencakup kode inti Rust, kode pustaka standar, atau crate
yang Anda gunakan. Mari kita coba mendapatkan *backtrace* dengan mengatur
variabel lingkungan `RUST_BACKTRACE` ke nilai apa pun selain 0. Daftar 9-2
menunjukkan keluaran yang serupa dengan apa yang akan Anda lihat.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at 'index out of bounds: the len is 3 but the index is 99', src/main.rs:4:5
stack backtrace:
   0: rust_begin_unwind
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/std/src/panicking.rs:584:5
   1: core::panicking::panic_fmt
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/core/src/panicking.rs:142:14
   2: core::panicking::panic_bounds_check
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/core/src/panicking.rs:84:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/core/src/slice/index.rs:242:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/core/src/slice/index.rs:18:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/alloc/src/vec/mod.rs:2591:9
   6: panic::main
             at ./src/main.rs:4:5
   7: core::ops::function::FnOnce::call_once
             at /rustc/e092d0b6b43f2de967af0887873151bb1c0b18d3/library/core/src/ops/function.rs:248:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

<span class="caption">Daftar 9-2: *Backtrace* yang dihasilkan oleh pemanggilan
`panic!` yang ditampilkan ketika variabel lingkungan `RUST_BACKTRACE`
diatur</span>

Itu keluaran yang cukup panjang! Keluaran persis yang Anda lihat mungkin
berbeda tergantung pada sistem operasi dan versi Rust Anda. Agar bisa
mendapatkan *backtrace* dengan informasi ini, simbol debug (*debug symbols*)
harus diaktifkan. Simbol debug diaktifkan secara default saat menggunakan
`cargo build` atau `cargo run` tanpa flag `--release`, seperti yang kita lakukan
di sini.

Pada keluaran di Daftar 9-2, baris 6 dari *backtrace* menunjuk ke baris dalam
proyek kita yang menyebabkan masalah: baris 4 dari _src/main.rs_. Jika kita
tidak ingin program kita panik, kita harus memulai penyelidikan dari lokasi yang
ditunjuk oleh baris pertama yang menyebutkan file yang kita tulis. Pada Daftar
9-1, tempat kita sengaja menulis kode yang akan panik, cara memperbaiki
kepanikan tersebut adalah dengan tidak meminta elemen di luar rentang indeks
vector. Ketika kode Anda panik di masa mendatang, Anda perlu mencari tahu
tindakan apa yang diambil kode dengan nilai apa hingga menyebabkan panik, serta
apa yang seharusnya dilakukan kode sebagai gantinya.

Kita akan kembali membahas `panic!` dan kapan kita harus serta tidak boleh
menggunakan `panic!` untuk menangani kondisi kesalahan di bagian
[“`panic!` atau jangan `panic!`”][to-panic-or-not-to-panic]<!-- ignore --> nanti
di bab ini. Selanjutnya, kita akan melihat cara memulihkan diri dari kesalahan
menggunakan `Result`.

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#panic-atau-jangan-panic
