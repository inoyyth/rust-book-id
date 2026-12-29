## Apa itu Ownership?

_Ownership_ adalah seperangkat aturan yang mengatur bagaimana program Rust
mengelola memori. Semua program harus mengelola cara mereka menggunakan memori
komputer saat berjalan. Beberapa bahasa memiliki garbage collection yang secara
teratur mencari memori yang tidak lagi digunakan saat program berjalan; di
bahasa lain, programmer harus mengalokasikan dan membebaskan memori secara
eksplisit. Rust menggunakan pendekatan ketiga: memori dikelola melalui sistem
ownership dengan seperangkat aturan yang diperiksa oleh kompiler. Jika ada
aturan yang dilanggar, program tidak akan bisa dikompilasi. Tidak ada satu pun
fitur ownership yang akan memperlambat program Anda saat berjalan.

Karena ownership adalah konsep baru bagi banyak programmer, memang perlu waktu
untuk membiasakan diri dengannya. Kabar baiknya adalah semakin berpengalaman Anda
dengan Rust dan aturan sistem ownership, semakin mudah bagi Anda untuk secara
alami mengembangkan kode yang aman dan efisien. Teruslah berlatih!

Ketika Anda memahami ownership, Anda akan memiliki fondasi yang kuat untuk
memahami fitur-fitur yang membuat Rust unik. Dalam bab ini, Anda akan
mempelajari ownership melalui beberapa contoh yang berfokus pada struktur data
yang sangat umum: string.

> ### Stack dan Heap
>
> Banyak bahasa pemrograman tidak mengharuskan Anda terlalu sering memikirkan
> tentang stack dan heap. Namun dalam bahasa pemrograman sistem seperti Rust,
> apakah suatu nilai berada di stack atau di heap memengaruhi cara kerja bahasa
> tersebut dan mengapa Anda harus membuat keputusan tertentu. Sebagian konsep
> ownership akan dijelaskan kaitannya dengan stack dan heap nanti di bab ini,
> jadi berikut adalah penjelasan singkat sebagai persiapan.
>
> Baik stack maupun heap adalah bagian dari memori yang tersedia untuk
> digunakan oleh kode Anda saat runtime, tetapi keduanya disusun dengan cara
> yang berbeda. Stack menyimpan nilai sesuai urutan penerimaannya dan menghapus
> nilai dalam urutan yang berlawanan. Ini disebut sebagai _last in, first out_
> (masuk terakhir, keluar pertama). Bayangkan tumpukan piring: ketika Anda
> menambah lebih banyak piring, Anda menaruhnya di bagian paling atas tumpukan,
> dan ketika Anda membutuhkan piring, Anda mengambil satu dari bagian atas.
> Menambah atau mengambil piring dari tengah atau bawah tidak akan bekerja
> dengan baik! Menambahkan data disebut _pushing onto the stack_, dan menghapus
> data disebut _popping off the stack_. Semua data yang disimpan di stack harus
> memiliki ukuran yang diketahui dan tetap. Data dengan ukuran yang tidak
> diketahui pada waktu kompilasi atau ukuran yang mungkin berubah harus disimpan
> di heap.
>
> Heap kurang terorganisasi: ketika Anda menaruh data di heap, Anda meminta
> sejumlah ruang tertentu. Alokator memori menemukan tempat kosong di heap yang
> cukup besar, menandainya sebagai sedang digunakan, dan mengembalikan sebuah
> _pointer_, yang merupakan alamat lokasi tersebut. Proses ini disebut
> _mengalokasikan di heap_ dan terkadang disingkat menjadi _mengalokasikan_ saja
> (mendorong nilai ke stack tidak dianggap mengalokasikan). Karena pointer ke
> heap memiliki ukuran yang diketahui dan tetap, Anda dapat menyimpan pointer
> tersebut di stack, tetapi ketika Anda menginginkan data sebenarnya, Anda
> harus mengikuti pointer tersebut. Bayangkan seperti duduk di sebuah restoran.
> Saat Anda masuk, Anda menyebutkan jumlah orang dalam rombongan Anda, dan
> pelayan menemukan meja kosong yang cukup untuk semua orang lalu mengantar Anda
> ke sana. Jika seseorang dalam rombongan Anda datang terlambat, mereka dapat
> bertanya di mana Anda didudukkan untuk menemukan Anda.
>
> Melakukan push ke stack lebih cepat daripada mengalokasikan di heap karena
> alokator tidak pernah harus mencari tempat untuk menyimpan data baru; lokasi
> tersebut selalu berada di bagian atas stack. Sebagai perbandingan,
> mengalokasikan ruang di heap membutuhkan lebih banyak pekerjaan karena
> alokator harus terlebih dahulu menemukan ruang yang cukup besar untuk
> menampung data dan kemudian melakukan pencatatan untuk mempersiapkan alokasi
> berikutnya.
>
> Mengakses data di heap lebih lambat daripada mengakses data di stack karena
> Anda harus mengikuti pointer untuk mencapainya. Prosesor modern lebih cepat
> jika mereka lebih sedikit melompat-lompat di dalam memori. Melanjutkan analogi
> tadi, bayangkan seorang pelayan di restoran yang mengambil pesanan dari
> banyak meja. Paling efisien untuk mencatat semua pesanan di satu meja sebelum
> pindah ke meja berikutnya. Mengambil pesanan dari meja A, lalu pesanan dari
> meja B, lalu satu lagi dari meja A, dan kemudian satu lagi dari meja B akan
> menjadi proses yang jauh lebih lambat. Dengan alasan yang sama, prosesor
> dapat melakukan tugasnya dengan lebih baik jika bekerja pada data yang dekat
> dengan data lain (seperti di stack) daripada yang lebih jauh (seperti yang
> mungkin terjadi di heap).
>
> Ketika kode Anda memanggil sebuah fungsi, nilai-nilai yang diteruskan ke
> dalam fungsi tersebut (termasuk, mungkin, pointer ke data di heap) dan
> variabel lokal fungsi tersebut akan di-push ke stack. Ketika fungsi selesai,
> nilai-nilai tersebut akan di-pop dari stack.
>
> Melacak bagian kode mana yang menggunakan data apa di heap, meminimalkan
> jumlah data duplikat di heap, dan membersihkan data yang tidak terpakai di
> heap agar Anda tidak kehabisan ruang adalah semua masalah yang ditangani oleh
> ownership. Setelah Anda memahami ownership, Anda tidak perlu terlalu sering
> memikirkan stack dan heap, tetapi mengetahui bahwa tujuan utama ownership
> adalah untuk mengelola data heap dapat membantu menjelaskan mengapa cara
> kerjanya demikian.

### Aturan Ownership

Pertama, mari kita lihat aturan-aturan ownership. Ingatlah aturan-aturan ini
saat kita membahas contoh-contoh yang mengilustrasikannya:

- Setiap nilai di Rust memiliki seorang _owner_ (pemilik).
- Hanya boleh ada satu owner pada satu waktu.
- Ketika owner keluar dari cakupan (_scope_), nilainya akan dibuang (_dropped_).

### Cakupan Variabel

Sekarang setelah kita melewati sintaks dasar Rust, kami tidak akan menyertakan
semua kode `fn main() {` dalam contoh, jadi jika Anda ikut mempraktikkannya,
pastikan untuk memasukkan contoh-contoh berikut ke dalam fungsi `main` secara
manual. Hasilnya, contoh-contoh kita akan sedikit lebih ringkas, sehingga kita
bisa fokus pada detail sebenarnya daripada kode boilerplate.

Sebagai contoh pertama dari ownership, kita akan melihat _cakupan_ (_scope_)
dari beberapa variabel. Cakupan adalah rentang di dalam program di mana suatu
item bernilai valid. Perhatikan variabel berikut:

```rust
let s = "hello";
```

Variabel `s` merujuk pada sebuah string literal, di mana nilai string tersebut
di-hardcode ke dalam teks program kita. Variabel tersebut valid sejak titik
deklarasinya hingga akhir _cakupan_ saat ini. Daftar 4-1 menunjukkan sebuah
program dengan komentar yang menandai di mana variabel `s` akan bernilai valid.

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

<span class="caption">Daftar 4-1: Sebuah variabel dan cakupan di mana variabel
tersebut valid</span>

Dengan kata lain, ada dua titik waktu penting di sini:

- Ketika `s` masuk _ke dalam_ cakupan, ia valid.
- Ia tetap valid hingga keluar _dari_ cakupan.

Pada titik ini, hubungan antara cakupan dan kapan variabel menjadi valid mirip
dengan bahasa pemrograman lainnya. Sekarang kita akan membangun pemahaman di
atas dasar ini dengan memperkenalkan tipe `String`.

### Tipe `String`

Untuk mengilustrasikan aturan ownership, kita memerlukan tipe data yang lebih
kompleks daripada tipe-tipe yang telah kita bahas di bagian [“Tipe
Data”][data-types]<!-- ignore --> pada Bab 3. Tipe-tipe yang dibahas sebelumnya
memiliki ukuran yang diketahui, dapat disimpan di stack dan di-pop dari stack
ketika cakupannya berakhir, serta dapat disalin dengan cepat dan mudah untuk
membuat instans baru yang independen jika bagian kode lain perlu menggunakan
nilai yang sama dalam cakupan yang berbeda. Namun kita ingin melihat data yang
disimpan di heap dan mengeksplorasi bagaimana Rust mengetahui kapan harus
membersihkan data tersebut, dan tipe `String` adalah contoh yang sangat bagus.

Kita akan berkonsentrasi pada bagian-bagian `String` yang berkaitan dengan
ownership. Aspek-aspek ini juga berlaku untuk tipe data kompleks lainnya, baik
yang disediakan oleh pustaka standar maupun yang Anda buat sendiri. Kita akan
membahas `String` secara lebih mendalam di [Bab 8][ch8]<!-- ignore -->.

Kita telah melihat string literal, di mana nilai string di-hardcode ke dalam
program kita. String literal memang praktis, tetapi tidak cocok untuk setiap
situasi di mana kita ingin menggunakan teks. Salah satu alasannya adalah karena
string literal tidak dapat diubah (_immutable_). Alasan lainnya adalah tidak
setiap nilai string dapat diketahui saat kita menulis kode: misalnya, bagaimana
jika kita ingin menerima input pengguna dan menyimpannya? Untuk situasi
seperti ini, Rust memiliki tipe string kedua, yaitu `String`. Tipe ini
mengelola data yang dialokasikan di heap dan karenanya mampu menyimpan sejumlah
teks yang ukurannya tidak kita ketahui pada waktu kompilasi. Anda dapat membuat
`String` dari string literal menggunakan fungsi `from`, seperti ini:

```rust
let s = String::from("hello");
```

Operator titik dua ganda `::` memungkinkan kita menempatkan fungsi `from` ini di
bawah namespace tipe `String`, alih-alih menggunakan nama seperti `string_from`.
Kita akan membahas sintaks ini lebih lanjut di bagian [“Sintaks
Method”][method-syntax]<!-- ignore --> pada Bab 5, dan ketika kita membahas
namespacing dengan modul di bagian [“Jalur untuk Merujuk ke Item di Pohon
Modul”][paths-module-tree]<!-- ignore --> pada Bab 7.

Jenis string ini _dapat_ diubah (_mutated_):

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

Jadi, apa perbedaannya di sini? Mengapa `String` dapat diubah sedangkan literal
tidak? Perbedaannya terletak pada cara kedua tipe ini menangani memori.

### Memori dan Alokasi

Dalam kasus string literal, kita mengetahui isinya pada waktu kompilasi,
sehingga teks tersebut di-hardcode langsung ke dalam file executable akhir.
Inilah sebabnya string literal cepat dan efisien. Namun sifat-sifat ini hanya
berasal dari sifat string literal yang tidak dapat diubah. Sayangnya, kita
tidak dapat menaruh gumpalan memori ke dalam biner untuk setiap potongan teks
yang ukurannya tidak diketahui pada waktu kompilasi dan yang ukurannya dapat
berubah saat program berjalan.

Dengan tipe `String`, untuk mendukung potongan teks yang dapat diubah dan dapat
bertumbuh, kita perlu mengalokasikan sejumlah memori di heap, yang tidak
diketahui pada waktu kompilasi, untuk menampung isinya. Ini berarti:

- Memori harus diminta dari alokator memori saat runtime.
- Kita memerlukan cara untuk mengembalikan memori ini ke alokator ketika kita
  selesai menggunakan `String` kita.

Bagian pertama tersebut dilakukan oleh kita: saat kita memanggil `String::from`,
implementasinya meminta memori yang dibutuhkan. Hal ini cukup universal di
berbagai bahasa pemrograman.

Namun, bagian kedua berbeda. Dalam bahasa dengan _garbage collector (GC)_, GC
melacak dan membersihkan memori yang tidak digunakan lagi, dan kita tidak perlu
memikirkannya. Di sebagian besar bahasa tanpa GC, merupakan tanggung jawab kita
untuk mengidentifikasi kapan memori tidak lagi digunakan dan memanggil kode
untuk membebaskannya secara eksplisit, persis seperti saat kita memintanya.
Melakukan hal ini dengan benar secara historis merupakan masalah pemrograman
yang sulit. Jika kita lupa, kita akan memboroskan memori. Jika kita
melakukannya terlalu dini, kita akan memiliki variabel yang tidak valid. Jika
kita melakukannya dua kali, itu juga merupakan bug. Kita harus memasangkan
tepat satu `allocate` dengan tepat satu `free`.

Rust mengambil jalan yang berbeda: memori secara otomatis dikembalikan setelah
variabel yang memilikinya keluar dari cakupan. Berikut adalah versi contoh
cakupan kita dari Daftar 4-1 yang menggunakan `String` alih-alih string literal:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

Ada titik alami di mana kita dapat mengembalikan memori yang dibutuhkan oleh
`String` kita ke alokator: yaitu ketika `s` keluar dari cakupan. Ketika sebuah
variabel keluar dari cakupan, Rust memanggil fungsi khusus untuk kita. Fungsi
ini disebut [`drop`][drop]<!-- ignore -->, dan di sanalah pembuat `String`
dapat menaruh kode untuk mengembalikan memori tersebut. Rust memanggil `drop`
secara otomatis pada kurung kurawal penutup.

> Catatan: Di C++, pola melepaskan alokasi sumber daya di akhir masa hidup suatu
> item terkadang disebut _Resource Acquisition Is Initialization (RAII)_.
> Fungsi `drop` di Rust akan terasa akrab bagi Anda jika Anda pernah menggunakan
> pola RAII.

Pola ini memiliki dampak besar pada cara penulisan kode Rust. Mungkin terlihat
sederhana sekarang, tetapi perilaku kode bisa menjadi tidak terduga dalam
situasi yang lebih rumit ketika kita ingin beberapa variabel menggunakan data
yang telah kita alokasikan di heap. Mari kita jelajahi beberapa situasi
tersebut sekarang.

<!-- Old heading. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Variabel dan Data Berinteraksi dengan Move

Beberapa variabel dapat berinteraksi dengan data yang sama dengan cara yang
berbeda di Rust. Mari kita lihat contoh menggunakan bilangan bulat di Daftar
4-2.

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

<span class="caption">Daftar 4-2: Menetapkan nilai bilangan bulat dari variabel
`x` ke `y`</span>

Kita mungkin bisa menebak apa yang dilakukan kode ini: “ikatkan nilai `5` ke
`x`; lalu buat salinan nilai di `x` dan ikatkan ke `y`.” Sekarang kita memiliki
dua variabel, `x` dan `y`, dan keduanya bernilai `5`. Memang itulah yang terjadi,
karena bilangan bulat adalah nilai sederhana dengan ukuran yang diketahui dan
tetap, dan kedua nilai `5` ini di-push ke stack.

Sekarang mari kita lihat versi `String`:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

Ini terlihat sangat mirip, sehingga kita mungkin mengasumsikan bahwa cara
kerjanya akan sama: yaitu, baris kedua akan membuat salinan nilai di `s1` dan
mengikatkannya ke `s2`. Namun bukan itu yang sebenarnya terjadi.

Perhatikan Gambar 4-1 untuk melihat apa yang terjadi pada `String` di balik
layar. Sebuah `String` terdiri dari tiga bagian, yang ditunjukkan di sebelah
kiri: sebuah pointer ke memori yang menampung isi string, sebuah panjang
(_length_), dan sebuah kapasitas (_capacity_). Kumpulan data ini disimpan di
stack. Di sebelah kanan adalah memori di heap yang menampung isinya.

<img alt="Dua tabel: tabel pertama berisi representasi s1 di stack, yang
terdiri dari panjangnya (5), kapasitasnya (5), dan pointer ke nilai pertama di
tabel kedua. Tabel kedua berisi representasi data string di heap, byte demi
byte." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Gambar 4-1: Representasi dalam memori dari sebuah `String`
yang menyimpan nilai `"hello"` yang terikat pada `s1`</span>

Panjang adalah seberapa banyak memori, dalam byte, yang saat ini digunakan oleh
isi `String`. Kapasitas adalah jumlah total memori, dalam byte, yang telah
diterima oleh `String` dari alokator. Perbedaan antara panjang dan kapasitas
itu penting, tetapi tidak dalam konteks ini, jadi untuk saat ini, tidak apa-apa
untuk mengabaikan kapasitas.

Ketika kita menetapkan `s1` ke `s2`, data `String` disalin, artinya kita
menyalin pointer, panjang, dan kapasitas yang ada di stack. Kita tidak menyalin
data di heap yang dirujuk oleh pointer tersebut. Dengan kata lain, representasi
data di memori terlihat seperti Gambar 4-2.

<img alt="Tiga tabel: tabel s1 dan s2 yang masing-masing merepresentasikan string
tersebut di stack, dan keduanya menunjuk ke data string yang sama di heap."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-2: Representasi dalam memori dari variabel `s2`
yang memiliki salinan pointer, panjang, dan kapasitas milik `s1`</span>

Representasinya _tidak_ terlihat seperti Gambar 4-3, yang merupakan tampilan
memori seandainya Rust ikut menyalin data heap juga. Jika Rust melakukan ini,
operasi `s2 = s1` bisa menjadi sangat mahal dalam hal performa runtime jika
data di heap berukuran besar.

<img alt="Empat tabel: dua tabel yang merepresentasikan data stack untuk s1 dan
s2, dan masing-masing menunjuk ke salinan data string miliknya sendiri di
heap."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-3: Kemungkinan lain dari apa yang mungkin
dilakukan `s2 = s1` jika Rust menyalin data heap juga</span>

Sebelumnya, kita mengatakan bahwa ketika sebuah variabel keluar dari cakupan,
Rust secara otomatis memanggil fungsi `drop` dan membersihkan memori heap untuk
variabel tersebut. Namun Gambar 4-2 menunjukkan kedua pointer data menunjuk ke
lokasi yang sama. Ini adalah masalah: ketika `s2` dan `s1` keluar dari cakupan,
keduanya akan mencoba membebaskan memori yang sama. Ini dikenal sebagai kesalahan
_double free_ dan merupakan salah satu bug keamanan memori yang telah kita
sebutkan sebelumnya. Membebaskan memori dua kali dapat menyebabkan kerusakan
memori (_memory corruption_), yang berpotensi menimbulkan kerentanan keamanan.

Untuk memastikan keamanan memori, setelah baris `let s2 = s1;`, Rust
menganggap `s1` tidak lagi valid. Oleh karena itu, Rust tidak perlu membebaskan
apa pun ketika `s1` keluar dari cakupan. Perhatikan apa yang terjadi ketika Anda
mencoba menggunakan `s1` setelah `s2` dibuat; itu tidak akan berhasil:

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Anda akan mendapatkan kesalahan seperti ini karena Rust mencegah Anda
menggunakan reference yang sudah tidak valid:

```console
{{#include ../../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Jika Anda pernah mendengar istilah _shallow copy_ dan _deep copy_ saat bekerja
dengan bahasa lain, konsep menyalin pointer, panjang, dan kapasitas tanpa
menyalin datanya mungkin terdengar seperti membuat shallow copy. Namun karena
Rust juga membuat variabel pertama menjadi tidak valid, alih-alih disebut
shallow copy, hal ini dikenal sebagai _move_. Dalam contoh ini, kita akan
mengatakan bahwa `s1` di-_move_ (dipindahkan) ke dalam `s2`. Jadi, apa yang
sebenarnya terjadi ditunjukkan pada Gambar 4-4.

<img alt="Tiga tabel: tabel s1 dan s2 yang masing-masing merepresentasikan string
tersebut di stack, dan keduanya menunjuk ke data string yang sama di heap.
Tabel s1 berwarna abu-abu karena s1 tidak lagi valid; hanya s2 yang dapat
digunakan untuk mengakses data heap." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Gambar 4-4: Representasi dalam memori setelah `s1`
menjadi tidak valid</span>

Itu menyelesaikan masalah kita! Dengan hanya `s2` yang valid, ketika ia keluar
dari cakupan, ia sendiri yang akan membebaskan memori, dan selesai.

Selain itu, ada pilihan desain yang tersirat dari hal ini: Rust tidak akan
pernah secara otomatis membuat salinan “deep” dari data Anda. Oleh karena itu,
setiap penyalinan _otomatis_ dapat diasumsikan tidak mahal dalam hal performa
runtime.

<!-- Old heading. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Variabel dan Data Berinteraksi dengan Clone

Jika kita _memang_ ingin menyalin secara mendalam (_deeply copy_) data heap
dari `String`, bukan hanya data stack-nya, kita dapat menggunakan method umum
yang disebut `clone`. Kita akan membahas sintaks method di Bab 5, tetapi karena
method adalah fitur umum di banyak bahasa pemrograman, Anda mungkin pernah
melihatnya sebelumnya.

Berikut adalah contoh cara kerja method `clone`:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

Ini bekerja dengan baik dan secara eksplisit menghasilkan perilaku yang
ditunjukkan pada Gambar 4-3, di mana data heap _benar-benar_ disalin.

Ketika Anda melihat pemanggilan `clone`, Anda tahu bahwa beberapa kode sembarang
sedang dieksekusi dan kode tersebut mungkin mahal. Itu adalah indikator visual
bahwa sesuatu yang berbeda sedang terjadi.

#### Data Khusus Stack: Copy

Ada satu hal lagi yang belum kita bahas. Kode yang menggunakan bilangan bulat
berikut ini—yang sebagian ditunjukkan pada Daftar 4-2—berfungsi dan valid:

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Namun kode ini tampaknya bertentangan dengan apa yang baru saja kita pelajari:
kita tidak memanggil `clone`, tetapi `x` masih valid dan tidak di-move ke `y`.

Alasannya adalah bahwa tipe seperti bilangan bulat yang memiliki ukuran yang
diketahui pada waktu kompilasi disimpan sepenuhnya di stack, sehingga salinan
nilai sebenarnya cepat dibuat. Itu berarti tidak ada alasan bagi kita untuk
mencegah `x` tetap valid setelah kita membuat variabel `y`. Dengan kata lain,
tidak ada perbedaan antara penyalinan deep dan shallow di sini, sehingga
memanggil `clone` tidak akan melakukan sesuatu yang berbeda dari penyalinan
shallow biasa, dan kita dapat melewatkannya.

Rust memiliki anotasi khusus yang disebut trait `Copy` yang dapat kita
tempatkan pada tipe yang disimpan di stack, seperti halnya bilangan bulat (kita
akan membahas lebih lanjut tentang trait di [Bab 10][traits]<!-- ignore -->).
Jika suatu tipe mengimplementasikan trait `Copy`, variabel yang menggunakannya
tidak melakukan move, melainkan disalin secara trivial, sehingga tetap valid
setelah ditetapkan ke variabel lain.

Rust tidak akan mengizinkan kita memberi anotasi `Copy` pada suatu tipe jika
tipe tersebut, atau bagian mana pun darinya, telah mengimplementasikan trait
`Drop`. Jika tipe tersebut memerlukan sesuatu yang khusus terjadi saat nilainya
keluar dari cakupan dan kita menambahkan anotasi `Copy` ke tipe tersebut, kita
akan mendapatkan kesalahan waktu kompilasi. Untuk mempelajari cara menambahkan
anotasi `Copy` ke tipe Anda guna mengimplementasikan trait tersebut, lihat
[“Derivable Trait”][derivable-traits]<!-- ignore --> di Lampiran C.

Jadi, tipe apa saja yang mengimplementasikan trait `Copy`? Anda dapat memeriksa
dokumentasi untuk tipe yang bersangkutan guna memastikannya, tetapi sebagai
aturan umum, setiap kelompok nilai skalar sederhana dapat mengimplementasikan
`Copy`, dan tidak ada yang memerlukan alokasi atau merupakan suatu bentuk
sumber daya yang dapat mengimplementasikan `Copy`. Berikut adalah beberapa tipe
yang mengimplementasikan `Copy`:

- Semua tipe bilangan bulat, seperti `u32`.
- Tipe Boolean, `bool`, dengan nilai `true` dan `false`.
- Semua tipe floating-point, seperti `f64`.
- Tipe karakter, `char`.
- Tuple, jika hanya berisi tipe yang juga mengimplementasikan `Copy`. Misalnya,
  `(i32, i32)` mengimplementasikan `Copy`, tetapi `(i32, String)` tidak.

### Ownership dan Fungsi

Mekanisme meneruskan nilai ke sebuah fungsi mirip dengan mekanisme saat
menetapkan nilai ke sebuah variabel. Meneruskan variabel ke fungsi akan
melakukan move atau copy, sama seperti penetapan nilai. Daftar 4-3 memiliki
contoh dengan beberapa anotasi yang menunjukkan di mana variabel masuk dan
keluar dari cakupan.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

<span class="caption">Daftar 4-3: Fungsi dengan anotasi ownership dan
cakupan</span>

Jika kita mencoba menggunakan `s` setelah pemanggilan `takes_ownership`, Rust
akan memunculkan kesalahan waktu kompilasi. Pemeriksaan statis ini melindungi
kita dari kesalahan. Cobalah menambahkan kode ke `main` yang menggunakan `s` dan
`x` untuk melihat di mana Anda dapat menggunakannya dan di mana aturan ownership
mencegah Anda melakukannya.

### Nilai Kembalian dan Cakupan

Mengembalikan nilai juga dapat mentransfer ownership. Daftar 4-4 menunjukkan
contoh fungsi yang mengembalikan suatu nilai, dengan anotasi yang mirip dengan
yang ada di Daftar 4-3.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

<span class="caption">Daftar 4-4: Mentransfer ownership dari nilai
kembalian</span>

Ownership suatu variabel selalu mengikuti pola yang sama: menetapkan nilai ke
variabel lain akan memindahkannya (move). Ketika variabel yang menyertakan data
di heap keluar dari cakupan, nilainya akan dibersihkan oleh `drop` kecuali
ownership data tersebut telah dipindahkan ke variabel lain.

Meskipun cara ini berhasil, mengambil ownership lalu mengembalikan ownership
pada setiap fungsi terasa agak merepotkan. Bagaimana jika kita ingin membiarkan
suatu fungsi menggunakan sebuah nilai tanpa mengambil ownership-nya? Cukup
mengganggu bahwa apa pun yang kita teruskan ke fungsi juga harus dikembalikan
lagi jika kita ingin menggunakannya kembali, selain data apa pun yang dihasilkan
dari badan fungsi yang mungkin juga ingin kita kembalikan.

Rust memang memungkinkan kita mengembalikan beberapa nilai menggunakan tuple,
seperti yang ditunjukkan pada Daftar 4-5.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

<span class="caption">Daftar 4-5: Mengembalikan ownership parameter</span>

Namun ini terlalu banyak seremoni dan merepotkan untuk konsep yang seharusnya
umum digunakan. Untungnya bagi kita, Rust memiliki fitur untuk menggunakan suatu
nilai tanpa mentransfer ownership, yang disebut _reference_.

[data-types]: ch03-02-data-types.html#tipe-data
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[method-syntax]: ch05-03-method-syntax.html#sintaks-method
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[drop]: ../std/ops/trait.Drop.html#tymethod.drop
