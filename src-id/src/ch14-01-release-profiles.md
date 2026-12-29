## Menyesuaikan Build dengan Profil Rilis

Di Rust, *profil rilis* (_release profile_) adalah profil yang telah
ditentukan sebelumnya dan dapat disesuaikan dengan konfigurasi berbeda yang
memungkinkan seorang pemrogram memiliki kontrol lebih besar atas berbagai opsi
untuk mengompilasi kode. Setiap profil dikonfigurasi secara independen dari
profil lainnya.

Cargo memiliki dua profil utama: profil `dev` yang digunakan Cargo saat Anda
menjalankan `cargo build` dan profil `release` yang digunakan Cargo saat Anda
menjalankan `cargo build --release`. Profil `dev` didefinisikan dengan nilai
default yang baik untuk pengembangan, sedangkan profil `release` memiliki nilai
default yang baik untuk build rilis.

Nama-nama profil ini mungkin sudah tidak asing lagi dari output build Anda:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished dev [unoptimized + debuginfo] target(s) in 0.0s
$ cargo build --release
    Finished release [optimized] target(s) in 0.0s
```

`dev` dan `release` adalah profil-profil berbeda yang digunakan oleh kompiler.

Cargo memiliki pengaturan default untuk masing-masing profil yang berlaku saat
Anda belum secara eksplisit menambahkan bagian `[profile.*]` apa pun di dalam
file *Cargo.toml* proyek. Dengan menambahkan bagian `[profile.*]` untuk profil
mana pun yang ingin Anda sesuaikan, Anda menimpa subkumpulan pengaturan
default tersebut. Sebagai contoh, berikut adalah nilai default untuk pengaturan
`opt-level` pada profil `dev` dan `release`:

<span class="filename">Nama file: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

Pengaturan `opt-level` mengontrol jumlah optimasi yang akan diterapkan Rust ke
kode Anda, dengan rentang 0 hingga 3. Menerapkan lebih banyak optimasi akan
memperpanjang waktu kompilasi, jadi jika Anda sedang dalam tahap pengembangan
dan sering mengompilasi kode Anda, Anda tentu menginginkan lebih sedikit
optimasi agar kompilasi lebih cepat meskipun kode yang dihasilkan berjalan lebih
lambat. Oleh karena itu, `opt-level` default untuk `dev` adalah `0`. Ketika
Anda siap merilis kode Anda, sebaiknya luangkan lebih banyak waktu untuk
mengompilasi. Anda hanya akan mengompilasi dalam mode rilis satu kali, tetapi
Anda akan menjalankan program hasil kompilasi berkali-kali, sehingga mode
rilis menukar waktu kompilasi yang lebih lama demi kode yang berjalan lebih
cepat. Itulah sebabnya `opt-level` default untuk profil `release` adalah `3`.

Anda dapat menimpa pengaturan default dengan menambahkan nilai yang berbeda
untuknya di *Cargo.toml*. Sebagai contoh, jika kita ingin menggunakan level
optimasi 1 pada profil pengembangan, kita dapat menambahkan dua baris ini ke
file *Cargo.toml* proyek kita:

<span class="filename">Nama file: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

Kode ini menimpa pengaturan default `0`. Sekarang saat kita menjalankan `cargo
build`, Cargo akan menggunakan nilai default untuk profil `dev` ditambah
penyesuaian kita pada `opt-level`. Karena kita menetapkan `opt-level` ke `1`,
Cargo akan menerapkan lebih banyak optimasi daripada default, tetapi tidak
sebanyak pada build rilis.

Untuk daftar lengkap opsi konfigurasi dan nilai default bagi setiap profil,
lihat [dokumentasi Cargo](https://doc.rust-lang.org/cargo/reference/profiles.html).
