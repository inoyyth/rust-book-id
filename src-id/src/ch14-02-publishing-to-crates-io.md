## Menerbitkan Crate ke Crates.io

Kita telah menggunakan package dari [crates.io](https://crates.io/)<!-- ignore
--> sebagai dependensi proyek kita, tetapi Anda juga dapat membagikan kode Anda
kepada orang lain dengan menerbitkan package Anda sendiri. Registri crate di
[crates.io](https://crates.io/)<!-- ignore --> mendistribusikan kode sumber
package Anda, sehingga registri ini utamanya menampung kode yang bersifat open
source.

Rust dan Cargo memiliki fitur-fitur yang membuat package yang Anda terbitkan
lebih mudah ditemukan dan digunakan orang lain. Selanjutnya kita akan membahas
beberapa fitur tersebut dan kemudian menjelaskan cara menerbitkan package.

### Membuat Komentar Dokumentasi yang Berguna

Mendokumentasikan package Anda secara akurat akan membantu pengguna lain
mengetahui bagaimana dan kapan menggunakannya, jadi meluangkan waktu untuk
menulis dokumentasi sangatlah sepadan. Di Bab 3, kita telah membahas cara memberi
komentar pada kode Rust menggunakan dua garis miring, `//`. Rust juga memiliki
jenis komentar khusus untuk dokumentasi, yang biasa dikenal sebagai _komentar
dokumentasi_ (_documentation comment_), yang akan menghasilkan dokumentasi
HTML. HTML tersebut menampilkan isi komentar dokumentasi untuk item API publik
yang ditujukan bagi pemrogram yang tertarik mengetahui cara _menggunakan_ crate
Anda, bukan cara crate Anda _diimplementasikan_.

Komentar dokumentasi menggunakan tiga garis miring, `///`, alih-alih dua, dan
mendukung notasi Markdown untuk memformat teks. Tempatkan komentar dokumentasi
tepat sebelum item yang didokumentasikan. Daftar 14-1 menunjukkan komentar
dokumentasi untuk fungsi `add_one` dalam crate bernama `my_crate`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

<span class="caption">Daftar 14-1: Komentar dokumentasi untuk sebuah
fungsi</span>

Di sini, kita memberikan deskripsi tentang apa yang dilakukan fungsi `add_one`,
memulai bagian dengan judul `Examples`, lalu menyediakan kode yang
mendemonstrasikan cara menggunakan fungsi `add_one`. Kita dapat menghasilkan
dokumentasi HTML dari komentar dokumentasi ini dengan menjalankan `cargo doc`.
Perintah ini menjalankan alat `rustdoc` yang didistribusikan bersama Rust dan
meletakkan dokumentasi HTML yang dihasilkan di direktori _target/doc_.

Untuk kemudahan, menjalankan `cargo doc --open` akan membangun HTML untuk
dokumentasi crate Anda saat ini (serta dokumentasi untuk semua dependensi crate
Anda) dan membuka hasilnya di peramban web. Arahkan ke fungsi `add_one` dan
Anda akan melihat bagaimana teks di dalam komentar dokumentasi dirender,
seperti yang ditunjukkan pada Gambar 14-1:

<img alt="Dokumentasi HTML yang dirender untuk fungsi `add_one` dari `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Gambar 14-1: Dokumentasi HTML untuk fungsi
`add_one`</span>

#### Bagian yang Umum Digunakan

Kita menggunakan heading Markdown `# Examples` pada Daftar 14-1 untuk membuat
bagian di dalam HTML berjudul “Examples.” Berikut adalah beberapa bagian lain
yang umum digunakan oleh penulis crate dalam dokumentasi mereka:

- **Panics**: Skenario di mana fungsi yang didokumentasikan dapat mengalami
  panik. Pemanggil fungsi yang tidak ingin program mereka mengalami panik harus
  memastikan mereka tidak memanggil fungsi tersebut dalam situasi ini.
- **Errors**: Jika fungsi mengembalikan `Result`, menjelaskan jenis-jenis
  kesalahan yang mungkin terjadi dan kondisi apa yang dapat menyebabkan
  kesalahan tersebut dikembalikan dapat membantu pemanggil sehingga mereka
  dapat menulis kode untuk menangani berbagai jenis kesalahan dengan cara yang
  berbeda.
- **Safety**: Jika fungsi tersebut `unsafe` untuk dipanggil (kita membahas
  unsafety di Bab 19), harus ada bagian yang menjelaskan mengapa fungsi
  tersebut tidak aman dan mencakup invarian yang diharapkan fungsi agar
  dijaga oleh pemanggil.

Sebagian besar komentar dokumentasi tidak memerlukan semua bagian ini, tetapi
ini adalah daftar periksa yang baik untuk mengingatkan Anda tentang aspek kode
Anda yang ingin diketahui oleh pengguna.

#### Komentar Dokumentasi sebagai Tes

Menambahkan blok kode contoh di komentar dokumentasi Anda dapat membantu
mendemonstrasikan cara menggunakan library Anda, dan melakukannya memiliki
bonus tambahan: menjalankan `cargo test` akan menjalankan contoh kode di
dokumentasi Anda sebagai tes! Tidak ada yang lebih baik daripada dokumentasi
yang disertai contoh. Namun tidak ada yang lebih buruk daripada contoh yang
tidak berfungsi karena kode telah berubah sejak dokumentasi ditulis. Jika kita
menjalankan `cargo test` dengan dokumentasi untuk fungsi `add_one` dari Daftar
14-1, kita akan melihat bagian di dalam hasil tes seperti ini:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

Sekarang jika kita mengubah fungsi ataupun contohnya sehingga `assert_eq!` di
dalam contoh mengalami panik lalu menjalankan `cargo test` lagi, kita akan
melihat bahwa doc test menangkap bahwa contoh dan kode sudah tidak sinkron
satu sama lain!

#### Mengomentari Item Penampung

Gaya komentar dok `//!` menambahkan dokumentasi ke item yang memuat komentar
tersebut, bukan ke item yang mengikuti komentar. Kita biasanya menggunakan
komentar dok ini di dalam file root crate (_src/lib.rs_ menurut konvensi) atau
di dalam modul untuk mendokumentasikan crate atau modul secara keseluruhan.

Sebagai contoh, untuk menambahkan dokumentasi yang menjelaskan tujuan dari
crate `my_crate` yang berisi fungsi `add_one`, kita menambahkan komentar
dokumentasi yang dimulai dengan `//!` di awal file _src/lib.rs_, seperti yang
ditunjukkan pada Daftar 14-2:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

<span class="caption">Daftar 14-2: Dokumentasi untuk crate `my_crate` secara
keseluruhan</span>

Perhatikan bahwa tidak ada kode apa pun setelah baris terakhir yang diawali
dengan `//!`. Karena kita memulai komentar dengan `//!` alih-alih `///`, kita
sedang mendokumentasikan item yang memuat komentar ini, bukan item yang
mengikuti komentar ini. Dalam hal ini, item tersebut adalah file _src/lib.rs_,
yang merupakan root crate. Komentar-komentar ini mendeskripsikan keseluruhan
crate.

Saat kita menjalankan `cargo doc --open`, komentar ini akan ditampilkan di
halaman depan dokumentasi untuk `my_crate` di atas daftar item publik dalam
crate tersebut, seperti yang ditunjukkan pada Gambar 14-2:

<img alt="Dokumentasi HTML yang dirender dengan komentar untuk crate secara keseluruhan" src="img/trpl14-02.png" class="center" />

<span class="caption">Gambar 14-2: Dokumentasi yang dirender untuk `my_crate`,
termasuk komentar yang mendeskripsikan crate secara keseluruhan</span>

Komentar dokumentasi di dalam item sangat berguna khususnya untuk
mendeskripsikan crate dan modul. Gunakan komentar ini untuk menjelaskan tujuan
keseluruhan dari wadah tersebut guna membantu pengguna Anda memahami
organisasi crate.

### Mengekspor API Publik yang Nyaman dengan `pub use`

Struktur API publik Anda adalah pertimbangan utama saat menerbitkan sebuah
crate. Orang yang menggunakan crate Anda tidak seakrab Anda dengan strukturnya
dan mungkin kesulitan menemukan bagian yang ingin mereka gunakan jika crate
Anda memiliki hierarki modul yang besar.

Di Bab 7, kita membahas cara menjadikan item publik menggunakan kata kunci
`pub`, dan membawa item ke dalam cakupan dengan kata kunci `use`. Namun,
struktur yang masuk akal bagi Anda saat mengembangkan crate mungkin tidak
terlalu nyaman bagi pengguna Anda. Anda mungkin ingin menyusun struct Anda
dalam hierarki yang berisi banyak tingkat, tetapi orang-orang yang ingin
menggunakan tipe yang Anda definisikan jauh di dalam hierarki mungkin kesulitan
mengetahui bahwa tipe tersebut ada. Mereka juga mungkin merasa terganggu
karena harus menuliskan `use`
`my_crate::some_module::another_module::UsefulType;` alih-alih `use`
`my_crate::UsefulType;`.

Kabar baiknya adalah jika strukturnya _tidak_ nyaman digunakan orang lain dari
library lain, Anda tidak perlu menata ulang organisasi internal Anda: sebagai
gantinya, Anda dapat mengekspor ulang (_re-export_) item untuk membuat struktur
publik yang berbeda dari struktur privat Anda dengan menggunakan `pub use`.
Mengekspor ulang mengambil item publik di satu lokasi dan menjadikannya publik
di lokasi lain, seolah-olah item tersebut didefinisikan di lokasi lain itu.

Sebagai contoh, misalkan kita membuat library bernama `art` untuk memodelkan
konsep artistik. Di dalam library ini terdapat dua modul: modul `kinds` yang
berisi dua enum bernama `PrimaryColor` dan `SecondaryColor`, serta modul
`utils` yang berisi fungsi bernama `mix`, seperti yang ditunjukkan pada Daftar
14-3:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

<span class="caption">Daftar 14-3: Library `art` dengan item yang disusun ke
dalam modul `kinds` dan `utils`</span>

Gambar 14-3 menunjukkan seperti apa tampilan halaman depan dokumentasi untuk
crate ini yang dihasilkan oleh `cargo doc`:

<img alt="Dokumentasi yang dirender untuk crate `art` yang mencantumkan modul `kinds` dan `utils`" src="img/trpl14-03.png" class="center" />

<span class="caption">Gambar 14-3: Halaman depan dokumentasi untuk `art` yang
mencantumkan modul `kinds` dan `utils`</span>

Perhatikan bahwa tipe `PrimaryColor` dan `SecondaryColor` tidak tercantum di
halaman depan, begitu pula fungsi `mix`. Kita harus mengklik `kinds` dan
`utils` untuk melihatnya.

Crate lain yang bergantung pada library ini akan memerlukan pernyataan `use`
yang membawa item dari `art` ke dalam cakupan, dengan menyebutkan struktur
modul yang saat ini didefinisikan. Daftar 14-4 menunjukkan contoh crate yang
menggunakan item `PrimaryColor` dan `mix` dari crate `art`:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

<span class="caption">Daftar 14-4: Crate yang menggunakan item dari crate `art`
dengan struktur internalnya yang diekspor</span>

Penulis kode pada Daftar 14-4, yang menggunakan crate `art`, harus mencari tahu
bahwa `PrimaryColor` ada di modul `kinds` dan `mix` ada di modul `utils`.
Struktur modul dari crate `art` lebih relevan bagi pengembang yang mengerjakan
crate `art` daripada bagi mereka yang menggunakannya. Struktur internal tidak
mengandung informasi berguna apa pun bagi seseorang yang mencoba memahami cara
menggunakan crate `art`, melainkan menimbulkan kebingungan karena pengembang
yang menggunakannya harus mencari tahu di mana harus mencarinya, dan harus
menyebutkan nama modul dalam pernyataan `use`.

Untuk menghapus organisasi internal dari API publik, kita dapat memodifikasi
kode crate `art` di Daftar 14-3 untuk menambahkan pernyataan `pub use` guna
mengekspor ulang item di tingkat atas, seperti yang ditunjukkan pada Daftar
14-5:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

<span class="caption">Daftar 14-5: Menambahkan pernyataan `pub use` untuk
mengekspor ulang item</span>

Dokumentasi API yang dihasilkan `cargo doc` untuk crate ini sekarang akan
mencantumkan dan menautkan hasil ekspor ulang di halaman depan, seperti yang
ditunjukkan pada Gambar 14-4, sehingga tipe `PrimaryColor` dan `SecondaryColor`
serta fungsi `mix` menjadi lebih mudah ditemukan.

<img alt="Dokumentasi yang dirender untuk crate `art` dengan hasil ekspor ulang di halaman depan" src="img/trpl14-04.png" class="center" />

<span class="caption">Gambar 14-4: Halaman depan dokumentasi untuk `art` yang
mencantumkan hasil ekspor ulang</span>

Pengguna crate `art` masih dapat melihat dan menggunakan struktur internal dari
Daftar 14-3 seperti yang didemonstrasikan pada Daftar 14-4, atau mereka dapat
menggunakan struktur yang lebih nyaman pada Daftar 14-5, seperti yang
ditunjukkan pada Daftar 14-6:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

<span class="caption">Daftar 14-6: Program yang menggunakan item yang diekspor
ulang dari crate `art`</span>

Dalam kasus di mana terdapat banyak modul bersarang, mengekspor ulang tipe di
tingkat atas dengan `pub use` dapat membuat perbedaan signifikan dalam
pengalaman orang-orang yang menggunakan crate tersebut. Penggunaan umum lainnya
dari `pub use` adalah untuk mengekspor ulang definisi dari suatu dependensi di
crate saat ini agar definisi crate tersebut menjadi bagian dari API publik
crate Anda.

Membuat struktur API publik yang berguna lebih merupakan seni daripada ilmu
pasti, dan Anda dapat melakukan iterasi untuk menemukan API yang paling sesuai
bagi pengguna Anda. Memilih `pub use` memberi Anda fleksibilitas dalam cara
menyusun crate Anda secara internal dan memisahkan struktur internal tersebut
dari apa yang Anda sajikan kepada pengguna Anda. Lihatlah beberapa kode dari
crate yang telah Anda instal untuk melihat apakah struktur internalnya berbeda
dari API publiknya.

### Menyiapkan Akun Crates.io

Sebelum Anda dapat menerbitkan crate apa pun, Anda perlu membuat akun di
[crates.io](https://crates.io/)<!-- ignore --> dan mendapatkan token API. Untuk
melakukannya, kunjungi halaman beranda di [crates.io](https://crates.io/)<!--
ignore --> dan masuk melalui akun GitHub. (Akun GitHub saat ini merupakan
persyaratan, tetapi situs tersebut mungkin mendukung cara lain untuk membuat
akun di masa mendatang.) Setelah masuk, kunjungi pengaturan akun Anda di
[https://crates.io/me/](https://crates.io/me/)<!-- ignore --> dan ambil kunci API
Anda. Kemudian jalankan perintah `cargo login` dengan kunci API Anda, seperti
ini:

```console
$ cargo login abcdefghijklmnopqrstuvwxyz012345
```

Perintah ini akan memberi tahu Cargo mengenai token API Anda dan menyimpannya
secara lokal di _~/.cargo/credentials_. Perhatikan bahwa token ini adalah
_rahasia_: jangan bagikan kepada siapa pun. Jika Anda membagikannya kepada
siapa pun karena alasan apa pun, Anda harus mencabutnya dan membuat token baru
di [crates.io](https://crates.io/)<!-- ignore -->.

### Menambahkan Metadata ke Crate Baru

Misalkan Anda memiliki crate yang ingin Anda terbitkan. Sebelum menerbitkan,
Anda perlu menambahkan beberapa metadata di bagian `[package]` pada file
_Cargo.toml_ milik crate tersebut.

Crate Anda akan membutuhkan nama yang unik. Saat mengerjakan crate secara
lokal, Anda dapat menamai crate sesuka Anda. Namun, nama crate di
[crates.io](https://crates.io/)<!-- ignore --> dialokasikan berdasarkan siapa
cepat dia dapat. Begitu nama crate diambil, tidak ada orang lain yang dapat
menerbitkan crate dengan nama tersebut. Sebelum mencoba menerbitkan crate, cari
nama yang ingin Anda gunakan. Jika nama tersebut sudah digunakan, Anda perlu
mencari nama lain dan mengedit kolom `name` di file _Cargo.toml_ di bawah bagian
`[package]` untuk menggunakan nama baru tersebut saat menerbitkan, seperti ini:

<span class="filename">Nama file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Meskipun Anda telah memilih nama yang unik, saat Anda menjalankan `cargo
publish` untuk menerbitkan crate pada titik ini, Anda akan mendapatkan
peringatan dan kemudian kesalahan:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error: missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for how to upload metadata
```

Ini menghasilkan kesalahan karena Anda kekurangan beberapa informasi penting:
deskripsi dan lisensi diperlukan agar orang-orang tahu apa yang dilakukan crate
Anda dan berdasarkan ketentuan apa mereka dapat menggunakannya. Di _Cargo.toml_,
tambahkan deskripsi yang hanya berupa satu atau dua kalimat, karena deskripsi
tersebut akan muncul bersama crate Anda di hasil pencarian. Untuk kolom
`license`, Anda harus memberikan _nilai pengenal lisensi_ (_license identifier
value_). [Software Package Data Exchange (SPDX) dari Linux Foundation][spdx]
mencantumkan pengenal yang dapat Anda gunakan untuk nilai ini. Sebagai contoh,
untuk menentukan bahwa Anda melisensikan crate menggunakan Lisensi MIT,
tambahkan pengenal `MIT`:

<span class="filename">Nama file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

Jika Anda ingin menggunakan lisensi yang tidak muncul di SPDX, Anda perlu
menempatkan teks lisensi tersebut di dalam sebuah file, menyertakan file
tersebut di proyek Anda, lalu menggunakan `license-file` untuk menentukan nama
file tersebut alih-alih menggunakan kunci `license`.

Panduan mengenai lisensi mana yang sesuai untuk proyek Anda berada di luar
cakupan buku ini. Banyak orang di komunitas Rust melisensikan proyek mereka
dengan cara yang sama seperti Rust, yaitu menggunakan lisensi ganda `MIT OR
Apache-2.0`. Praktik ini menunjukkan bahwa Anda juga dapat menentukan beberapa
pengenal lisensi yang dipisahkan oleh `OR` untuk memiliki beberapa lisensi bagi
proyek Anda.

Dengan nama yang unik, versi, deskripsi Anda, dan lisensi yang ditambahkan,
file _Cargo.toml_ untuk proyek yang siap diterbitkan mungkin terlihat seperti
ini:

<span class="filename">Nama file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2021"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

[Dokumentasi Cargo](https://doc.rust-lang.org/cargo/) menjelaskan metadata lain
yang dapat Anda tentukan untuk memastikan orang lain dapat menemukan dan
menggunakan crate Anda dengan lebih mudah.

### Menerbitkan ke Crates.io

Sekarang setelah Anda membuat akun, menyimpan token API Anda, memilih nama
untuk crate Anda, dan menentukan metadata yang diperlukan, Anda siap untuk
menerbitkan! Menerbitkan sebuah crate mengunggah versi tertentu ke
[crates.io](https://crates.io/)<!-- ignore --> untuk digunakan orang lain.

Berhati-hatilah, karena penerbitan bersifat _permanen_. Versinya tidak akan
pernah bisa ditimpa, dan kodenya tidak dapat dihapus. Salah satu tujuan utama
[crates.io](https://crates.io/)<!-- ignore --> adalah bertindak sebagai arsip
kode permanen sehingga build dari semua proyek yang bergantung pada crate dari
[crates.io](https://crates.io/)<!-- ignore --> akan terus berfungsi. Mengizinkan
penghapusan versi akan membuat pencapaian tujuan tersebut menjadi mustahil.
Namun, tidak ada batasan jumlah versi crate yang dapat Anda terbitkan.

Jalankan perintah `cargo publish` lagi. Sekarang perintah tersebut seharusnya
berhasil:

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished dev [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
```

Selamat! Anda sekarang telah membagikan kode Anda kepada komunitas Rust, dan
siapa saja dapat dengan mudah menambahkan crate Anda sebagai dependensi proyek
mereka.

### Menerbitkan Versi Baru dari Crate yang Sudah Ada

Ketika Anda telah membuat perubahan pada crate Anda dan siap merilis versi baru,
Anda mengubah nilai `version` yang ditentukan dalam file _Cargo.toml_ Anda lalu
menerbitkannya kembali. Gunakan [aturan Semantic Versioning][semver] untuk
memutuskan nomor versi berikutnya yang tepat berdasarkan jenis perubahan yang
telah Anda buat. Kemudian jalankan `cargo publish` untuk mengunggah versi baru
tersebut.

<!-- Old link, do not remove -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>

### Menghentikan Penggunaan Versi dari Crates.io dengan `cargo yank`

Meskipun Anda tidak dapat menghapus versi crate sebelumnya, Anda dapat mencegah
proyek di masa mendatang untuk menambahkannya sebagai dependensi baru. Ini
berguna ketika suatu versi crate rusak karena satu atau lain hal. Dalam
situasi seperti itu, Cargo mendukung _yanking_ (menarik) suatu versi crate.

Menarik sebuah versi mencegah proyek baru bergantung pada versi tersebut sambil
tetap membiarkan semua proyek yang sudah ada dan bergantung padanya untuk terus
berjalan. Pada dasarnya, yank berarti semua proyek dengan _Cargo.lock_ tidak
akan rusak, dan file _Cargo.lock_ apa pun yang dihasilkan di masa mendatang
tidak akan menggunakan versi yang di-yank tersebut.

Untuk menarik versi suatu crate, di dalam direktori crate yang sebelumnya telah
Anda terbitkan, jalankan `cargo yank` dan tentukan versi mana yang ingin Anda
tarik. Sebagai contoh, jika kita telah menerbitkan crate bernama
`guessing_game` versi 1.0.1 dan kita ingin menariknya, di direktori proyek
untuk `guessing_game` kita akan menjalankan:

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

Dengan menambahkan `--undo` ke perintah tersebut, Anda juga dapat membatalkan
penarikan dan mengizinkan proyek untuk mulai bergantung pada suatu versi lagi:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

Sebuah yank _tidak_ menghapus kode apa pun. Perintah ini, misalnya, tidak dapat
menghapus rahasia yang tidak sengaja terunggah. Jika hal itu terjadi, Anda
harus segera mengatur ulang rahasia tersebut.

[spdx]: http://spdx.org/licenses/
[semver]: http://semver.org/
