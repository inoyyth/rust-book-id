<!-- Old heading. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>

## Closure: Fungsi Anonim yang Menangkap Lingkungannya

Closure di Rust adalah fungsi anonim yang dapat Anda simpan dalam sebuah
variabel atau teruskan sebagai argumen ke fungsi lain. Anda dapat membuat
closure di satu tempat lalu memanggil closure tersebut di tempat lain untuk
mengevaluasinya dalam konteks yang berbeda. Tidak seperti fungsi biasa, closure
dapat menangkap nilai dari cakupan tempat mereka didefinisikan. Kami akan
mendemonstrasikan bagaimana fitur closure ini memungkinkan penggunaan ulang
kode (*code reuse*) dan penyesuaian perilaku (*behavior customization*).

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>

### Menangkap Lingkungan dengan Closure

Pertama-tama, kita akan melihat bagaimana kita dapat menggunakan closure untuk
menangkap nilai dari lingkungan tempat closure tersebut didefinisikan agar
dapat digunakan nanti. Berikut skenarionya: Sesekali, perusahaan kaos kami
memberikan kaos eksklusif edisi terbatas kepada seseorang di milis kami sebagai
promosi. Orang-orang di milis dapat secara opsional menambahkan warna favorit
mereka ke profil mereka. Jika orang yang terpilih untuk mendapatkan kaos gratis
sudah mengatur warna favoritnya, mereka mendapatkan kaos berwarna tersebut.
Jika orang tersebut belum menentukan warna favoritnya, mereka mendapatkan
warna apa pun yang saat ini stoknya paling banyak dimiliki perusahaan.

Ada banyak cara untuk mengimplementasikan hal ini. Untuk contoh ini, kita akan
menggunakan enum bernama `ShirtColor` yang memiliki varian `Red` dan `Blue`
(membatasi jumlah warna yang tersedia demi kesederhanaan). Kita merepresentasikan
inventaris perusahaan dengan struct `Inventory` yang memiliki field bernama
`shirts` berisi `Vec<ShirtColor>` yang merepresentasikan warna kaos yang saat
ini tersedia di stok. Method `giveaway` yang didefinisikan pada `Inventory`
menerima preferensi warna kaos opsional dari pemenang kaos gratis, dan
mengembalikan warna kaos yang akan didapatkan orang tersebut. Pengaturan ini
ditunjukkan pada Daftar 13-1:

<span class="filename">Nama file: src/main.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

<span class="caption">Daftar 13-1: Situasi giveaway perusahaan kaos</span>

`store` yang didefinisikan dalam `main` memiliki dua kaos biru dan satu kaos
merah yang tersisa untuk dibagikan dalam promosi edisi terbatas ini. Kita
memanggil method `giveaway` untuk seorang pengguna dengan preferensi kaos merah
dan seorang pengguna tanpa preferensi apa pun.

Sekali lagi, kode ini dapat diimplementasikan dengan banyak cara, dan di sini,
untuk berfokus pada closure, kita tetap menggunakan konsep-konsep yang sudah
Anda pelajari kecuali pada isi method `giveaway` yang menggunakan closure. Di
dalam method `giveaway`, kita mendapatkan preferensi pengguna sebagai parameter
bertipe `Option<ShirtColor>` dan memanggil method `unwrap_or_else` pada
`user_preference`. Method [`unwrap_or_else` pada `Option<T>`][unwrap-or-else]<!-- ignore -->
didefinisikan oleh pustaka standar. Method ini menerima satu argumen: sebuah
closure tanpa argumen apa pun yang mengembalikan nilai `T` (tipe yang sama yang
disimpan dalam varian `Some` dari `Option<T>`, dalam hal ini `ShirtColor`).
Jika `Option<T>` adalah varian `Some`, `unwrap_or_else` mengembalikan nilai
dari dalam `Some`. Jika `Option<T>` adalah varian `None`, `unwrap_or_else`
memanggil closure tersebut dan mengembalikan nilai yang dikembalikan oleh
closure.

Kita menentukan ekspresi closure `|| self.most_stocked()` sebagai argumen untuk
`unwrap_or_else`. Ini adalah closure yang tidak menerima parameter apa pun
(jika closure memiliki parameter, parameter tersebut akan muncul di antara dua
garis vertikal). Isi dari closure memanggil `self.most_stocked()`. Kita
mendefinisikan closure di sini, dan implementasi `unwrap_or_else` akan
mengevaluasi closure tersebut nanti jika hasilnya diperlukan.

Menjalankan kode ini akan mencetak:

```console
{{#include ../../listings/ch13-functional-features/listing-13-01/output.txt}}
```

Satu aspek menarik di sini adalah kita telah meneruskan sebuah closure yang
memanggil `self.most_stocked()` pada instans `Inventory` saat ini. Pustaka
standar tidak perlu mengetahui apa pun tentang tipe `Inventory` atau
`ShirtColor` yang kita definisikan, atau logika yang ingin kita gunakan dalam
skenario ini. Closure tersebut menangkap reference yang tidak dapat diubah
(_immutable reference_) ke instans `self` `Inventory` dan meneruskannya
bersama kode yang kita tentukan ke method `unwrap_or_else`. Sebaliknya, fungsi
biasa tidak dapat menangkap lingkungannya dengan cara seperti ini.

### Inferensi dan Anotasi Tipe Closure

Masih ada perbedaan lain antara fungsi dan closure. Closure biasanya tidak
mengharuskan Anda untuk menganotasi tipe parameter atau tipe nilai kembaliannya
seperti yang dilakukan fungsi `fn`. Anotasi tipe diperlukan pada fungsi karena
tipe-tipe tersebut merupakan bagian dari antarmuka eksplisit yang diekspos ke
pengguna Anda. Mendefinisikan antarmuka ini secara kaku penting untuk
memastikan bahwa semua pihak sepakat mengenai tipe nilai apa yang digunakan dan
dikembalikan oleh suatu fungsi. Sebaliknya, closure tidak digunakan dalam
antarmuka yang diekspos seperti ini: closure disimpan dalam variabel dan
digunakan tanpa menamainya serta tanpa mengeksposnya ke pengguna library kita.

Closure biasanya singkat dan hanya relevan dalam konteks yang sempit alih-alih
dalam skenario sembarang. Dalam konteks yang terbatas ini, kompiler dapat
menyimpulkan (_infer_) tipe parameter dan tipe kembaliannya, mirip dengan cara
kompiler menyimpulkan tipe sebagian besar variabel (ada kasus-kasus langka di
mana kompiler juga membutuhkan anotasi tipe closure).

Seperti halnya variabel, kita dapat menambahkan anotasi tipe jika kita ingin
meningkatkan kejelasan dan keterusterangan dengan konsekuensi penulisan yang
lebih panjang daripada yang sebenarnya diperlukan. Memberikan anotasi tipe
untuk sebuah closure akan terlihat seperti definisi yang ditunjukkan pada Daftar
13-2. Pada contoh ini, kita mendefinisikan sebuah closure dan menyimpannya
dalam sebuah variabel, alih-alih mendefinisikan closure langsung di tempat kita
meneruskannya sebagai argumen seperti yang kita lakukan di Daftar 13-1.

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

<span class="caption">Daftar 13-2: Menambahkan anotasi tipe opsional untuk
parameter dan nilai kembalian pada closure</span>

Dengan anotasi tipe yang ditambahkan, sintaks closure terlihat lebih mirip
dengan sintaks fungsi. Di sini kita mendefinisikan sebuah fungsi yang
menambahkan 1 ke parameternya dan sebuah closure yang memiliki perilaku yang
sama, sebagai perbandingan. Kami telah menambahkan beberapa spasi untuk
menyejajarkan bagian-bagian yang relevan. Ini mengilustrasikan bagaimana
sintaks closure mirip dengan sintaks fungsi kecuali pada penggunaan garis
vertikal (_pipe_) dan seberapa banyak sintaks yang bersifat opsional:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

Baris pertama menunjukkan definisi fungsi, dan baris kedua menunjukkan definisi
closure yang dianotasi sepenuhnya. Pada baris ketiga, kita menghapus anotasi
tipe dari definisi closure. Pada baris keempat, kita menghapus tanda kurung
kurawal, yang bersifat opsional karena isi closure hanya memiliki satu
ekspresi. Semuanya adalah definisi yang valid dan akan menghasilkan perilaku
yang sama saat dipanggil. Baris `add_one_v3` dan `add_one_v4` mengharuskan
closure tersebut dievaluasi agar dapat dikompilasi karena tipenya akan
disimpulkan dari penggunaannya. Ini mirip dengan `let v = Vec::new();` yang
membutuhkan anotasi tipe atau nilai dari suatu tipe yang dimasukkan ke dalam
`Vec` agar Rust dapat menyimpulkan tipenya.

Untuk definisi closure, kompiler akan menyimpulkan satu tipe konkret untuk
masing-masing parameternya dan untuk nilai kembaliannya. Misalnya, Daftar 13-3
menunjukkan definisi closure singkat yang hanya mengembalikan nilai yang
diterimanya sebagai parameter. Closure ini tidak terlalu berguna kecuali untuk
tujuan contoh ini. Perhatikan bahwa kita belum menambahkan anotasi tipe apa
pun pada definisi tersebut. Karena tidak ada anotasi tipe, kita dapat memanggil
closure dengan tipe apa pun, yang di sini telah kita lakukan dengan `String`
untuk pertama kalinya. Jika kita kemudian mencoba memanggil `example_closure`
dengan sebuah integer, kita akan mendapatkan kesalahan.

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

<span class="caption">Daftar 13-3: Mencoba memanggil closure yang tipenya
disimpulkan dengan dua tipe yang berbeda</span>

Kompiler memberi kita kesalahan ini:

```console
{{#include ../../listings/ch13-functional-features/listing-13-03/output.txt}}
```

Saat pertama kali kita memanggil `example_closure` dengan nilai `String`,
kompiler menyimpulkan bahwa tipe `x` dan tipe kembalian closure adalah `String`.
Tipe-tipe tersebut kemudian dikunci ke dalam closure di `example_closure`, dan
kita mendapatkan kesalahan tipe ketika berikutnya mencoba menggunakan tipe yang
berbeda dengan closure yang sama.

### Menangkap Reference atau Memindahkan Ownership

Closure dapat menangkap nilai dari lingkungannya dengan tiga cara, yang secara
langsung memetakan tiga cara sebuah fungsi dapat menerima parameter: meminjam
secara tidak dapat diubah (*borrowing immutably*), meminjam secara dapat diubah
(*borrowing mutably*), dan mengambil ownership. Closure akan memutuskan mana
dari ketiga cara ini yang akan digunakan berdasarkan apa yang dilakukan oleh isi
fungsi terhadap nilai-nilai yang ditangkap tersebut.

Pada Daftar 13-4, kita mendefinisikan sebuah closure yang menangkap reference
yang tidak dapat diubah (_immutable reference_) ke vector bernama `list` karena
closure tersebut hanya membutuhkan reference yang tidak dapat diubah untuk
mencetak nilainya:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

<span class="caption">Daftar 13-4: Mendefinisikan dan memanggil closure yang
menangkap reference yang tidak dapat diubah</span>

Contoh ini juga mengilustrasikan bahwa sebuah variabel dapat diikatkan ke
definisi closure, dan kita nantinya dapat memanggil closure tersebut dengan
menggunakan nama variabel dan tanda kurung seolah-olah nama variabel tersebut
adalah nama fungsi.

Karena kita dapat memiliki beberapa reference yang tidak dapat diubah ke `list`
pada saat yang bersamaan, `list` masih dapat diakses dari kode sebelum definisi
closure, setelah definisi closure tetapi sebelum closure dipanggil, dan setelah
closure dipanggil. Kode ini dapat dikompilasi, dijalankan, dan mencetak:

```console
{{#include ../../listings/ch13-functional-features/listing-13-04/output.txt}}
```

Berikutnya, pada Daftar 13-5, kita mengubah isi closure sehingga menambahkan
sebuah elemen ke vector `list`. Closure tersebut sekarang menangkap reference
yang dapat diubah (_mutable reference_):

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

<span class="caption">Daftar 13-5: Mendefinisikan dan memanggil closure yang
menangkap reference yang dapat diubah</span>

Kode ini dapat dikompilasi, dijalankan, dan mencetak:

```console
{{#include ../../listings/ch13-functional-features/listing-13-05/output.txt}}
```

Perhatikan bahwa tidak ada lagi `println!` di antara definisi dan pemanggilan
closure `borrows_mutably`: ketika `borrows_mutably` didefinisikan, ia menangkap
reference yang dapat diubah ke `list`. Kita tidak menggunakan closure itu lagi
setelah closure dipanggil, sehingga peminjaman yang dapat diubah (*mutable
borrow*) berakhir. Di antara definisi closure dan pemanggilan closure,
peminjaman yang tidak dapat diubah (*immutable borrow*) untuk mencetak tidak
diizinkan karena tidak ada peminjaman lain yang diizinkan ketika ada peminjaman
yang dapat diubah. Cobalah menambahkan `println!` di sana untuk melihat pesan
kesalahan apa yang Anda dapatkan!

Jika Anda ingin memaksa closure mengambil ownership dari nilai-nilai yang
digunakannya di lingkungan meskipun isi closure sebenarnya tidak membutuhkan
ownership, Anda dapat menggunakan kata kunci `move` sebelum daftar parameter.

Teknik ini paling berguna saat meneruskan closure ke thread baru untuk
memindahkan data sehingga data tersebut dimiliki oleh thread baru. Kita akan
membahas thread dan alasan mengapa Anda ingin menggunakannya secara mendetail di
Bab 16 saat membahas konkurensi, tetapi untuk saat ini, mari kita telusuri
secara singkat pembuatan thread baru menggunakan closure yang membutuhkan kata
kunci `move`. Daftar 13-6 menunjukkan Daftar 13-4 yang dimodifikasi untuk
mencetak vector di thread baru alih-alih di thread utama:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

<span class="caption">Daftar 13-6: Menggunakan `move` untuk memaksa closure
pada thread agar mengambil ownership atas `list`</span>

Kita membuat thread baru, memberikan closure kepada thread tersebut untuk
dijalankan sebagai argumen. Isi closure mencetak isi list. Pada Daftar 13-4,
closure hanya menangkap `list` menggunakan reference yang tidak dapat diubah
karena itulah akses paling minimal ke `list` yang diperlukan untuk mencetaknya.
Pada contoh ini, meskipun isi closure masih hanya memerlukan reference yang
tidak dapat diubah, kita perlu menentukan bahwa `list` harus dipindahkan ke
dalam closure dengan meletakkan kata kunci `move` di awal definisi closure.
Thread baru mungkin selesai sebelum sisa thread utama selesai, atau thread
utama mungkin selesai lebih dulu. Jika thread utama mempertahankan ownership
atas `list` namun berakhir lebih dulu sebelum thread baru selesai dan
menghapus (`drop`) `list`, maka reference yang tidak dapat diubah di dalam
thread baru tersebut tidak lagi valid. Oleh karena itu, kompiler mengharuskan
`list` dipindahkan ke dalam closure yang diberikan ke thread baru agar
reference-nya tetap valid. Cobalah menghapus kata kunci `move` atau menggunakan
`list` di thread utama setelah closure didefinisikan untuk melihat kesalahan
kompiler apa yang Anda dapatkan!

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>

### Memindahkan Nilai yang Ditangkap Keluar dari Closure dan Trait `Fn`

Setelah closure menangkap reference atau menangkap ownership suatu nilai dari
lingkungan tempat closure didefinisikan (yang memengaruhi apa, jika ada, yang
dipindahkan _ke dalam_ closure), kode di dalam isi closure menentukan apa yang
terjadi pada reference atau nilai tersebut ketika closure dievaluasi nanti
(yang memengaruhi apa, jika ada, yang dipindahkan _keluar dari_ closure). Isi
closure dapat melakukan salah satu dari hal-hal berikut: memindahkan nilai yang
ditangkap keluar dari closure, mengubah (_mutate_) nilai yang ditangkap, tidak
memindahkan maupun mengubah nilai tersebut, atau bahkan tidak menangkap apa
pun dari lingkungannya sejak awal.

Cara closure menangkap dan menangani nilai dari lingkungannya memengaruhi trait
mana yang diimplementasikan oleh closure tersebut, dan trait adalah cara fungsi
dan struct menentukan jenis closure apa yang dapat mereka gunakan. Closure akan
secara otomatis mengimplementasikan satu, dua, atau ketiga trait `Fn` ini,
secara aditif, bergantung pada bagaimana isi closure menangani nilai-nilai
tersebut:

1. `FnOnce` berlaku untuk closure yang dapat dipanggil satu kali. Semua closure
   setidaknya mengimplementasikan trait ini, karena semua closure dapat
   dipanggil. Closure yang memindahkan nilai yang ditangkap keluar dari isinya
   hanya akan mengimplementasikan `FnOnce` dan tidak mengimplementasikan trait
   `Fn` lainnya, karena hanya dapat dipanggil satu kali.
2. `FnMut` berlaku untuk closure yang tidak memindahkan nilai yang ditangkap
   keluar dari isinya, tetapi mungkin mengubah (_mutate_) nilai yang ditangkap
   tersebut. Closure ini dapat dipanggil lebih dari satu kali.
3. `Fn` berlaku untuk closure yang tidak memindahkan nilai yang ditangkap
   keluar dari isinya dan tidak mengubah nilai yang ditangkap, serta closure
   yang tidak menangkap apa pun dari lingkungannya. Closure ini dapat dipanggil
   lebih dari satu kali tanpa mengubah lingkungannya, yang penting dalam kasus
   seperti memanggil closure beberapa kali secara bersamaan (*concurrently*).

Mari kita lihat definisi method `unwrap_or_else` pada `Option<T>` yang kita
gunakan pada Daftar 13-1:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

Ingat bahwa `T` adalah tipe generik yang merepresentasikan tipe nilai di dalam
varian `Some` dari `Option`. Tipe `T` tersebut juga merupakan tipe kembalian
dari fungsi `unwrap_or_else`: kode yang memanggil `unwrap_or_else` pada
`Option<String>`, misalnya, akan mendapatkan `String`.

Berikutnya, perhatikan bahwa fungsi `unwrap_or_else` memiliki parameter tipe
generik tambahan `F`. Tipe `F` adalah tipe dari parameter bernama `f`, yang
merupakan closure yang kita berikan saat memanggil `unwrap_or_else`.

Batas trait (*trait bound*) yang ditentukan pada tipe generik `F` adalah
`FnOnce() -> T`, yang berarti `F` harus dapat dipanggil satu kali, tidak
menerima argumen, dan mengembalikan `T`. Penggunaan `FnOnce` dalam batas trait
menyatakan batasan bahwa `unwrap_or_else` hanya akan memanggil `f` paling
banyak satu kali. Di dalam isi `unwrap_or_else`, kita dapat melihat bahwa jika
`Option` adalah `Some`, `f` tidak akan dipanggil. Jika `Option` adalah `None`,
`f` akan dipanggil satu kali. Karena semua closure mengimplementasikan `FnOnce`,
`unwrap_or_else` menerima paling banyak jenis closure dan menjadi sefleksibel
mungkin.

> Catatan: Fungsi biasa juga dapat mengimplementasikan ketiga trait `Fn`
> tersebut. Jika apa yang ingin kita lakukan tidak memerlukan penangkapan nilai
> dari lingkungan, kita dapat menggunakan nama fungsi alih-alih closure di mana
> pun kita membutuhkan sesuatu yang mengimplementasikan salah satu trait `Fn`.
> Misalnya, pada nilai `Option<Vec<T>>`, kita dapat memanggil
> `unwrap_or_else(Vec::new)` untuk mendapatkan vector baru yang kosong jika
> nilainya adalah `None`.

Sekarang mari kita lihat method pustaka standar `sort_by_key` yang didefinisikan
pada slice, untuk melihat perbedaannya dengan `unwrap_or_else` dan mengapa
`sort_by_key` menggunakan `FnMut` alih-alih `FnOnce` untuk batas trait-nya.
Closure menerima satu argumen berupa reference ke item saat ini dalam slice yang
sedang dipertimbangkan, dan mengembalikan nilai bertipe `K` yang dapat
diurutkan. Fungsi ini berguna saat Anda ingin mengurutkan slice berdasarkan
atribut tertentu dari setiap item. Pada Daftar 13-7, kita memiliki daftar
instans `Rectangle` dan kita menggunakan `sort_by_key` untuk mengurutkannya
berdasarkan atribut `width` dari kecil ke besar:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

<span class="caption">Daftar 13-7: Menggunakan `sort_by_key` untuk mengurutkan
persegi panjang berdasarkan lebarnya</span>

Kode ini mencetak:

```console
{{#include ../../listings/ch13-functional-features/listing-13-07/output.txt}}
```

Alasan `sort_by_key` didefinisikan untuk menerima closure `FnMut` adalah karena
ia memanggil closure tersebut berkali-kali: satu kali untuk setiap item dalam
slice. Closure `|r| r.width` tidak menangkap, mengubah, atau memindahkan keluar
apa pun dari lingkungannya, sehingga memenuhi persyaratan batas trait.

Sebaliknya, Daftar 13-8 menunjukkan contoh closure yang hanya mengimplementasikan
trait `FnOnce`, karena ia memindahkan suatu nilai keluar dari lingkungannya.
Kompiler tidak mengizinkan kita menggunakan closure ini dengan `sort_by_key`:

<span class="filename">Nama file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

<span class="caption">Daftar 13-8: Mencoba menggunakan closure `FnOnce` dengan
`sort_by_key`</span>

Ini adalah cara yang dibuat-buat dan berbelit-belit (yang tidak berhasil) untuk
mencoba menghitung berapa kali `sort_by_key` dipanggil saat mengurutkan `list`.
Kode ini mencoba melakukan penghitungan ini dengan memasukkan `value`—sebuah
`String` dari lingkungan closure—ke dalam vector `sort_operations`. Closure
menangkap `value` lalu memindahkan `value` keluar dari closure dengan
mentransfer ownership `value` ke vector `sort_operations`. Closure ini dapat
dipanggil satu kali; mencoba memanggilnya untuk kedua kalinya tidak akan
berhasil karena `value` tidak lagi berada di lingkungan untuk dimasukkan ke
dalam `sort_operations` lagi! Oleh karena itu, closure ini hanya
mengimplementasikan `FnOnce`. Ketika kita mencoba mengompilasi kode ini, kita
mendapatkan kesalahan bahwa `value` tidak dapat dipindahkan keluar dari closure
karena closure harus mengimplementasikan `FnMut`:

```console
{{#include ../../listings/ch13-functional-features/listing-13-08/output.txt}}
```

Kesalahan tersebut menunjuk ke baris dalam isi closure yang memindahkan `value`
keluar dari lingkungan. Untuk memperbaikinya, kita perlu mengubah isi closure
sehingga tidak memindahkan nilai keluar dari lingkungan. Untuk menghitung
berapa kali `sort_by_key` dipanggil, menyimpan penghitung di lingkungan dan
menambah nilainya di dalam isi closure adalah cara yang lebih langsung untuk
menghitungnya. Closure pada Daftar 13-9 bekerja dengan `sort_by_key` karena
hanya menangkap reference yang dapat diubah ke penghitung `num_sort_operations`
dan oleh karena itu dapat dipanggil lebih dari satu kali:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

<span class="caption">Daftar 13-9: Menggunakan closure `FnMut` dengan
`sort_by_key` diperbolehkan</span>

Trait `Fn` penting saat mendefinisikan atau menggunakan fungsi atau tipe yang
memanfaatkan closure. Pada bagian berikutnya, kita akan membahas iterator. Banyak
method iterator yang menerima argumen closure, jadi ingatlah detail closure ini
saat kita melanjutkan!

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else
