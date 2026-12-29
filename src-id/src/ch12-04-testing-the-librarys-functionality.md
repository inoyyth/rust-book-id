## Mengembangkan Fungsionalitas Library dengan Test Driven Development

Sekarang setelah kita mengekstrak logika ke dalam _src/lib.rs_ dan membiarkan
pengumpulan argumen serta penanganan kesalahan tetap di _src/main.rs_, jauh
lebih mudah untuk menulis tes bagi fungsionalitas inti kode kita. Kita dapat
memanggil fungsi secara langsung dengan berbagai argumen dan memeriksa nilai
kembaliannya tanpa harus memanggil biner kita dari baris perintah.

Pada bagian ini, kita akan menambahkan logika pencarian ke program `minigrep`
menggunakan proses _test-driven development_ (TDD) dengan langkah-langkah
berikut:

1. Tulis sebuah tes yang gagal dan jalankan untuk memastikan tes tersebut gagal
   karena alasan yang Anda harapkan.
2. Tulis atau ubah kode secukupnya saja agar tes baru tersebut lulus.
3. Lakukan refactoring pada kode yang baru saja Anda tambahkan atau ubah dan
   pastikan tes tetap lulus.
4. Ulangi dari langkah 1!

Meskipun hanya salah satu dari banyak cara menulis perangkat lunak, TDD dapat
membantu mengarahkan desain kode. Menulis tes sebelum menulis kode yang membuat
tes tersebut lulus membantu menjaga cakupan tes tetap tinggi sepanjang proses.

Kita akan memandu implementasi fungsionalitas dengan tes (_test drive_) untuk
melakukan pencarian string kueri di dalam isi file dan menghasilkan daftar baris
yang cocok dengan kueri. Kita akan menambahkan fungsionalitas ini dalam sebuah
fungsi bernama `search`.

### Menulis Tes yang Gagal

Karena kita tidak lagi membutuhkannya, mari hapus pernyataan `println!` dari
_src/lib.rs_ dan _src/main.rs_ yang tadi kita gunakan untuk memeriksa perilaku
program. Kemudian, di _src/lib.rs_, tambahkan modul `tests` berisi sebuah
fungsi tes, seperti yang kita lakukan di [Bab 11][ch11-anatomy]<!-- ignore -->.
Fungsi tes tersebut menentukan perilaku yang kita inginkan dari fungsi `search`:
fungsi ini akan mengambil kueri dan teks yang akan dicari, lalu hanya
mengembalikan baris-baris dari teks yang berisi kueri tersebut. Daftar 12-15
menunjukkan tes ini, yang belum dapat dikompilasi.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

<span class="caption">Daftar 12-15: Membuat tes yang gagal untuk fungsi `search`
yang kita inginkan</span>

Tes ini mencari string `"duct"`. Teks yang kita cari terdiri atas tiga baris,
dan hanya satu di antaranya yang berisi `"duct"` (Perhatikan bahwa garis miring
terbalik setelah tanda kutip ganda pembuka memberi tahu Rust agar tidak
menempatkan karakter baris baru di awal isi literal string ini). Kita melakukan
asertasi bahwa nilai yang dikembalikan oleh fungsi `search` hanya berisi baris
yang kita harapkan.

Kita belum dapat menjalankan tes ini dan melihatnya gagal karena tes tersebut
bahkan belum terkompilasi: fungsi `search` belum ada! Sesuai prinsip TDD, kita
akan menambahkan kode secukupnya agar tes dapat dikompilasi dan dijalankan
dengan menambahkan definisi fungsi `search` yang selalu mengembalikan vector
kosong, seperti yang ditunjukkan pada Daftar 12-16. Kemudian tes tersebut akan
terkompilasi dan gagal karena vector kosong tidak cocok dengan vector yang
berisi baris `"safe, fast, productive."`

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

<span class="caption">Daftar 12-16: Mendefinisikan fungsi `search` secukupnya
agar tes kita dapat dikompilasi</span>

Perhatikan bahwa kita perlu mendefinisikan lifetime eksplisit `'a` dalam tanda
tangan `search` dan menggunakan lifetime tersebut pada argumen `contents` serta
nilai kembaliannya. Ingat kembali di [Bab 10][ch10-lifetimes]<!-- ignore -->
bahwa parameter lifetime menentukan lifetime argumen mana yang terhubung dengan
lifetime nilai kembalian. Dalam hal ini, kita menunjukkan bahwa vector yang
dikembalikan harus berisi string slice yang mereferensikan slice dari argumen
`contents` (alih-alih argumen `query`).

Dengan kata lain, kita memberi tahu Rust bahwa data yang dikembalikan oleh
fungsi `search` akan hidup selama data yang diteruskan ke fungsi `search` dalam
argumen `contents`. Hal ini penting! Data yang direferensikan _oleh_ sebuah
slice harus valid agar reference-nya valid; jika kompiler menganggap kita
membuat string slice dari `query` alih-alih `contents`, kompiler akan melakukan
pemeriksaan keamanannya secara keliru.

Jika kita lupa menambahkan anotasi lifetime dan mencoba mengompilasi fungsi
ini, kita akan mendapatkan kesalahan berikut:

```console
{{#include ../../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Rust tidak mungkin tahu argumen mana dari keduanya yang kita butuhkan, sehingga
kita perlu memberitahukannya secara eksplisit. Karena `contents` adalah argumen
yang berisi seluruh teks kita dan kita ingin mengembalikan bagian-bagian teks
yang cocok, kita tahu `contents` adalah argumen yang harus dihubungkan ke nilai
kembalian menggunakan sintaks lifetime.

Bahasa pemrograman lain tidak mengharuskan Anda menghubungkan argumen dengan
nilai kembalian di dalam tanda tangan, tetapi praktik ini akan semakin mudah
seiring waktu. Anda mungkin ingin membandingkan contoh ini dengan bagian
[“Memvalidasi Reference dengan Lifetime”][validating-references-with-lifetimes]<!--
ignore --> di Bab 10.

Sekarang mari kita jalankan tesnya:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-16/output.txt}}
```

Bagus, tesnya gagal, persis seperti yang kita harapkan. Mari kita buat tes ini
lulus!

### Menulis Kode untuk Meluluskan Tes

Saat ini, tes kita gagal karena kita selalu mengembalikan vector kosong. Untuk
memperbaikinya dan mengimplementasikan `search`, program kita perlu mengikuti
langkah-langkah berikut:

- Melakukan iterasi pada setiap baris dari isi teks.
- Memeriksa apakah baris tersebut berisi string kueri kita.
- Jika ya, menambahkannya ke daftar nilai yang kita kembalikan.
- Jika tidak, tidak melakukan apa pun.
- Mengembalikan daftar hasil yang cocok.

Mari kita kerjakan setiap langkah, dimulai dengan melakukan iterasi pada
baris-baris teks.

#### Melakukan Iterasi Baris dengan Method `lines`

Rust memiliki method yang sangat membantu untuk menangani iterasi baris demi
baris pada string, yang dinamai `lines`, dan bekerja seperti yang ditunjukkan
pada Daftar 12-17. Perhatikan bahwa kode ini belum dapat dikompilasi.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

<span class="caption">Daftar 12-17: Melakukan iterasi pada setiap baris di
`contents`</span>

Method `lines` mengembalikan sebuah iterator. Kita akan membahas iterator secara
mendalam di [Bab 13][ch13-iterators]<!-- ignore -->, tetapi ingat bahwa Anda
sudah melihat cara menggunakan iterator seperti ini di [Daftar 3-5][ch3-iter]<!--
ignore -->, tempat kita menggunakan loop `for` bersama iterator untuk
menjalankan suatu kode pada setiap item dalam koleksi.

#### Mencari Kueri pada Setiap Baris

Selanjutnya, kita akan memeriksa apakah baris saat ini berisi string kueri kita.
Untungnya, string memiliki method bermanfaat bernama `contains` yang melakukan
hal ini untuk kita! Tambahkan pemanggilan method `contains` di dalam fungsi
`search`, seperti yang ditunjukkan pada Daftar 12-18. Perhatikan bahwa kode ini
masih belum dapat dikompilasi.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

<span class="caption">Daftar 12-18: Menambahkan fungsionalitas untuk melihat
apakah baris berisi string di dalam `query`</span>

Saat ini, kita sedang membangun fungsionalitasnya secara bertahap. Agar dapat
dikompilasi, kita perlu mengembalikan nilai dari badan fungsi sebagaimana yang
kita nyatakan dalam tanda tangan fungsi.

#### Menyimpan Baris yang Cocok

Untuk menyelesaikan fungsi ini, kita memerlukan cara untuk menyimpan baris-baris
yang cocok yang ingin kita kembalikan. Untuk itu, kita dapat membuat vector
mutable sebelum loop `for` dan memanggil method `push` untuk menyimpan `line` ke
dalam vector. Setelah loop `for`, kita mengembalikan vector tersebut, seperti
yang ditunjukkan pada Daftar 12-19.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

<span class="caption">Daftar 12-19: Menyimpan baris yang cocok agar dapat kita
kembalikan</span>

Sekarang fungsi `search` seharusnya hanya mengembalikan baris-baris yang berisi
`query`, dan tes kita seharusnya lulus. Mari kita jalankan tesnya:

```console
{{#include ../../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

Tes kita lulus, jadi kita tahu fungsi ini bekerja!

Pada titik ini, kita dapat mempertimbangkan peluang untuk melakukan refactoring
pada implementasi fungsi `search` sambil menjaga agar tes tetap lulus demi
mempertahankan fungsionalitas yang sama. Kode dalam fungsi `search` tidaklah
buruk, tetapi belum memanfaatkan beberapa fitur iterator yang berguna. Kita akan
kembali ke contoh ini di [Bab 13][ch13-iterators]<!-- ignore -->, tempat kita
akan mengeksplorasi iterator secara mendetail, dan melihat cara
meningkatkannya.

#### Menggunakan Fungsi `search` di dalam Fungsi `run`

Sekarang setelah fungsi `search` bekerja dan teruji, kita perlu memanggil
`search` dari fungsi `run` kita. Kita perlu mengirimkan nilai `config.query` dan
`contents` yang dibaca `run` dari file ke fungsi `search`. Kemudian `run` akan
mencetak setiap baris yang dikembalikan oleh `search`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch12-an-io-project/no-listing-02-using-search-in-run/src/lib.rs:here}}
```

Kita masih menggunakan loop `for` untuk mengembalikan setiap baris dari `search`
dan mencetaknya.

Sekarang seluruh program seharusnya sudah berfungsi! Mari kita coba, pertama
dengan kata yang seharusnya mengembalikan tepat satu baris dari puisi Emily
Dickinson, yaitu “frog”:

```console
{{#include ../../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Keren! Sekarang mari kita coba kata yang akan cocok dengan beberapa baris,
seperti “body”:

```console
{{#include ../../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

Dan terakhir, mari kita pastikan kita tidak mendapatkan baris apa pun ketika
mencari kata yang tidak ada di mana pun dalam puisi tersebut, seperti
“monomorphization”:

```console
{{#include ../../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

Luar biasa! Kita telah membangun versi mini kita sendiri dari alat klasik dan
mempelajari banyak hal tentang cara menyusun struktur aplikasi. Kita juga telah
mempelajari sedikit tentang input dan output file, lifetime, pengujian, dan
penguraian baris perintah.

Untuk melengkapi proyek ini, kita akan mendemonstrasikan secara singkat cara
bekerja dengan _environment variable_ dan cara mencetak ke _standard error_,
yang keduanya berguna saat Anda menulis program baris perintah.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#memvalidasi-reference-dengan-lifetime
[ch11-anatomy]: ch11-01-writing-tests.html#anatomi-fungsi-tes
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#pengulangan-melalui-koleksi-dengan-for
[ch13-iterators]: ch13-02-iterators.html
