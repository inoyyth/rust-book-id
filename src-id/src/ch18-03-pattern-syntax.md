## Sintaks Pola

Di bagian ini, kami mengumpulkan semua sintaks yang valid dalam pola serta
membahas mengapa dan kapan Anda mungkin ingin menggunakan masing-masingnya.

### Mencocokkan Literal

Seperti yang Anda lihat di Bab 6, Anda dapat mencocokkan pola terhadap literal
secara langsung. Kode berikut memberikan beberapa contoh:

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

Kode ini mencetak `one` karena nilai dalam `x` adalah 1. Sintaks ini berguna
ketika Anda ingin kode Anda mengambil tindakan jika mendapatkan nilai konkret
tertentu.

### Mencocokkan Variabel Bernama

Variabel bernama adalah pola *irrefutable* yang cocok dengan nilai apa pun, dan
kita telah menggunakannya berkali-kali dalam buku ini. Namun, ada kerumitan
ketika Anda menggunakan variabel bernama dalam ekspresi `match`. Karena `match`
memulai cakupan baru, variabel yang dideklarasikan sebagai bagian dari pola di
dalam ekspresi `match` akan membayangi (*shadow*) variabel dengan nama yang
sama di luar konstruk `match`, sebagaimana halnya dengan semua variabel. Pada
Daftar 18-11, kita mendeklarasikan variabel bernama `x` dengan nilai `Some(5)`
dan variabel `y` dengan nilai `10`. Kita kemudian membuat ekspresi `match` pada
nilai `x`. Perhatikan pola-pola di lengan `match` dan `println!` di bagian
akhir, dan cobalah menebak apa yang akan dicetak kode sebelum menjalankannya
atau membaca lebih lanjut.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-11/src/main.rs:here}}
```

<span class="caption">Daftar 18-11: Ekspresi `match` dengan sebuah lengan yang
memperkenalkan variabel `y` yang membayangi (*shadowed*)</span>

Mari kita telusuri apa yang terjadi saat ekspresi `match` dijalankan. Pola pada
lengan `match` pertama tidak cocok dengan nilai `x` yang telah didefinisikan,
sehingga kode berlanjut.

Pola pada lengan `match` kedua memperkenalkan variabel baru bernama `y` yang
akan cocok dengan nilai apa pun di dalam nilai `Some`. Karena kita berada di
cakupan baru di dalam ekspresi `match`, ini adalah variabel `y` yang baru, bukan
`y` yang kita deklarasikan di awal dengan nilai 10. Pengikatan `y` baru ini
akan cocok dengan nilai apa pun di dalam `Some`, yang merupakan isi dari `x`.
Oleh karena itu, `y` baru ini mengikat ke nilai di dalam `Some` pada `x`. Nilai
tersebut adalah `5`, sehingga ekspresi untuk lengan tersebut dieksekusi dan
mencetak `Matched, y = 5`.

Jika `x` bernilai `None` alih-alih `Some(5)`, pola pada dua lengan pertama
tidak akan cocok, sehingga nilainya akan cocok dengan garis bawah (*underscore*).
Kita tidak memperkenalkan variabel `x` dalam pola lengan garis bawah, sehingga
`x` dalam ekspresi tetap merupakan `x` bagian luar yang belum di-*shadow*.
Dalam kasus hipotetis ini, `match` akan mencetak `Default case, x = None`.

Ketika ekspresi `match` selesai, cakupannya berakhir, begitu pula cakupan `y`
bagian dalam. `println!` terakhir menghasilkan `at the end: x = Some(5), y = 10`.

Untuk membuat ekspresi `match` yang membandingkan nilai `x` dan `y` bagian
luar, alih-alih memperkenalkan variabel yang membayangi, kita perlu menggunakan
kondisional *match guard* sebagai gantinya. Kita akan membahas *match guard*
nanti di bagian [“Kondisi Tambahan dengan Match Guard”](#kondisi-tambahan-dengan-match-guard)<!--
ignore -->.

### Beberapa Pola

Dalam ekspresi `match`, Anda dapat mencocokkan beberapa pola menggunakan
sintaks `|`, yang merupakan operator _or_ pola. Sebagai contoh, pada kode
berikut kita mencocokkan nilai `x` terhadap lengan-lengan `match`, di mana
lengan pertama memiliki opsi _or_, yang berarti jika nilai `x` cocok dengan
salah satu nilai pada lengan tersebut, kode lengan itu akan dijalankan:

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

Kode ini mencetak `one or two`.

### Mencocokkan Rentang Nilai dengan `..=`

Sintaks `..=` memungkinkan kita mencocokkan rentang nilai inklusif. Pada kode
berikut, ketika sebuah pola cocok dengan nilai mana pun di dalam rentang yang
diberikan, lengan tersebut akan dieksekusi:

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

Jika `x` adalah 1, 2, 3, 4, atau 5, lengan pertama akan cocok. Sintaks ini
lebih praktis untuk banyak nilai pencocokan dibandingkan menggunakan operator
`|` untuk mengekspresikan ide yang sama; jika kita menggunakan `|`, kita harus
menentukan `1 | 2 | 3 | 4 | 5`. Menentukan rentang jauh lebih singkat, terutama
jika kita ingin mencocokkan, katakanlah, angka apa pun antara 1 dan 1.000!

Kompiler memeriksa bahwa rentang tidak kosong pada waktu kompilasi, dan karena
satu-satunya tipe yang dapat diketahui oleh Rust apakah rentangnya kosong atau
tidak adalah `char` dan nilai numerik, rentang hanya diizinkan dengan nilai
numerik atau `char`.

Berikut adalah contoh menggunakan rentang nilai `char`:

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

Rust dapat mengetahui bahwa `'c'` berada dalam rentang pola pertama dan mencetak
`early ASCII letter`.

### Destrukturisasi untuk Memecah Nilai

Kita juga dapat menggunakan pola untuk mendestrukturisasi struct, enum, dan
tuple guna menggunakan bagian-bagian berbeda dari nilai tersebut. Mari kita
bahas masing-masing nilai tersebut.

#### Destrukturisasi Struct

Daftar 18-12 menunjukkan sebuah struct `Point` dengan dua field, `x` dan `y`,
yang dapat kita pecah menggunakan pola dengan pernyataan `let`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-12/src/main.rs}}
```

<span class="caption">Daftar 18-12: Mendestrukturisasi field-field struct ke
dalam variabel terpisah</span>

Kode ini membuat variabel `a` dan `b` yang cocok dengan nilai field `x` dan `y`
dari struct `p`. Contoh ini menunjukkan bahwa nama variabel dalam pola tidak
harus sama dengan nama field struct. Namun, merupakan hal yang umum untuk
menyamakan nama variabel dengan nama field agar lebih mudah mengingat variabel
mana berasal dari field mana. Karena penggunaan yang umum ini, dan karena
menulis `let Point { x: x, y: y } = p;` mengandung banyak duplikasi, Rust
memiliki bentuk singkat (*shorthand*) untuk pola yang mencocokkan field struct:
Anda hanya perlu mencantumkan nama field struct tersebut, dan variabel yang
dibuat dari pola akan memiliki nama yang sama. Daftar 18-13 berperilaku sama
dengan kode pada Daftar 18-12, tetapi variabel yang dibuat dalam pola `let`
adalah `x` dan `y` alih-alih `a` dan `b`.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-13/src/main.rs}}
```

<span class="caption">Daftar 18-13: Mendestrukturisasi field struct menggunakan
bentuk singkat field struct</span>

Kode ini membuat variabel `x` dan `y` yang cocok dengan field `x` dan `y` dari
variabel `p`. Hasilnya adalah variabel `x` dan `y` berisi nilai dari struct
`p`.

Kita juga dapat melakukan destrukturisasi dengan nilai literal sebagai bagian
dari pola struct alih-alih membuat variabel untuk semua field. Melakukan hal
tersebut memungkinkan kita menguji beberapa field untuk nilai tertentu sembari
membuat variabel untuk mendestrukturisasi field lainnya.

Pada Daftar 18-14, kita memiliki ekspresi `match` yang memisahkan nilai `Point`
menjadi tiga kasus: titik yang berada tepat di sumbu `x` (yang bernilai benar
ketika `y = 0`), di sumbu `y` (`x = 0`), atau bukan keduanya.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-14/src/main.rs:here}}
```

<span class="caption">Daftar 18-14: Mendestrukturisasi dan mencocokkan nilai
literal dalam satu pola</span>

Lengan pertama akan mencocokkan titik mana pun yang berada di sumbu `x` dengan
menentukan bahwa field `y` cocok jika nilainya cocok dengan literal `0`. Pola
tersebut tetap membuat variabel `x` yang dapat kita gunakan dalam kode untuk
lengan ini.

Serupa dengan itu, lengan kedua mencocokkan titik mana pun di sumbu `y` dengan
menentukan bahwa field `x` cocok jika nilainya adalah `0` dan membuat variabel
`y` untuk nilai field `y`. Lengan ketiga tidak menentukan literal apa pun,
sehingga mencocokkan `Point` lainnya dan membuat variabel untuk kedua field `x`
dan `y`.

Dalam contoh ini, nilai `p` cocok dengan lengan kedua karena `x` berisi 0,
sehingga kode ini akan mencetak `On the y axis at 7`.

Ingat bahwa ekspresi `match` berhenti memeriksa lengan setelah menemukan pola
pertama yang cocok, jadi meskipun `Point { x: 0, y: 0}` berada di sumbu `x` dan
sumbu `y`, kode ini hanya akan mencetak `On the x axis at 0`.

#### Destrukturisasi Enum

Kita telah mendestrukturisasi enum di buku ini (misalnya, Daftar 6-5 di Bab 6),
tetapi belum membahas secara eksplisit bahwa pola untuk mendestrukturisasi
sebuah enum sesuai dengan cara data yang disimpan di dalam enum tersebut
didefinisikan. Sebagai contoh, pada Daftar 18-15 kita menggunakan enum
`Message` dari Daftar 6-2 dan menulis `match` dengan pola yang akan
mendestrukturisasi setiap nilai bagian dalam.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-15/src/main.rs}}
```

<span class="caption">Daftar 18-15: Mendestrukturisasi varian enum yang
menampung berbagai jenis nilai</span>

Kode ini akan mencetak `Change the color to red 0, green 160, and blue 255`.
Cobalah mengubah nilai `msg` untuk melihat kode dari lengan lainnya berjalan.

Untuk varian enum tanpa data apa pun, seperti `Message::Quit`, kita tidak dapat
mendestrukturisasi nilainya lebih jauh. Kita hanya dapat mencocokkan pada nilai
literal `Message::Quit`, dan tidak ada variabel dalam pola tersebut.

Untuk varian enum mirip struct, seperti `Message::Move`, kita dapat menggunakan
pola yang serupa dengan pola yang kita tentukan untuk mencocokkan struct.
Setelah nama varian, kita menempatkan tanda kurung kurawal lalu mencantumkan
field dengan variabel sehingga kita memecah bagian-bagiannya untuk digunakan
dalam kode lengan ini. Di sini kita menggunakan bentuk singkat seperti yang
kita lakukan pada Daftar 18-13.

Untuk varian enum mirip tuple, seperti `Message::Write` yang menampung tuple
dengan satu elemen dan `Message::ChangeColor` yang menampung tuple dengan tiga
elemen, polanya mirip dengan pola yang kita tentukan untuk mencocokkan tuple.
Jumlah variabel dalam pola harus cocok dengan jumlah elemen dalam varian yang
sedang kita cocokkan.

#### Destrukturisasi Struct dan Enum Bersarang

Sejauh ini, contoh kita semuanya mencocokkan struct atau enum sedalam satu
tingkat, tetapi pencocokan dapat bekerja pada item bersarang (*nested*) juga!
Sebagai contoh, kita dapat melakukan *refactor* kode pada Daftar 18-15 untuk
mendukung warna RGB dan HSV dalam pesan `ChangeColor`, seperti yang ditunjukkan
pada Daftar 18-16.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-16/src/main.rs}}
```

<span class="caption">Daftar 18-16: Mencocokkan pada enum bersarang</span>

Pola pada lengan pertama dalam ekspresi `match` mencocokkan varian enum
`Message::ChangeColor` yang berisi varian `Color::Rgb`; kemudian pola tersebut
mengikat ke tiga nilai `i32` di dalamnya. Pola lengan kedua juga mencocokkan
varian enum `Message::ChangeColor`, tetapi enum bagian dalamnya mencocokkan
`Color::Hsv` sebagai gantinya. Kita dapat menentukan kondisi kompleks ini dalam
satu ekspresi `match`, meskipun melibatkan dua enum.

#### Destrukturisasi Struct dan Tuple

Kita dapat memadukan, mencocokkan, dan menyarangkan pola destrukturisasi dengan
cara yang lebih kompleks lagi. Contoh berikut menunjukkan destrukturisasi
rumit di mana kita menyarangkan struct dan tuple di dalam tuple dan
mendestrukturisasi semua nilai primitifnya:

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

Kode ini memungkinkan kita memecah tipe yang kompleks menjadi bagian-bagian
komponennya sehingga kita dapat menggunakan nilai yang kita minati secara
terpisah.

Destrukturisasi dengan pola adalah cara yang praktis untuk menggunakan
potongan-potongan nilai, seperti nilai dari setiap field dalam struct, secara
terpisah satu sama lain.

### Mengabaikan Nilai dalam Pola

Anda telah melihat bahwa terkadang berguna untuk mengabaikan nilai dalam sebuah
pola, seperti pada lengan terakhir `match`, untuk mendapatkan penampung
(*catchall*) yang sebenarnya tidak melakukan apa-apa tetapi menangani semua
nilai tersisa yang mungkin ada. Ada beberapa cara untuk mengabaikan seluruh
nilai atau bagian nilai dalam sebuah pola: menggunakan pola `_` (yang telah Anda
lihat), menggunakan pola `_` di dalam pola lain, menggunakan nama yang dimulai
dengan garis bawah (*underscore*), atau menggunakan `..` untuk mengabaikan sisa
bagian suatu nilai. Mari kita jelajahi bagaimana dan mengapa menggunakan
masing-masing pola ini.

#### Mengabaikan Seluruh Nilai dengan `_`

Kita telah menggunakan garis bawah sebagai pola wildcard yang akan cocok dengan
nilai apa pun tetapi tidak mengikat nilai tersebut. Ini sangat berguna sebagai
lengan terakhir dalam ekspresi `match`, tetapi kita juga dapat menggunakannya
dalam pola apa pun, termasuk parameter fungsi, seperti yang ditunjukkan pada
Daftar 18-17.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-17/src/main.rs}}
```

<span class="caption">Daftar 18-17: Menggunakan `_` dalam signature fungsi</span>

Kode ini akan sepenuhnya mengabaikan nilai `3` yang diteruskan sebagai argumen
pertama, dan akan mencetak `This code only uses the y parameter: 4`.

Dalam kebanyakan kasus ketika Anda tidak lagi memerlukan parameter fungsi
tertentu, Anda akan mengubah signature-nya agar tidak menyertakan parameter
yang tidak terpakai tersebut. Mengabaikan parameter fungsi bisa sangat berguna
dalam kasus ketika, misalnya, Anda mengimplementasikan sebuah trait dan Anda
memerlukan signature tipe tertentu tetapi badan fungsi dalam implementasi Anda
tidak membutuhkan salah satu parameternya. Dengan demikian Anda terhindar dari
peringatan kompiler tentang parameter fungsi yang tidak digunakan, seperti yang
akan Anda dapatkan jika Anda menggunakan nama sebagai gantinya.

#### Mengabaikan Bagian dari Nilai dengan `_` Bersarang

Kita juga dapat menggunakan `_` di dalam pola lain untuk mengabaikan hanya
sebagian dari suatu nilai, misalnya, ketika kita hanya ingin menguji sebagian
nilai tetapi tidak menggunakan bagian lainnya dalam kode terkait yang ingin
kita jalankan. Daftar 18-18 menunjukkan kode yang bertanggung jawab mengelola
nilai pengaturan. Persyaratan bisnisnya adalah pengguna tidak boleh menimpa
penyesuaian pengaturan yang sudah ada, tetapi dapat menghapus pengaturan dan
memberinya nilai jika saat ini belum diatur.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-18/src/main.rs:here}}
```

<span class="caption">Daftar 18-18: Menggunakan garis bawah di dalam pola yang
mencocokkan varian `Some` ketika kita tidak perlu menggunakan nilai di dalam
`Some`</span>

Kode ini akan mencetak `Can't overwrite an existing customized value` dan
kemudian `setting is Some(5)`. Pada lengan `match` pertama, kita tidak perlu
mencocokkan atau menggunakan nilai di dalam kedua varian `Some`, tetapi kita
perlu menguji kasus ketika `setting_value` dan `new_setting_value` adalah
varian `Some`. Dalam kasus itu, kita mencetak alasan tidak mengubah
`setting_value`, dan nilainya tidak diubah.

Dalam semua kasus lainnya (jika `setting_value` atau `new_setting_value` bernilai
`None`) yang dinyatakan oleh pola `_` pada lengan kedua, kita ingin mengizinkan
`new_setting_value` menjadi `setting_value`.

Kita juga dapat menggunakan garis bawah di beberapa tempat dalam satu pola
untuk mengabaikan nilai tertentu. Daftar 18-19 menunjukkan contoh mengabaikan
nilai kedua dan keempat dalam tuple berisi lima item.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-19/src/main.rs:here}}
```

<span class="caption">Daftar 18-19: Mengabaikan beberapa bagian dari sebuah
tuple</span>

Kode ini akan mencetak `Some numbers: 2, 8, 32`, dan nilai 4 serta 16 akan
diabaikan.

#### Mengabaikan Variabel yang Tidak Digunakan dengan Memulai Namanya Menggunakan `_`

Jika Anda membuat variabel tetapi tidak menggunakannya di mana pun, Rust
biasanya akan mengeluarkan peringatan karena variabel yang tidak digunakan bisa
jadi merupakan bug. Namun, terkadang berguna untuk dapat membuat variabel yang
belum akan Anda gunakan, seperti saat Anda membuat prototipe atau baru memulai
proyek. Dalam situasi ini, Anda dapat memberi tahu Rust agar tidak memberi
peringatan tentang variabel yang tidak digunakan dengan memulai nama variabel
tersebut menggunakan garis bawah. Pada Daftar 18-20, kita membuat dua variabel
yang tidak digunakan, tetapi saat mengompilasi kode ini, kita seharusnya hanya
mendapatkan peringatan untuk salah satunya.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-20/src/main.rs}}
```

<span class="caption">Daftar 18-20: Memulai nama variabel dengan garis bawah
untuk menghindari peringatan variabel yang tidak digunakan</span>

Di sini kita mendapatkan peringatan karena tidak menggunakan variabel `y`,
tetapi kita tidak mendapatkan peringatan karena tidak menggunakan `_x`.

Perhatikan bahwa ada perbedaan halus antara hanya menggunakan `_` dan
menggunakan nama yang dimulai dengan garis bawah. Sintaks `_x` tetap mengikat
nilai ke variabel, sedangkan `_` tidak mengikat sama sekali. Untuk menunjukkan
kasus di mana perbedaan ini penting, Daftar 18-21 akan memberi kita sebuah
error.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-21/src/main.rs:here}}
```

<span class="caption">Daftar 18-21: Variabel tidak terpakai yang dimulai dengan
garis bawah tetap mengikat nilai, yang mungkin mengambil alih ownership dari
nilai tersebut</span>

Kita akan menerima error karena nilai `s` tetap akan dipindahkan (*moved*) ke
dalam `_s`, yang mencegah kita menggunakan `s` lagi. Namun, menggunakan garis
bawah itu sendiri tidak pernah mengikat ke nilai. Daftar 18-22 akan terkompilasi
tanpa error apa pun karena `s` tidak dipindahkan ke dalam `_`.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-22/src/main.rs:here}}
```

<span class="caption">Daftar 18-22: Menggunakan garis bawah tidak mengikat
nilai</span>

Kode ini berfungsi dengan baik karena kita tidak pernah mengikat `s` ke apa
pun; nilainya tidak dipindahkan.

#### Mengabaikan Sisa Bagian Nilai dengan `..`

Dengan nilai yang memiliki banyak bagian, kita dapat menggunakan sintaks `..`
untuk menggunakan bagian tertentu dan mengabaikan sisanya, menghindari
keharusan mencantumkan garis bawah untuk setiap nilai yang diabaikan. Pola `..`
mengabaikan bagian mana pun dari nilai yang belum kita cocokkan secara
eksplisit di sisa pola. Pada Daftar 18-23, kita memiliki struct `Point` yang
menampung koordinat dalam ruang tiga dimensi. Dalam ekspresi `match`, kita
hanya ingin beroperasi pada koordinat `x` dan mengabaikan nilai pada field `y`
dan `z`.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-23/src/main.rs:here}}
```

<span class="caption">Daftar 18-23: Mengabaikan semua field `Point` kecuali
`x` dengan menggunakan `..`</span>

Kita mencantumkan nilai `x` lalu cukup menyertakan pola `..`. Ini lebih cepat
daripada harus mencantumkan `y: _` dan `z: _`, terutama ketika kita bekerja
dengan struct yang memiliki banyak field dalam situasi di mana hanya satu atau
dua field yang relevan.

Sintaks `..` akan meluas menjadi sebanyak mungkin nilai yang diperlukan. Daftar
18-24 menunjukkan cara menggunakan `..` dengan tuple.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-24/src/main.rs}}
```

<span class="caption">Daftar 18-24: Hanya mencocokkan nilai pertama dan
terakhir dalam tuple serta mengabaikan semua nilai lainnya</span>

Dalam kode ini, nilai pertama dan terakhir dicocokkan dengan `first` dan
`last`. `..` akan mencocokkan dan mengabaikan semua yang ada di tengah.

Namun, penggunaan `..` harus tidak ambigu. Jika tidak jelas nilai mana yang
dimaksudkan untuk pencocokan dan mana yang harus diabaikan, Rust akan memberi
kita error. Daftar 18-25 menunjukkan contoh penggunaan `..` secara ambigu,
sehingga tidak akan terkompilasi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-25/src/main.rs}}
```

<span class="caption">Daftar 18-25: Upaya menggunakan `..` dengan cara yang
ambigu</span>

Ketika kita mengompilasi contoh ini, kita mendapatkan error berikut:

```console
{{#include ../../listings/ch18-patterns-and-matching/listing-18-25/output.txt}}
```

Mustahil bagi Rust untuk menentukan berapa banyak nilai dalam tuple yang harus
diabaikan sebelum mencocokkan nilai dengan `second` dan berapa banyak nilai
selanjutnya yang harus diabaikan setelah itu. Kode ini bisa berarti kita ingin
mengabaikan `2`, mengikat `second` ke `4`, lalu mengabaikan `8`, `16`, dan `32`;
atau kita ingin mengabaikan `2` dan `4`, mengikat `second` ke `8`, lalu
mengabaikan `16` dan `32`; dan seterusnya. Nama variabel `second` tidak
memiliki arti khusus bagi Rust, sehingga kita mendapatkan error kompiler karena
menggunakan `..` di dua tempat seperti ini bersifat ambigu.

### Kondisi Tambahan dengan Match Guard

*Match guard* adalah kondisi `if` tambahan, yang ditentukan setelah pola pada
lengan `match`, yang juga harus cocok agar lengan tersebut dipilih. *Match
guard* berguna untuk mengekspresikan ide yang lebih kompleks daripada yang
dimungkinkan oleh pola saja.

Kondisi tersebut dapat menggunakan variabel yang dibuat dalam pola. Daftar
18-26 menunjukkan `match` di mana lengan pertamanya memiliki pola `Some(x)` dan
juga memiliki *match guard* berupa `if x % 2 == 0` (yang akan bernilai benar
jika angkanya genap).

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-26/src/main.rs:here}}
```

<span class="caption">Daftar 18-26: Menambahkan *match guard* ke sebuah
pola</span>

Contoh ini akan mencetak `The number 4 is even`. Ketika `num` dibandingkan
dengan pola pada lengan pertama, nilainya cocok, karena `Some(4)` cocok dengan
`Some(x)`. Kemudian *match guard* memeriksa apakah sisa pembagian `x` dengan 2
sama dengan 0, dan karena benar, lengan pertama dipilih.

Seandainya `num` bernilai `Some(5)`, *match guard* pada lengan pertama akan
bernilai salah karena sisa pembagian 5 dengan 2 adalah 1, yang tidak sama
dengan 0. Rust kemudian akan beralih ke lengan kedua, yang akan cocok karena
lengan kedua tidak memiliki *match guard* dan karenanya cocok dengan varian
`Some` mana pun.

Tidak ada cara untuk mengekspresikan kondisi `if x % 2 == 0` di dalam pola,
sehingga *match guard* memberi kita kemampuan untuk mengekspresikan logika ini.
Kelemahan dari daya ekspresi tambahan ini adalah kompiler tidak mencoba
memeriksa kelengkapan (*exhaustiveness*) ketika ekspresi *match guard* terlibat.

Pada Daftar 18-11, kami menyebutkan bahwa kita dapat menggunakan *match guard*
untuk menyelesaikan masalah pembayangan pola (*pattern-shadowing*). Ingat bahwa
kita membuat variabel baru di dalam pola pada ekspresi `match` alih-alih
menggunakan variabel di luar `match`. Variabel baru tersebut berarti kita tidak
dapat menguji terhadap nilai variabel bagian luar. Daftar 18-27 menunjukkan
cara kita dapat menggunakan *match guard* untuk memperbaiki masalah ini.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-27/src/main.rs}}
```

<span class="caption">Daftar 18-27: Menggunakan *match guard* untuk menguji
kesamaan dengan variabel luar</span>

Kode ini sekarang akan mencetak `Default case, x = Some(5)`. Pola pada lengan
`match` kedua tidak memperkenalkan variabel `y` baru yang akan membayangi `y`
bagian luar, yang berarti kita dapat menggunakan `y` bagian luar dalam *match
guard*. Alih-alih menentukan pola sebagai `Some(y)`, yang akan membayangi `y`
bagian luar, kita menentukan `Some(n)`. Ini membuat variabel `n` baru yang tidak
membayangi apa pun karena tidak ada variabel `n` di luar `match`.

*Match guard* `if n == y` bukanlah sebuah pola dan karenanya tidak
memperkenalkan variabel baru. `y` ini _adalah_ `y` bagian luar alih-alih `y`
baru yang di-*shadow*, dan kita dapat mencari nilai yang memiliki nilai sama
dengan `y` bagian luar dengan membandingkan `n` dengan `y`.

Anda juga dapat menggunakan operator _or_ `|` dalam *match guard* untuk
menentukan beberapa pola; kondisi *match guard* akan berlaku untuk semua pola
tersebut. Daftar 18-28 menunjukkan prioritas (*precedence*) saat menggabungkan
pola yang menggunakan `|` dengan *match guard*. Bagian penting dari contoh ini
adalah bahwa *match guard* `if y` berlaku untuk `4`, `5`, _dan_ `6`, meskipun
sekilas tampak seolah-olah `if y` hanya berlaku untuk `6`.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-28/src/main.rs:here}}
```

<span class="caption">Daftar 18-28: Menggabungkan beberapa pola dengan *match
guard*</span>

Kondisi pencocokan menyatakan bahwa lengan hanya cocok jika nilai `x` sama
dengan `4`, `5`, atau `6` _dan_ jika `y` bernilai `true`. Ketika kode ini
dijalankan, pola lengan pertama cocok karena `x` adalah `4`, tetapi *match
guard* `if y` bernilai salah, sehingga lengan pertama tidak dipilih. Kode
berlanjut ke lengan kedua, yang cocok, dan program ini mencetak `no`. Alasannya
adalah kondisi `if` berlaku untuk keseluruhan pola `4 | 5 | 6`, bukan hanya
untuk nilai terakhir `6`. Dengan kata lain, prioritas *match guard* dalam
hubungannya dengan sebuah pola berperilaku seperti ini:

```text
(4 | 5 | 6) if y => ...
```

alih-alih seperti ini:

```text
4 | 5 | (6 if y) => ...
```

Setelah menjalankan kode, perilaku prioritas tersebut tampak jelas: seandainya
*match guard* hanya diterapkan pada nilai terakhir dalam daftar nilai yang
ditentukan menggunakan operator `|`, lengan tersebut pasti sudah cocok dan
program akan mencetak `yes`.

### Pengikatan `@`

Operator _at_ `@` memungkinkan kita membuat variabel yang menampung nilai pada
saat yang sama ketika kita menguji nilai tersebut untuk pencocokan pola. Pada
Daftar 18-29, kita ingin menguji bahwa field `id` dari `Message::Hello` berada
dalam rentang `3..=7`. Kita juga ingin mengikat nilainya ke variabel
`id_variable` agar dapat menggunakannya dalam kode yang terkait dengan lengan
tersebut. Kita dapat menamai variabel ini `id`, sama seperti nama field-nya,
tetapi untuk contoh ini kita akan menggunakan nama yang berbeda.

```rust
{{#rustdoc_include ../../listings/ch18-patterns-and-matching/listing-18-29/src/main.rs:here}}
```

<span class="caption">Daftar 18-29: Menggunakan `@` untuk mengikat ke nilai
dalam pola sekaligus mengujinya</span>

Contoh ini akan mencetak `Found an id in range: 5`. Dengan menentukan
`id_variable @` sebelum rentang `3..=7`, kita menangkap nilai apa pun yang
cocok dengan rentang tersebut sekaligus menguji bahwa nilainya cocok dengan pola
rentang.

Pada lengan kedua, di mana kita hanya menentukan rentang dalam polanya, kode
yang terkait dengan lengan tersebut tidak memiliki variabel yang berisi nilai
sebenarnya dari field `id`. Nilai field `id` bisa saja 10, 11, atau 12, tetapi
kode yang menyertai pola tersebut tidak mengetahui yang mana nilainya. Kode pola
tidak dapat menggunakan nilai dari field `id`, karena kita belum menyimpan nilai
`id` ke dalam variabel.

Pada lengan terakhir, di mana kita telah menentukan variabel tanpa rentang,
nilai tersebut memang tersedia untuk digunakan dalam kode lengan pada variabel
bernama `id`. Alasannya adalah kita telah menggunakan sintaks bentuk singkat
field struct. Namun, kita belum menerapkan pengujian apa pun pada nilai dalam
field `id` pada lengan ini, seperti yang kita lakukan pada dua lengan pertama:
nilai apa pun akan cocok dengan pola ini.

Menggunakan `@` memungkinkan kita menguji sebuah nilai dan menyimpannya ke
dalam variabel dalam satu pola.

## Ringkasan

Pola di Rust sangat berguna dalam membedakan berbagai jenis data. Ketika
digunakan dalam ekspresi `match`, Rust memastikan pola Anda mencakup setiap
nilai yang mungkin ada, atau program Anda tidak akan terkompilasi. Pola dalam
pernyataan `let` dan parameter fungsi membuat konstruk tersebut lebih berguna,
memungkinkan destrukturisasi nilai menjadi bagian-bagian yang lebih kecil
sekaligus menetapkannya ke variabel. Kita dapat membuat pola sederhana atau
kompleks sesuai kebutuhan kita.

Selanjutnya, untuk bab kedua terakhir dari buku ini, kita akan melihat beberapa
aspek lanjutan dari berbagai fitur Rust.
