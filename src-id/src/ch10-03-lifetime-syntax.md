## Memvalidasi Reference dengan Lifetime

Lifetime adalah jenis generik lain yang sebenarnya sudah kita gunakan.
Alih-alih memastikan suatu tipe memiliki perilaku yang kita inginkan, lifetime
memastikan bahwa reference tetap valid selama yang kita butuhkan.

Satu detail yang tidak kita bahas di bagian [“Reference dan
Borrowing”][references-and-borrowing]<!-- ignore --> pada Bab 4 adalah bahwa
setiap reference di Rust memiliki _lifetime_, yaitu cakupan di mana reference
tersebut valid. Sebagian besar waktu, lifetime bersifat implisit dan disimpulkan
(_inferred_), sama seperti sebagian besar waktu, tipe disimpulkan. Kita hanya
wajib menganotasi tipe ketika beberapa tipe dimungkinkan. Dengan cara yang sama,
kita harus menganotasi lifetime ketika lifetime dari beberapa reference dapat
berhubungan dalam beberapa cara yang berbeda. Rust mengharuskan kita menganotasi
hubungan tersebut menggunakan parameter lifetime generik untuk memastikan
reference aktual yang digunakan saat runtime pasti akan valid.

Menganotasi lifetime bahkan bukan merupakan konsep yang dimiliki sebagian besar
bahasa pemrograman lain, sehingga hal ini mungkin akan terasa asing. Meskipun
kita tidak akan membahas lifetime secara keseluruhan di bab ini, kita akan
mendiskusikan cara-cara umum Anda mungkin menjumpai sintaks lifetime agar Anda
dapat merasa nyaman dengan konsepnya.

### Mencegah Dangling Reference dengan Lifetime

Tujuan utama lifetime adalah mencegah _dangling reference_ (reference
menggantung), yang menyebabkan program merujuk ke data selain data yang
dimaksudkan untuk dirujuk. Perhatikan program pada Daftar 10-16, yang memiliki
cakupan luar dan cakupan dalam.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

<span class="caption">Daftar 10-16: Upaya menggunakan reference yang nilainya
telah keluar dari cakupan</span>

> Catatan: Contoh di Daftar 10-16, 10-17, dan 10-23 mendeklarasikan variabel
> tanpa memberinya nilai awal, sehingga nama variabel ada di cakupan luar.
> Sekilas, ini mungkin tampak bertentangan dengan Rust yang tidak memiliki nilai
> null. Namun, jika kita mencoba menggunakan variabel sebelum memberinya nilai,
> kita akan mendapatkan kesalahan waktu kompilasi, yang menunjukkan bahwa Rust
> memang tidak mengizinkan nilai null.

Cakupan luar mendeklarasikan variabel bernama `r` tanpa nilai awal, dan cakupan
dalam mendeklarasikan variabel bernama `x` dengan nilai awal 5. Di dalam cakupan
dalam, kita mencoba menetapkan nilai `r` sebagai reference ke `x`. Kemudian
cakupan dalam berakhir, dan kita mencoba mencetak nilai di `r`. Kode ini tidak
akan dikompilasi karena nilai yang dirujuk oleh `r` telah keluar dari cakupan
sebelum kita mencoba menggunakannya. Berikut adalah pesan kesalahannya:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

Variabel `x` tidak “hidup cukup lama” (_live long enough_). Alasannya adalah `x`
akan keluar dari cakupan saat cakupan dalam berakhir di baris 7. Namun `r` masih
valid untuk cakupan luar; karena cakupannya lebih besar, kita katakan bahwa ia
“hidup lebih lama.” Jika Rust mengizinkan kode ini bekerja, `r` akan merujuk ke
memori yang telah didealokasi ketika `x` keluar dari cakupan, dan apa pun yang
kita coba lakukan dengan `r` tidak akan berfungsi dengan benar. Jadi bagaimana
Rust menentukan bahwa kode ini tidak valid? Ia menggunakan borrow checker.

### Borrow Checker

Kompiler Rust memiliki _borrow checker_ yang membandingkan cakupan untuk
menentukan apakah semua peminjaman (_borrow_) valid. Daftar 10-17 menunjukkan
kode yang sama seperti Daftar 10-16 tetapi dengan anotasi yang memperlihatkan
lifetime dari variabel-variabel tersebut.

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

<span class="caption">Daftar 10-17: Anotasi lifetime dari `r` dan `x`, yang
masing-masing diberi nama `'a` dan `'b`</span>

Di sini, kita telah menganotasi lifetime `r` dengan `'a` dan lifetime `x` dengan
`'b`. Seperti yang dapat Anda lihat, blok `'b` bagian dalam jauh lebih kecil
daripada blok lifetime `'a` bagian luar. Pada waktu kompilasi, Rust membandingkan
ukuran kedua lifetime tersebut dan melihat bahwa `r` memiliki lifetime `'a`
tetapi merujuk ke memori dengan lifetime `'b`. Program ditolak karena `'b`
lebih pendek dari `'a`: subjek dari reference tidak hidup selama reference itu
sendiri.

Daftar 10-18 memperbaiki kode tersebut sehingga tidak memiliki dangling
reference dan dikompilasi tanpa kesalahan apa pun.

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

<span class="caption">Daftar 10-18: Reference yang valid karena datanya memiliki
lifetime yang lebih panjang daripada reference tersebut</span>

Di sini, `x` memiliki lifetime `'b`, yang dalam kasus ini lebih besar daripada
`'a`. Artinya `r` dapat merujuk ke `x` karena Rust tahu bahwa reference di `r`
akan selalu valid selama `x` valid.

Sekarang setelah Anda mengetahui di mana letak lifetime dari reference dan
bagaimana Rust menganalisis lifetime untuk memastikan reference akan selalu
valid, mari kita eksplorasi lifetime generik dari parameter dan nilai kembalian
dalam konteks fungsi.

### Lifetime Generik dalam Fungsi

Kita akan menulis fungsi yang mengembalikan yang lebih panjang dari dua string
slice. Fungsi ini akan menerima dua string slice dan mengembalikan satu string
slice. Setelah kita mengimplementasikan fungsi `longest`, kode pada Daftar 10-19
seharusnya mencetak `The longest string is abcd`.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

<span class="caption">Daftar 10-19: Fungsi `main` yang memanggil fungsi `longest`
untuk mencari yang lebih panjang dari dua string slice</span>

Perhatikan bahwa kita ingin fungsi tersebut menerima string slice, yang
merupakan reference, alih-alih string, karena kita tidak ingin fungsi `longest`
mengambil ownership atas parameternya. Lihat bagian [“String Slice sebagai
Parameter”][string-slices-as-parameters]<!-- ignore --> di Bab 4 untuk diskusi
lebih lanjut mengenai alasan mengapa parameter yang kita gunakan di Daftar 10-19
adalah parameter yang kita inginkan.

Jika kita mencoba mengimplementasikan fungsi `longest` seperti yang ditunjukkan
pada Daftar 10-20, kode tersebut tidak akan dikompilasi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

<span class="caption">Daftar 10-20: Implementasi fungsi `longest` yang
mengembalikan yang lebih panjang dari dua string slice tetapi belum dapat
dikompilasi</span>

Sebagai gantinya, kita mendapatkan kesalahan berikut yang membahas tentang
lifetime:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

Teks bantuan tersebut mengungkapkan bahwa tipe kembalian memerlukan parameter
lifetime generik padanya karena Rust tidak dapat mengetahui apakah reference
yang dikembalikan merujuk ke `x` atau `y`. Sebenarnya, kita juga tidak tahu,
karena blok `if` di badan fungsi ini mengembalikan reference ke `x` dan blok
`else` mengembalikan reference ke `y`!

Ketika kita mendefinisikan fungsi ini, kita tidak tahu nilai konkret yang akan
diberikan ke fungsi ini, sehingga kita tidak tahu apakah kasus `if` atau kasus
`else` yang akan dieksekusi. Kita juga tidak tahu lifetime konkret dari
reference yang akan diberikan, sehingga kita tidak dapat melihat cakupannya
seperti yang kita lakukan di Daftar 10-17 dan 10-18 untuk menentukan apakah
reference yang kita kembalikan akan selalu valid. Borrow checker juga tidak
dapat menentukannya, karena ia tidak tahu bagaimana lifetime `x` dan `y`
berhubungan dengan lifetime nilai kembalian. Untuk memperbaiki kesalahan ini,
kita akan menambahkan parameter lifetime generik yang mendefinisikan hubungan
antara reference-reference tersebut sehingga borrow checker dapat melakukan
analisisnya.

### Sintaks Anotasi Lifetime

Anotasi lifetime tidak mengubah berapa lama salah satu reference hidup.
Sebaliknya, anotasi tersebut menggambarkan hubungan antara lifetime beberapa
reference satu sama lain tanpa memengaruhi lifetime itu sendiri. Sama seperti
fungsi dapat menerima tipe apa pun ketika signature-nya menentukan parameter
tipe generik, fungsi dapat menerima reference dengan lifetime berapa pun dengan
menentukan parameter lifetime generik.

Anotasi lifetime memiliki sintaks yang sedikit tidak biasa: nama parameter
lifetime harus diawali dengan tanda petik tunggal (`'`) dan biasanya semuanya
huruf kecil serta sangat pendek, seperti tipe generik. Kebanyakan orang
menggunakan nama `'a` untuk anotasi lifetime pertama. Kita menempatkan anotasi
parameter lifetime setelah `&` dari sebuah reference, menggunakan spasi untuk
memisahkan anotasi dari tipe reference tersebut.

Berikut adalah beberapa contohnya: sebuah reference ke `i32` tanpa parameter
lifetime, sebuah reference ke `i32` yang memiliki parameter lifetime bernama
`'a`, dan sebuah reference mutable ke `i32` yang juga memiliki lifetime `'a`.

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

Satu anotasi lifetime saja tidak memiliki banyak arti, karena anotasi tersebut
dimaksudkan untuk memberi tahu Rust bagaimana parameter lifetime generik dari
beberapa reference berhubungan satu sama lain. Mari kita periksa bagaimana
anotasi lifetime berhubungan satu sama lain dalam konteks fungsi `longest`.

### Anotasi Lifetime dalam Signature Fungsi

Untuk menggunakan anotasi lifetime dalam signature fungsi, kita perlu
mendeklarasikan parameter _lifetime_ generik di dalam tanda kurung siku di
antara nama fungsi dan daftar parameter, sama seperti yang kita lakukan pada
parameter _tipe_ generik.

Kita ingin signature tersebut mengekspresikan batasan berikut: reference yang
dikembalikan akan valid selama kedua parameternya valid. Ini adalah hubungan
antara lifetime parameter dan nilai kembalian. Kita akan menamai lifetime itu
`'a` lalu menambahkannya ke setiap reference, seperti yang ditunjukkan pada
Daftar 10-21.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

<span class="caption">Daftar 10-21: Definisi fungsi `longest` yang menentukan
bahwa semua reference dalam signature harus memiliki lifetime `'a` yang
sama</span>

Kode ini seharusnya dapat dikompilasi dan menghasilkan hasil yang kita
inginkan saat kita menggunakannya bersama fungsi `main` di Daftar 10-19.

Signature fungsi sekarang memberi tahu Rust bahwa untuk suatu lifetime `'a`,
fungsi tersebut menerima dua parameter, keduanya berupa string slice yang hidup
setidaknya selama lifetime `'a`. Signature fungsi tersebut juga memberi tahu
Rust bahwa string slice yang dikembalikan dari fungsi akan hidup setidaknya
selama lifetime `'a`. Dalam praktiknya, itu berarti bahwa lifetime dari reference
yang dikembalikan oleh fungsi `longest` sama dengan yang lebih kecil di antara
lifetime nilai-nilai yang dirujuk oleh argumen fungsi. Hubungan-hubungan inilah
yang kita inginkan agar digunakan Rust saat menganalisis kode ini.

Ingat, ketika kita menentukan parameter lifetime dalam signature fungsi ini,
kita tidak mengubah lifetime dari nilai apa pun yang diberikan atau
dikembalikan. Sebaliknya, kita menentukan bahwa borrow checker harus menolak
nilai apa pun yang tidak mematuhi batasan-batasan ini. Perhatikan bahwa fungsi
`longest` tidak perlu tahu persis berapa lama `x` dan `y` akan hidup, hanya
bahwa ada suatu cakupan yang dapat disubstitusikan untuk `'a` yang akan memenuhi
signature ini.

Saat menganotasi lifetime pada fungsi, anotasi diletakkan di signature fungsi,
bukan di badan fungsi. Anotasi lifetime menjadi bagian dari kontrak fungsi,
sama seperti tipe-tipe dalam signature. Memiliki signature fungsi yang memuat
kontrak lifetime berarti analisis yang dilakukan kompiler Rust dapat menjadi
lebih sederhana. Jika ada masalah dengan cara fungsi dianotasi atau cara
pemanggilannya, kesalahan kompiler dapat menunjuk ke bagian kode kita dan
batasannya dengan lebih presisi. Sebaliknya, jika kompiler Rust membuat lebih
banyak inferensi tentang apa hubungan lifetime yang kita maksudkan, kompiler
mungkin hanya dapat menunjuk ke penggunaan kode kita yang berjarak banyak
langkah dari penyebab masalahnya.

Saat kita memberikan reference konkret ke `longest`, lifetime konkret yang
disubstitusikan untuk `'a` adalah bagian dari cakupan `x` yang tumpang tindih
dengan cakupan `y`. Dengan kata lain, lifetime generik `'a` akan mendapatkan
lifetime konkret yang sama dengan yang lebih kecil di antara lifetime `x` dan
`y`. Karena kita telah menganotasi reference yang dikembalikan dengan parameter
lifetime `'a` yang sama, reference yang dikembalikan juga akan valid sepanjang
lifetime yang lebih kecil di antara lifetime `x` dan `y`.

Mari kita lihat bagaimana anotasi lifetime membatasi fungsi `longest` dengan
memberikan reference yang memiliki lifetime konkret berbeda. Daftar 10-22
adalah contoh yang lugas.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

<span class="caption">Daftar 10-22: Menggunakan fungsi `longest` dengan
reference ke nilai `String` yang memiliki lifetime konkret berbeda</span>

Dalam contoh ini, `string1` valid hingga akhir cakupan luar, `string2` valid
hingga akhir cakupan dalam, dan `result` merujuk ke sesuatu yang valid hingga
akhir cakupan dalam. Jalankan kode ini, dan Anda akan melihat bahwa borrow
checker menyetujuinya; kode akan dikompilasi dan mencetak `The longest string is
long string is long`.

Selanjutnya, mari kita coba contoh yang menunjukkan bahwa lifetime dari reference
di `result` harus berupa lifetime yang lebih kecil di antara kedua argumen. Kita
akan memindahkan deklarasi variabel `result` ke luar cakupan dalam, tetapi
membiarkan penetapan nilai ke variabel `result` tetap di dalam cakupan bersama
`string2`. Kemudian kita akan memindahkan `println!` yang menggunakan `result`
ke luar cakupan dalam, setelah cakupan dalam berakhir. Kode pada Daftar 10-23
tidak akan dikompilasi.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

<span class="caption">Daftar 10-23: Mencoba menggunakan `result` setelah
`string2` keluar dari cakupan</span>

Saat kita mencoba mengompilasi kode ini, kita mendapatkan kesalahan ini:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

Kesalahan tersebut menunjukkan bahwa agar `result` valid untuk pernyataan
`println!`, `string2` harus valid hingga akhir cakupan luar. Rust mengetahui
hal ini karena kita menganotasi lifetime dari parameter fungsi dan nilai
kembalian menggunakan parameter lifetime `'a` yang sama.

Sebagai manusia, kita dapat melihat kode ini dan mengetahui bahwa `string1`
lebih panjang daripada `string2` sehingga `result` akan berisi reference ke
`string1`. Karena `string1` belum keluar dari cakupan, reference ke `string1`
akan tetap valid untuk pernyataan `println!`. Namun, kompiler tidak dapat
melihat bahwa reference tersebut valid dalam kasus ini. Kita telah memberi tahu
Rust bahwa lifetime dari reference yang dikembalikan oleh fungsi `longest` sama
dengan yang lebih kecil di antara lifetime reference yang diberikan. Oleh
karena itu, borrow checker melarang kode di Daftar 10-23 karena kemungkinan
memiliki reference yang tidak valid.

Cobalah merancang lebih banyak eksperimen yang memvariasikan nilai dan lifetime
dari reference yang diberikan ke fungsi `longest` serta bagaimana reference
yang dikembalikan digunakan. Buatlah hipotesis mengenai apakah eksperimen Anda
akan lolos dari borrow checker atau tidak sebelum Anda mengompilasi; lalu
periksa apakah dugaan Anda benar!

### Berpikir dalam Kerangka Lifetime

Cara Anda perlu menentukan parameter lifetime bergantung pada apa yang dilakukan
fungsi Anda. Misalnya, jika kita mengubah implementasi fungsi `longest` agar
selalu mengembalikan parameter pertama alih-alih string slice terpanjang, kita
tidak perlu menentukan lifetime pada parameter `y`. Kode berikut akan dapat
dikompilasi:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

Kita telah menentukan parameter lifetime `'a` untuk parameter `x` dan tipe
kembalian, tetapi tidak untuk parameter `y`, karena lifetime `y` tidak memiliki
hubungan apa pun dengan lifetime `x` atau nilai kembalian.

Saat mengembalikan reference dari suatu fungsi, parameter lifetime untuk tipe
kembalian harus cocok dengan parameter lifetime untuk salah satu parameter. Jika
reference yang dikembalikan _tidak_ merujuk ke salah satu parameter, ia pasti
merujuk ke nilai yang dibuat di dalam fungsi ini. Namun, ini akan menjadi
dangling reference karena nilai tersebut akan keluar dari cakupan di akhir
fungsi. Perhatikan percobaan implementasi fungsi `longest` berikut ini yang
tidak akan dikompilasi:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

Di sini, meskipun kita telah menentukan parameter lifetime `'a` untuk tipe
kembalian, implementasi ini akan gagal dikompilasi karena lifetime nilai
kembalian sama sekali tidak berhubungan dengan lifetime parameter. Berikut
adalah pesan kesalahan yang kita dapatkan:

```console
{{#include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

Masalahnya adalah `result` keluar dari cakupan dan dibersihkan di akhir fungsi
`longest`. Kita juga mencoba mengembalikan reference ke `result` dari fungsi
tersebut. Tidak ada cara kita dapat menentukan parameter lifetime yang akan
mengubah dangling reference tersebut, dan Rust tidak akan membiarkan kita
membuat dangling reference. Dalam kasus ini, perbaikan terbaik adalah
mengembalikan tipe data yang dimiliki (_owned data type_) alih-alih reference
sehingga fungsi pemanggil bertanggung jawab untuk membersihkan nilai tersebut.

Pada akhirnya, sintaks lifetime adalah tentang menghubungkan lifetime dari
berbagai parameter dan nilai kembalian fungsi. Setelah terhubung, Rust memiliki
cukup informasi untuk mengizinkan operasi yang aman terhadap memori dan melarang
operasi yang akan membuat dangling pointer atau melanggar keamanan memori.

### Anotasi Lifetime dalam Definisi Struct

Sejauh ini, semua struct yang kita definisikan menyimpan tipe yang dimiliki
(_owned types_). Kita dapat mendefinisikan struct untuk menyimpan reference,
tetapi dalam kasus tersebut kita perlu menambahkan anotasi lifetime pada setiap
reference di dalam definisi struct. Daftar 10-24 memiliki struct bernama
`ImportantExcerpt` yang menyimpan string slice.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

<span class="caption">Daftar 10-24: Struct yang menyimpan reference, sehingga
memerlukan anotasi lifetime</span>

Struct ini memiliki satu field `part` yang menyimpan string slice, yang
merupakan sebuah reference. Seperti pada tipe data generik, kita mendeklarasikan
nama parameter lifetime generik di dalam tanda kurung siku setelah nama struct
agar kita dapat menggunakan parameter lifetime tersebut di dalam badan definisi
struct. Anotasi ini berarti sebuah instance `ImportantExcerpt` tidak dapat
hidup lebih lama daripada reference yang disimpannya di dalam field `part`.

Fungsi `main` di sini membuat instance struct `ImportantExcerpt` yang menyimpan
reference ke kalimat pertama dari `String` yang dimiliki oleh variabel `novel`.
Data di `novel` sudah ada sebelum instance `ImportantExcerpt` dibuat. Selain
itu, `novel` tidak keluar dari cakupan sampai setelah `ImportantExcerpt` keluar
dari cakupan, sehingga reference di dalam instance `ImportantExcerpt` tersebut
valid.

### Elisi Lifetime

Anda telah mempelajari bahwa setiap reference memiliki lifetime dan bahwa Anda
perlu menentukan parameter lifetime untuk fungsi atau struct yang menggunakan
reference. Namun, di Bab 4 kita memiliki fungsi pada Daftar 4-9, yang
ditampilkan lagi pada Daftar 10-25, yang dikompilasi tanpa anotasi lifetime.

<span class="filename">Nama file: src/lib.rs</span>

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

<span class="caption">Daftar 10-25: Fungsi yang kita definisikan di Daftar 4-9
yang dikompilasi tanpa anotasi lifetime, meskipun parameter dan tipe
kembaliannya adalah reference</span>

Alasan fungsi ini dapat dikompilasi tanpa anotasi lifetime bersifat historis:
pada versi awal Rust (pra-1.0), kode ini tidak akan dikompilasi karena setiap
reference memerlukan lifetime eksplisit. Pada waktu itu, signature fungsi
tersebut pasti ditulis seperti ini:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Setelah menulis banyak kode Rust, tim Rust menemukan bahwa programmer Rust
menuliskan anotasi lifetime yang sama berulang kali dalam situasi tertentu.
Situasi-situasi ini dapat diprediksi dan mengikuti beberapa pola deterministik.
Para pengembang memprogram pola-pola ini ke dalam kode kompiler sehingga borrow
checker dapat menyimpulkan lifetime dalam situasi tersebut dan tidak memerlukan
anotasi eksplisit.

Penggalan sejarah Rust ini relevan karena ada kemungkinan lebih banyak pola
deterministik akan muncul dan ditambahkan ke kompiler. Di masa mendatang,
bahkan mungkin lebih sedikit lagi anotasi lifetime yang diperlukan.

Pola-pola yang diprogram ke dalam analisis reference Rust disebut _aturan elisi
lifetime_ (_lifetime elision rules_). Ini bukan aturan untuk diikuti oleh
programmer; ini adalah sekumpulan kasus tertentu yang akan dipertimbangkan oleh
kompiler, dan jika kode Anda sesuai dengan kasus-kasus ini, Anda tidak perlu
menulis lifetime secara eksplisit.

Aturan elisi tidak menyediakan inferensi penuh. Jika Rust secara deterministik
menerapkan aturan-aturan tersebut tetapi masih ada ambiguitas mengenai lifetime
apa yang dimiliki reference tersebut, kompiler tidak akan menebak apa
seharusnya lifetime dari reference yang tersisa. Alih-alih menebak, kompiler
akan memberi Anda kesalahan yang dapat Anda selesaikan dengan menambahkan
anotasi lifetime.

Lifetime pada parameter fungsi atau method disebut _lifetime input_, dan
lifetime pada nilai kembalian disebut _lifetime output_.

Kompiler menggunakan tiga aturan untuk mencari tahu lifetime dari reference
ketika tidak ada anotasi eksplisit. Aturan pertama berlaku untuk lifetime
input, sedangkan aturan kedua dan ketiga berlaku untuk lifetime output. Jika
kompiler mencapai akhir dari ketiga aturan dan masih ada reference yang
lifetime-nya tidak dapat diketahui, kompiler akan berhenti dengan kesalahan.
Aturan-aturan ini berlaku untuk definisi `fn` maupun blok `impl`.

Aturan pertama adalah kompiler menetapkan satu parameter lifetime ke setiap
parameter yang berupa reference. Dengan kata lain, fungsi dengan satu parameter
mendapatkan satu parameter lifetime: `fn foo<'a>(x: &'a i32)`; fungsi dengan
dua parameter mendapatkan dua parameter lifetime terpisah: `fn foo<'a, 'b>(x:
&'a i32, y: &'b i32)`; dan seterusnya.

Aturan kedua adalah, jika hanya ada tepat satu parameter lifetime input,
lifetime tersebut ditetapkan ke semua parameter lifetime output: `fn foo<'a>(x:
&'a i32) -> &'a i32`.

Aturan ketiga adalah, jika ada beberapa parameter lifetime input, tetapi salah
satunya adalah `&self` atau `&mut self` karena ini adalah sebuah method,
lifetime dari `self` ditetapkan ke semua parameter lifetime output. Aturan
ketiga ini membuat method jauh lebih enak dibaca dan ditulis karena lebih
sedikit simbol yang diperlukan.

Mari kita berpura-pura menjadi kompiler. Kita akan menerapkan aturan-aturan ini
untuk mencari tahu lifetime dari reference dalam signature fungsi `first_word`
di Daftar 10-25. Signature dimulai tanpa lifetime apa pun yang dikaitkan
dengan reference:

```rust,ignore
fn first_word(s: &str) -> &str {
```

Kemudian kompiler menerapkan aturan pertama, yang menentukan bahwa setiap
parameter mendapatkan lifetime-nya sendiri. Kita akan menyebutnya `'a` seperti
biasa, sehingga sekarang signature-nya menjadi seperti ini:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

Aturan kedua berlaku karena hanya ada tepat satu lifetime input. Aturan kedua
menentukan bahwa lifetime dari satu-satunya parameter input tersebut ditetapkan
ke lifetime output, sehingga signature-nya sekarang menjadi seperti ini:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Sekarang semua reference dalam signature fungsi ini memiliki lifetime, dan
kompiler dapat melanjutkan analisisnya tanpa mengharuskan programmer menganotasi
lifetime dalam signature fungsi ini.

Mari kita lihat contoh lain, kali ini menggunakan fungsi `longest` yang tidak
memiliki parameter lifetime ketika kita mulai mengerjakannya di Daftar 10-20:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

Mari kita terapkan aturan pertama: setiap parameter mendapatkan lifetime-nya
sendiri. Kali ini kita memiliki dua parameter alih-alih satu, sehingga kita
memiliki dua lifetime:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

Anda dapat melihat bahwa aturan kedua tidak berlaku karena ada lebih dari satu
lifetime input. Aturan ketiga juga tidak berlaku, karena `longest` adalah
sebuah fungsi dan bukan method, sehingga tidak ada parameternya yang berupa
`self`. Setelah melewati ketiga aturan tersebut, kita tetap belum mengetahui
apa lifetime tipe kembaliannya. Inilah sebabnya kita mendapatkan kesalahan saat
mencoba mengompilasi kode di Daftar 10-20: kompiler telah memproses aturan elisi
lifetime tetapi tetap tidak dapat mengetahui semua lifetime dari reference
dalam signature tersebut.

Karena aturan ketiga benar-benar hanya berlaku dalam signature method, kita akan
melihat lifetime dalam konteks tersebut berikutnya untuk mengetahui mengapa
aturan ketiga berarti kita tidak perlu terlalu sering menganotasi lifetime
dalam signature method.

### Anotasi Lifetime dalam Definisi Method

Saat kita mengimplementasikan method pada struct dengan lifetime, kita
menggunakan sintaks yang sama seperti parameter tipe generik yang ditunjukkan
pada Daftar 10-11. Di mana kita mendeklarasikan dan menggunakan parameter
lifetime bergantung pada apakah mereka terkait dengan field struct atau dengan
parameter dan nilai kembalian method.

Nama lifetime untuk field struct selalu perlu dideklarasikan setelah kata kunci
`impl` dan kemudian digunakan setelah nama struct, karena lifetime tersebut
merupakan bagian dari tipe struct.

Dalam signature method di dalam blok `impl`, reference mungkin terikat pada
lifetime dari reference di dalam field struct, atau mungkin berdiri sendiri.
Selain itu, aturan elisi lifetime sering kali membuat anotasi lifetime tidak
diperlukan dalam signature method. Mari kita lihat beberapa contoh menggunakan
struct bernama `ImportantExcerpt` yang kita definisikan di Daftar 10-24.

Pertama, kita akan menggunakan method bernama `level` yang satu-satunya
parameternya adalah reference ke `self` dan nilai kembaliannya adalah `i32`,
yang bukan merupakan reference ke apa pun:

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

Deklarasi parameter lifetime setelah `impl` dan penggunaannya setelah nama tipe
diwajibkan, tetapi kita tidak diwajibkan untuk menganotasi lifetime dari
reference ke `self` karena aturan elisi pertama.

Berikut adalah contoh di mana aturan elisi lifetime ketiga berlaku:

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

Ada dua lifetime input, sehingga Rust menerapkan aturan elisi lifetime pertama
dan memberi `&self` serta `announcement` lifetime-nya masing-masing. Lalu,
karena salah satu parameternya adalah `&self`, tipe kembalian mendapatkan
lifetime dari `&self`, dan semua lifetime telah diperhitungkan.

### Lifetime Static

Satu lifetime khusus yang perlu kita bahas adalah `'static`, yang menandakan
bahwa reference yang bersangkutan _dapat_ hidup selama seluruh durasi program.
Semua string literal memiliki lifetime `'static`, yang dapat kita anotasi
sebagai berikut:

```rust
let s: &'static str = "I have a static lifetime.";
```

Teks dari string ini disimpan langsung di dalam biner program, yang selalu
tersedia. Oleh karena itu, lifetime dari semua string literal adalah `'static`.

Anda mungkin melihat saran untuk menggunakan lifetime `'static` dalam pesan
kesalahan. Namun sebelum menentukan `'static` sebagai lifetime untuk suatu
reference, pikirkan apakah reference yang Anda miliki benar-benar hidup selama
keseluruhan waktu hidup program Anda atau tidak, dan apakah Anda menginginkannya
demikian. Sebagian besar waktu, pesan kesalahan yang menyarankan lifetime
`'static` berasal dari upaya membuat dangling reference atau ketidakcocokan
lifetime yang tersedia. Dalam kasus seperti itu, solusinya adalah memperbaiki
masalah-masalah tersebut, bukan menentukan lifetime `'static`.

## Parameter Tipe Generik, Trait Bound, dan Lifetime secara Bersamaan

Mari kita lihat secara singkat sintaks untuk menentukan parameter tipe generik,
trait bound, dan lifetime sekaligus dalam satu fungsi!

```rust
{{#rustdoc_include ../../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

Ini adalah fungsi `longest` dari Daftar 10-21 yang mengembalikan yang lebih
panjang dari dua string slice. Namun sekarang fungsi ini memiliki parameter
tambahan bernama `ann` bertipe generik `T`, yang dapat diisi oleh tipe apa pun
yang mengimplementasikan trait `Display` sebagaimana ditentukan oleh klausa
`where`. Parameter tambahan ini akan dicetak menggunakan `{}`, yang merupakan
alasan mengapa trait bound `Display` diperlukan. Karena lifetime adalah salah
satu jenis generik, deklarasi parameter lifetime `'a` dan parameter tipe generik
`T` berada dalam daftar yang sama di dalam tanda kurung siku setelah nama
fungsi.

## Ringkasan

Kita telah membahas banyak hal dalam bab ini! Sekarang setelah Anda mengetahui
tentang parameter tipe generik, trait dan trait bound, serta parameter lifetime
generik, Anda siap menulis kode tanpa pengulangan yang berfungsi dalam banyak
situasi berbeda. Parameter tipe generik memungkinkan Anda menerapkan kode pada
tipe yang berbeda. Trait dan trait bound memastikan bahwa meskipun tipenya
generik, tipe tersebut akan memiliki perilaku yang dibutuhkan kode. Anda telah
mempelajari cara menggunakan anotasi lifetime untuk memastikan kode yang
fleksibel ini tidak memiliki dangling reference. Dan semua analisis ini terjadi
pada waktu kompilasi, sehingga tidak memengaruhi performa saat runtime!

Percaya atau tidak, masih banyak lagi yang bisa dipelajari tentang topik yang
kita bahas di bab ini: Bab 17 membahas objek trait (_trait object_), yang
merupakan cara lain untuk menggunakan trait. Ada juga skenario yang lebih
kompleks terkait anotasi lifetime yang hanya akan Anda perlukan dalam skenario
tingkat lanjut; untuk itu, Anda sebaiknya membaca [Rust Reference][reference].
Namun berikutnya, Anda akan belajar cara menulis tes di Rust agar Anda dapat
memastikan kode Anda berfungsi sebagaimana mestinya.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#reference-dan-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slice-sebagai-parameter
[reference]: ../reference/index.html
