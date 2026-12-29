<!-- Old link, do not remove -->
<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

## Menginstal Binari dari Crates.io dengan `cargo install`

Perintah `cargo install` memungkinkan Anda menginstal dan menggunakan binary
crate secara lokal. Perintah ini tidak dimaksudkan untuk menggantikan package
sistem; melainkan dimaksudkan sebagai cara yang praktis bagi pengembang Rust
untuk menginstal alat-alat yang telah dibagikan oleh orang lain di
[crates.io](https://crates.io/)<!-- ignore -->. Perhatikan bahwa Anda hanya
dapat menginstal package yang memiliki target binari. *Target binari* (_binary
target_) adalah program yang dapat dijalankan yang dibuat jika crate memiliki
file *src/main.rs* atau file lain yang ditentukan sebagai binari, berbeda
dengan target library yang tidak dapat dijalankan sendiri tetapi cocok untuk
disertakan di dalam program lain. Biasanya, crate memiliki informasi dalam file
*README* mengenai apakah crate tersebut merupakan library, memiliki target
binari, atau keduanya.

Semua binari yang diinstal dengan `cargo install` disimpan dalam folder *bin*
pada root instalasi. Jika Anda menginstal Rust menggunakan *rustup.rs* dan
tidak memiliki konfigurasi khusus, direktori ini adalah *$HOME/.cargo/bin*.
Pastikan direktori tersebut ada di dalam `$PATH` Anda agar dapat menjalankan
program yang telah Anda instal dengan `cargo install`.

Sebagai contoh, di Bab 12 kita menyebutkan bahwa ada implementasi Rust dari
alat `grep` yang disebut `ripgrep` untuk mencari file. Untuk menginstal
`ripgrep`, kita dapat menjalankan perintah berikut:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v13.0.0
  Downloaded 1 crate (243.3 KB) in 0.88s
  Installing ripgrep v13.0.0
--snip--
   Compiling ripgrep v13.0.0
    Finished release [optimized + debuginfo] target(s) in 3m 10s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v13.0.0` (executable `rg`)
```

Baris kedua dari bawah pada output menunjukkan lokasi dan nama binari yang
diinstal, yang dalam kasus `ripgrep` adalah `rg`. Selama direktori instalasi
berada di `$PATH` Anda, seperti yang disebutkan sebelumnya, Anda dapat
menjalankan `rg --help` dan mulai menggunakan alat yang lebih cepat dan lebih
Rusty untuk mencari file!
