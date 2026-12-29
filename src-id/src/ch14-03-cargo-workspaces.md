## Ruang Kerja Cargo

Di Bab 12, kita membangun sebuah package yang menyertakan sebuah binary crate
dan sebuah library crate. Seiring berkembangnya proyek Anda, Anda mungkin
mendapati bahwa library crate tersebut terus membesar dan Anda ingin memecah
package Anda lebih lanjut menjadi beberapa library crate. Cargo menawarkan fitur
yang disebut _ruang kerja_ (_workspace_) yang dapat membantu mengelola beberapa
package terkait yang dikembangkan secara bersamaan.

### Membuat Ruang Kerja

Sebuah _ruang kerja_ (_workspace_) adalah sekumpulan package yang berbagi
_Cargo.lock_ dan direktori output yang sama. Mari kita buat proyek menggunakan
workspace—kita akan menggunakan kode sederhana agar kita dapat berkonsentrasi
pada struktur workspace tersebut. Ada beberapa cara untuk menyusun workspace,
jadi kita hanya akan menunjukkan satu cara yang umum. Kita akan memiliki
workspace yang berisi satu binari dan dua library. Binari tersebut, yang akan
menyediakan fungsionalitas utama, akan bergantung pada dua library tersebut.
Satu library akan menyediakan fungsi `add_one`, dan library kedua menyediakan
fungsi `add_two`. Ketiga crate ini akan menjadi bagian dari workspace yang sama.
Kita akan memulai dengan membuat direktori baru untuk workspace:

```console
$ mkdir add
$ cd add
```

Selanjutnya, di direktori _add_, kita membuat file _Cargo.toml_ yang akan
mengonfigurasi keseluruhan workspace. File ini tidak akan memiliki bagian
`[package]`. Sebagai gantinya, file ini akan dimulai dengan bagian
`[workspace]` yang memungkinkan kita menambahkan anggota ke workspace dengan
menentukan jalur ke package dengan binary crate kita; dalam hal ini, jalur
tersebut adalah _adder_:

<span class="filename">Nama file: Cargo.toml</span>

```toml
{{#include ../../listings/ch14-more-about-cargo/no-listing-01-workspace-with-adder-crate/add/Cargo.toml}}
```

Selanjutnya, kita akan membuat binary crate `adder` dengan menjalankan `cargo
new` di dalam direktori _add_:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-01-adder-crate/add
rm -rf adder
cargo new adder
copy output below
-->

```console
$ cargo new adder
     Created binary (application) `adder` package
```

Pada titik ini, kita dapat membangun workspace dengan menjalankan `cargo
build`. File-file di direktori _add_ Anda seharusnya terlihat seperti ini:

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

Workspace ini memiliki satu direktori _target_ di tingkat atas tempat artefak
hasil kompilasi akan ditempatkan; package `adder` tidak memiliki direktori
_target_-nya sendiri. Bahkan jika kita menjalankan `cargo build` dari dalam
direktori _adder_, artefak hasil kompilasi akan tetap berakhir di _add/target_
alih-alih _add/adder/target_. Cargo menyusun direktori _target_ dalam sebuah
workspace seperti ini karena crate-crate dalam suatu workspace memang dimaksudkan
untuk saling bergantung satu sama lain. Jika setiap crate memiliki direktori
_target_-nya sendiri, setiap crate harus mengompilasi ulang setiap crate lain di
dalam workspace untuk menempatkan artefak di direktori _target_-nya sendiri.
Dengan berbagi satu direktori _target_, crate-crate tersebut dapat menghindari
pembangunan ulang yang tidak perlu.

### Membuat Package Kedua di Workspace

Selanjutnya, mari kita buat package anggota lain di dalam workspace dan beri
nama `add_one`. Ubah _Cargo.toml_ tingkat atas untuk menentukan jalur _add_one_
dalam daftar `members`:

<span class="filename">Nama file: Cargo.toml</span>

```toml
{{#include ../../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/Cargo.toml}}
```

Kemudian hasilkan library crate baru bernama `add_one`:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-02-add-one/add
rm -rf add_one
cargo new add_one --lib
copy output below
-->

```console
$ cargo new add_one --lib
     Created library `add_one` package
```

Direktori _add_ Anda sekarang seharusnya memiliki direktori dan file berikut:

```text
├── Cargo.lock
├── Cargo.toml
├── add_one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

Di dalam file _add_one/src/lib.rs_, mari kita tambahkan fungsi `add_one`:

<span class="filename">Nama file: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/add_one/src/lib.rs}}
```

Sekarang kita dapat membuat package `adder` yang berisi binari kita bergantung
pada package `add_one` yang memiliki library kita. Pertama, kita perlu
menambahkan dependensi jalur ke `add_one` di _adder/Cargo.toml_.

<span class="filename">Nama file: adder/Cargo.toml</span>

```toml
{{#include ../../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/adder/Cargo.toml:6:7}}
```

Cargo tidak berasumsi bahwa crate-crate dalam sebuah workspace akan saling
bergantung, jadi kita harus eksplisit mengenai hubungan dependensinya.

Selanjutnya, mari gunakan fungsi `add_one` (dari crate `add_one`) di dalam
crate `adder`. Buka file _adder/src/main.rs_ dan tambahkan baris `use` di bagian
atas untuk membawa library crate `add_one` yang baru ke dalam cakupan. Lalu
ubah fungsi `main` untuk memanggil fungsi `add_one`, seperti pada Daftar 14-7.

<span class="filename">Nama file: adder/src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-07/add/adder/src/main.rs}}
```

<span class="caption">Daftar 14-7: Menggunakan library crate `add_one` dari
crate `adder`</span>

Mari kita bangun workspace dengan menjalankan `cargo build` di direktori _add_
tingkat atas!

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.68s
```

Untuk menjalankan binary crate dari direktori _add_, kita dapat menentukan
package mana di dalam workspace yang ingin kita jalankan dengan menggunakan
argumen `-p` dan nama package bersama `cargo run`:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo run -p adder
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo run -p adder
    Finished dev [unoptimized + debuginfo] target(s) in 0.0s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

Perintah ini menjalankan kode di _adder/src/main.rs_, yang bergantung pada
crate `add_one`.

#### Bergantung pada Package Eksternal dalam Workspace

Perhatikan bahwa workspace hanya memiliki satu file _Cargo.lock_ di tingkat
atas, alih-alih memiliki _Cargo.lock_ di setiap direktori crate. Hal ini
memastikan bahwa semua crate menggunakan versi yang sama dari semua dependensi.
Jika kita menambahkan package `rand` ke file _adder/Cargo.toml_ dan
_add_one/Cargo.toml_, Cargo akan menyelesaikan keduanya ke satu versi `rand`
dan mencatatnya di satu file _Cargo.lock_ tersebut. Membuat semua crate dalam
workspace menggunakan dependensi yang sama berarti crate-crate tersebut akan
selalu kompatibel satu sama lain. Mari tambahkan crate `rand` ke bagian
`[dependencies]` di file _add_one/Cargo.toml_ sehingga kita dapat menggunakan
crate `rand` di dalam crate `add_one`:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:
* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
-->

<span class="filename">Nama file: add_one/Cargo.toml</span>

```toml
{{#include ../../listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add/add_one/Cargo.toml:6:7}}
```

Sekarang kita dapat menambahkan `use rand;` ke file _add_one/src/lib.rs_, dan
membangun seluruh workspace dengan menjalankan `cargo build` di direktori _add_
akan mengunduh dan mengompilasi crate `rand`. Kita akan mendapatkan satu
peringatan karena kita tidak merujuk ke `rand` yang telah kita bawa ke dalam
cakupan:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
    Updating crates.io index
  Downloaded rand v0.8.5
   --snip--
   Compiling rand v0.8.5
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: `add_one` (lib) generated 1 warning
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 10.18s
```

File _Cargo.lock_ tingkat atas sekarang berisi informasi mengenai dependensi
`add_one` pada `rand`. Namun, meskipun `rand` digunakan di suatu tempat di dalam
workspace, kita tidak dapat menggunakannya di crate lain dalam workspace
kecuali kita menambahkan `rand` ke file _Cargo.toml_ mereka juga. Sebagai
contoh, jika kita menambahkan `use rand;` ke file _adder/src/main.rs_ untuk
package `adder`, kita akan mendapatkan kesalahan:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-03-use-rand/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
  --snip--
   Compiling adder v0.1.0 (file:///projects/add/adder)
error[E0432]: unresolved import `rand`
 --> adder/src/main.rs:2:5
  |
2 | use rand;
  |     ^^^^ no external crate `rand`
```

Untuk memperbaikinya, edit file _Cargo.toml_ untuk package `adder` dan tunjukkan
bahwa `rand` juga merupakan dependensi baginya. Membangun package `adder` akan
menambahkan `rand` ke daftar dependensi untuk `adder` di _Cargo.lock_, tetapi
tidak ada salinan tambahan `rand` yang akan diunduh. Cargo telah memastikan
bahwa setiap crate di setiap package dalam workspace yang menggunakan package
`rand` akan menggunakan versi yang sama, sehingga menghemat ruang dan
memastikan bahwa crate-crate di dalam workspace akan saling kompatibel.

#### Menambahkan Tes ke Workspace

Untuk peningkatan lainnya, mari tambahkan tes untuk fungsi `add_one::add_one`
di dalam crate `add_one`:

<span class="filename">Nama file: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add/add_one/src/lib.rs}}
```

Sekarang jalankan `cargo test` di direktori _add_ tingkat atas. Menjalankan
`cargo test` di workspace yang tersusun seperti ini akan menjalankan tes untuk
semua crate di dalam workspace:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test
copy output below; the output updating script doesn't handle subdirectories in
paths properly
-->

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished test [unoptimized + debuginfo] target(s) in 0.27s
     Running unittests src/lib.rs (target/debug/deps/add_one-f0253159197f7841)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-49979ff40686fa8e)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

Bagian pertama dari output menunjukkan bahwa tes `it_works` di dalam crate
`add_one` berhasil lolos. Bagian berikutnya menunjukkan bahwa nol tes ditemukan
di crate `adder`, dan bagian terakhir menunjukkan nol tes dokumentasi ditemukan
di crate `add_one`.

Kita juga dapat menjalankan tes untuk satu crate tertentu di dalam workspace
dari direktori tingkat atas dengan menggunakan flag `-p` dan menentukan nama
crate yang ingin kita uji:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test -p add_one
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo test -p add_one
    Finished test [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-b3235fea9a156f74)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

Output ini menunjukkan `cargo test` hanya menjalankan tes untuk crate `add_one`
dan tidak menjalankan tes crate `adder`.

Jika Anda menerbitkan crate-crate di workspace ke
[crates.io](https://crates.io/), setiap crate dalam workspace harus diterbitkan
secara terpisah. Seperti `cargo test`, kita dapat menerbitkan crate tertentu
dalam workspace kita dengan menggunakan flag `-p` dan menentukan nama crate yang
ingin kita terbitkan.

Sebagai latihan tambahan, tambahkan crate `add_two` ke workspace ini dengan
cara yang serupa seperti crate `add_one`!

Seiring berkembangnya proyek Anda, pertimbangkan untuk menggunakan workspace:
lebih mudah memahami komponen-komponen kecil secara terpisah daripada satu
gumpalan kode yang besar. Selain itu, menyimpan crate-crate dalam sebuah
workspace dapat mempermudah koordinasi antar crate jika crate-crate tersebut
sering diubah pada waktu yang bersamaan.
