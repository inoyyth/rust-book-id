## Lampiran D - Alat Pengembangan yang Berguna

Dalam lampiran ini, kita membahas beberapa alat pengembangan yang berguna yang
disediakan oleh proyek Rust. Kita akan melihat pemformatan otomatis, cara cepat
untuk menerapkan perbaikan peringatan, linter, dan integrasi dengan IDE.

### Pemformatan Otomatis dengan `rustfmt`

Alat `rustfmt` memformat ulang kode Anda sesuai dengan gaya kode komunitas.
Banyak proyek kolaboratif menggunakan `rustfmt` untuk mencegah perdebatan
tentang gaya mana yang harus digunakan saat menulis Rust: semua orang memformat
kode mereka menggunakan alat ini.

Untuk menginstal `rustfmt`, masukkan perintah berikut:

```console
$ rustup component add rustfmt
```

Perintah ini memberi Anda `rustfmt` dan `cargo-fmt`, mirip dengan bagaimana Rust
memberi Anda `rustc` dan `cargo`. Untuk memformat proyek Cargo apa pun, masukkan
perintah berikut:

```console
$ cargo fmt
```

Menjalankan perintah ini akan memformat ulang semua kode Rust di crate saat ini.
Ini seharusnya hanya mengubah gaya kode, bukan semantik kode. Untuk informasi
selengkapnya tentang `rustfmt`, lihat [dokumentasinya][rustfmt].

[rustfmt]: https://github.com/rust-lang/rustfmt

### Perbaiki Kode Anda dengan `rustfix`

Alat rustfix disertakan dengan instalasi Rust dan dapat secara otomatis
memperbaiki peringatan kompiler yang memiliki cara yang jelas untuk mengoreksi
masalah yang kemungkinan besar Anda inginkan. Kemungkinan Anda pernah melihat
peringatan kompiler sebelumnya. Misalnya, perhatikan kode ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn do_something() {}

fn main() {
    for i in 0..100 {
        do_something();
    }
}
```

Di sini, kita memanggil fungsi `do_something` 100 kali, tetapi kita tidak pernah
menggunakan variabel `i` di dalam badan loop `for`. Rust memperingatkan kita
tentang hal itu:

```console
$ cargo build
   Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: unused variable: `i`
 --> src/main.rs:4:9
  |
4 |     for i in 0..100 {
  |         ^ help: consider using `_i` instead
  |
  = note: #[warn(unused_variables)] on by default

    Finished dev [unoptimized + debuginfo] target(s) in 0.50s
```

Peringatan tersebut menyarankan agar kita menggunakan `_i` sebagai namanya:
garis bawah menunjukkan bahwa kita memang sengaja membiarkan variabel ini
tidak digunakan. Kita dapat secara otomatis menerapkan saran tersebut
menggunakan alat `rustfix` dengan menjalankan perintah `cargo fix`:

```console
$ cargo fix
    Checking myprogram v0.1.0 (file:///projects/myprogram)
      Fixing src/main.rs (1 fix)
    Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

Ketika kita melihat *src/main.rs* lagi, kita akan melihat bahwa `cargo fix`
telah mengubah kode tersebut:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn do_something() {}

fn main() {
    for _i in 0..100 {
        do_something();
    }
}
```

Variabel loop `for` sekarang bernama `_i`, dan peringatan tersebut tidak lagi
muncul.

Anda juga dapat menggunakan perintah `cargo fix` untuk mentransisikan kode Anda
antar edisi Rust yang berbeda. Edisi dibahas di Lampiran E.

### Lebih Banyak Lint dengan Clippy

Alat Clippy adalah kumpulan lint untuk menganalisis kode Anda sehingga Anda
dapat menangkap kesalahan umum dan meningkatkan kualitas kode Rust Anda.

Untuk menginstal Clippy, masukkan perintah berikut:

```console
$ rustup component add clippy
```

Untuk menjalankan lint Clippy pada proyek Cargo apa pun, masukkan perintah
berikut:

```console
$ cargo clippy
```

Sebagai contoh, misalkan Anda menulis program yang menggunakan pendekatan nilai
konstanta matematika, seperti pi, seperti yang dilakukan program ini:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

Menjalankan `cargo clippy` pada proyek ini menghasilkan error berikut:

```text
error: approximate value of `f{32, 64}::consts::PI` found
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |             ^^^^^^
  |
  = note: `#[deny(clippy::approx_constant)]` on by default
  = help: consider using the constant directly
  = help: for further information visit https://rust-lang.github.io/rust-clippy/master/index.html#approx_constant
```

Error ini memberi tahu Anda bahwa Rust sudah memiliki konstanta `PI` yang lebih
presisi yang telah didefinisikan, dan bahwa program Anda akan lebih tepat jika
Anda menggunakan konstanta tersebut sebagai gantinya. Anda kemudian dapat
mengubah kode Anda untuk menggunakan konstanta `PI`. Kode berikut tidak
menghasilkan error atau peringatan apa pun dari Clippy:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

Untuk informasi selengkapnya tentang Clippy, lihat [dokumentasinya][clippy].

[clippy]: https://github.com/rust-lang/rust-clippy

### Integrasi IDE Menggunakan `rust-analyzer`

Untuk membantu integrasi IDE, komunitas Rust merekomendasikan penggunaan
[`rust-analyzer`][rust-analyzer]<!-- ignore -->. Alat ini adalah seperangkat
utilitas yang berpusat pada kompiler yang menggunakan [Language Server
Protocol][lsp]<!-- ignore -->, yaitu spesifikasi bagi IDE dan bahasa pemrograman
untuk berkomunikasi satu sama lain. Klien yang berbeda dapat menggunakan
`rust-analyzer`, seperti [plug-in Rust analyzer untuk Visual Studio
Code][vscode].

[lsp]: http://langserver.org/
[vscode]: https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer

Kunjungi [halaman beranda][rust-analyzer]<!-- ignore --> proyek `rust-analyzer`
untuk petunjuk instalasi, lalu instal dukungan server bahasa di IDE pilihan
Anda. IDE Anda akan mendapatkan kemampuan seperti pelengkapan otomatis
(*autocompletion*), lompat ke definisi (*jump to definition*), dan error sebaris
(*inline errors*).

[rust-analyzer]: https://rust-analyzer.github.io
