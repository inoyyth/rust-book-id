## Jalur untuk Merujuk ke Item di Pohon Modul

Untuk menunjukkan kepada Rust di mana menemukan suatu item di pohon modul, kita
menggunakan sebuah jalur (*path*) dengan cara yang sama seperti kita menggunakan
jalur saat menavigasi sistem file. Untuk memanggil sebuah fungsi, kita perlu
mengetahui jalurnya.

Sebuah jalur dapat mengambil dua bentuk:

- _Jalur absolut_ (*absolute path*) adalah jalur lengkap yang dimulai dari
  crate root; untuk kode dari crate eksternal, jalur absolut dimulai dengan nama
  crate, dan untuk kode dari crate saat ini, jalur dimulai dengan literal
  `crate`.
- _Jalur relatif_ (*relative path*) dimulai dari modul saat ini dan menggunakan
  `self`, `super`, atau pengidentifikasi (*identifier*) di modul saat ini.

Baik jalur absolut maupun jalur relatif diikuti oleh satu atau lebih
pengidentifikasi yang dipisahkan oleh titik dua ganda (`::`).

Kembali ke Daftar 7-1, katakanlah kita ingin memanggil fungsi `add_to_waitlist`.
Ini sama dengan bertanya: apa jalur dari fungsi `add_to_waitlist`? Daftar 7-3
berisi Daftar 7-1 dengan beberapa modul dan fungsi yang dihapus.

Kita akan menunjukkan dua cara untuk memanggil fungsi `add_to_waitlist` dari
fungsi baru `eat_at_restaurant` yang didefinisikan di crate root. Jalur-jalur
ini benar, tetapi masih ada masalah lain yang tersisa yang akan mencegah contoh
ini dikompilasi apa adanya. Kami akan menjelaskan alasannya sebentar lagi.

Fungsi `eat_at_restaurant` adalah bagian dari API publik library crate kita,
sehingga kita menandainya dengan kata kunci `pub`. Di bagian [“Mengekspos Jalur
dengan Kata Kunci `pub`”][pub]<!-- ignore -->, kita akan membahas lebih detail
tentang `pub`.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

<span class="caption">Daftar 7-3: Memanggil fungsi `add_to_waitlist` menggunakan
jalur absolut dan jalur relatif</span>

Pertama kali kita memanggil fungsi `add_to_waitlist` di dalam
`eat_at_restaurant`, kita menggunakan jalur absolut. Fungsi `add_to_waitlist`
didefinisikan di crate yang sama dengan `eat_at_restaurant`, yang berarti kita
dapat menggunakan kata kunci `crate` untuk memulai jalur absolut. Kita kemudian
menyertakan setiap modul berikutnya hingga mencapai `add_to_waitlist`. Anda
dapat membayangkan sistem file dengan struktur yang sama: kita akan menentukan
jalur `/front_of_house/hosting/add_to_waitlist` untuk menjalankan program
`add_to_waitlist`; menggunakan nama `crate` untuk memulai dari crate root
sama seperti menggunakan `/` untuk memulai dari root sistem file di shell Anda.

Kedua kalinya kita memanggil `add_to_waitlist` di dalam `eat_at_restaurant`, kita
menggunakan jalur relatif. Jalur tersebut dimulai dengan `front_of_house`, nama
modul yang didefinisikan pada tingkat yang sama di pohon modul dengan
`eat_at_restaurant`. Di sini padanan sistem filenya adalah menggunakan jalur
`front_of_house/hosting/add_to_waitlist`. Memulai dengan nama modul berarti
bahwa jalur tersebut bersifat relatif.

Memilih apakah akan menggunakan jalur relatif atau jalur absolut adalah
keputusan yang akan Anda buat berdasarkan proyek Anda, dan bergantung pada apakah
Anda lebih cenderung memindahkan kode definisi item secara terpisah dari atau
bersama-sama dengan kode yang menggunakan item tersebut. Misalnya, jika kita
memindahkan modul `front_of_house` dan fungsi `eat_at_restaurant` ke dalam modul
bernama `customer_experience`, kita perlu memperbarui jalur absolut ke
`add_to_waitlist`, tetapi jalur relatifnya akan tetap valid. Namun, jika kita
memindahkan fungsi `eat_at_restaurant` secara terpisah ke dalam modul bernama
`dining`, jalur absolut ke pemanggilan `add_to_waitlist` akan tetap sama, tetapi
jalur relatifnya perlu diperbarui. Preferensi kami secara umum adalah menentukan
jalur absolut karena lebih besar kemungkinannya kita ingin memindahkan definisi
kode dan pemanggilan item secara independen satu sama lain.

Mari kita coba mengompilasi Daftar 7-3 dan mencari tahu mengapa kode tersebut
belum bisa dikompilasi! Kesalahan yang kita dapatkan ditunjukkan pada Daftar
7-4.

```console
{{#include ../../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

<span class="caption">Daftar 7-4: Kesalahan kompiler dari membangun kode pada
Daftar 7-3</span>

Pesan kesalahan mengatakan bahwa modul `hosting` bersifat privat. Dengan kata
lain, kita memiliki jalur yang benar untuk modul `hosting` dan fungsi
`add_to_waitlist`, tetapi Rust tidak mengizinkan kita menggunakannya karena tidak
memiliki akses ke bagian privat. Di Rust, semua item (fungsi, method, struct,
enum, modul, dan konstanta) bersifat privat terhadap modul induknya secara
bawaan. Jika Anda ingin membuat item seperti fungsi atau struct bersifat
privat, Anda memasukkannya ke dalam sebuah modul.

Item di dalam modul induk tidak dapat menggunakan item privat di dalam modul
anak, tetapi item di dalam modul anak dapat menggunakan item di modul leluhurnya
(*ancestor modules*). Hal ini karena modul anak membungkus dan menyembunyikan
detail implementasinya, tetapi modul anak dapat melihat konteks tempat mereka
didefinisikan. Untuk melanjutkan metafora kita, anggaplah aturan privasi seperti
kantor belakang sebuah restoran: apa yang terjadi di sana bersifat privat bagi
pelanggan restoran, tetapi manajer kantor dapat melihat dan melakukan segalanya
di restoran yang mereka operasikan.

Rust memilih agar sistem modul berfungsi dengan cara ini sehingga
menyembunyikan detail implementasi internal menjadi perilaku bawaan. Dengan
begitu, Anda mengetahui bagian kode internal mana yang dapat Anda ubah tanpa
merusak kode luar. Namun, Rust memberi Anda opsi untuk mengekspos bagian dalam
kode modul anak ke modul leluhur di luarnya dengan menggunakan kata kunci `pub`
untuk menjadikan suatu item bersifat publik.

### Mengekspos Jalur dengan Kata Kunci `pub`

Mari kita kembali ke kesalahan pada Daftar 7-4 yang memberi tahu kita bahwa
modul `hosting` bersifat privat. Kita ingin fungsi `eat_at_restaurant` di modul
induk memiliki akses ke fungsi `add_to_waitlist` di modul anak, jadi kita
menandai modul `hosting` dengan kata kunci `pub`, seperti yang ditunjukkan pada
Daftar 7-5.

<span class="filename">Nama file: src/lib.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs}}
```

<span class="caption">Daftar 7-5: Mendeklarasikan modul `hosting` sebagai `pub`
untuk menggunakannya dari `eat_at_restaurant`</span>

Sayangnya, kode pada Daftar 7-5 masih menghasilkan kesalahan, seperti yang
ditunjukkan pada Daftar 7-6.

```console
{{#include ../../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

<span class="caption">Daftar 7-6: Kesalahan kompiler dari membangun kode pada
Daftar 7-5</span>

Apa yang terjadi? Menambahkan kata kunci `pub` di depan `mod hosting` membuat
modul tersebut menjadi publik. Dengan perubahan ini, jika kita dapat mengakses
`front_of_house`, kita dapat mengakses `hosting`. Namun, _isi_ dari `hosting`
masih bersifat privat; menjadikan modul publik tidak menjadikan isinya publik.
Kata kunci `pub` pada sebuah modul hanya memungkinkan kode di modul leluhurnya
merujuk ke modul tersebut, bukan mengakses kode di dalamnya. Karena modul
adalah wadah (*containers*), tidak banyak yang bisa kita lakukan hanya dengan
menjadikan modulnya publik; kita perlu melangkah lebih jauh dan memilih untuk
menjadikan satu atau lebih item di dalam modul tersebut publik juga.

Kesalahan pada Daftar 7-6 mengatakan bahwa fungsi `add_to_waitlist` bersifat
privat. Aturan privasi berlaku untuk struct, enum, fungsi, dan method sama
halnya seperti pada modul.

Mari kita jadikan fungsi `add_to_waitlist` publik juga dengan menambahkan kata
kunci `pub` sebelum definisinya, seperti pada Daftar 7-7.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs}}
```

<span class="caption">Daftar 7-7: Menambahkan kata kunci `pub` ke `mod hosting`
dan `fn add_to_waitlist` memungkinkan kita memanggil fungsi tersebut dari
`eat_at_restaurant`</span>

Sekarang kode akan terkompilasi! Untuk melihat mengapa menambahkan kata kunci
`pub` memungkinkan kita menggunakan jalur-jalur ini di `add_to_waitlist`
berdasarkan aturan privasi, mari kita lihat jalur absolut dan jalur relatifnya.

Pada jalur absolut, kita memulai dengan `crate`, akar dari pohon modul crate
kita. Modul `front_of_house` didefinisikan di crate root. Meskipun
`front_of_house` tidak publik, karena fungsi `eat_at_restaurant` didefinisikan
dalam modul yang sama dengan `front_of_house` (artinya, `eat_at_restaurant` dan
`front_of_house` adalah saudara), kita dapat merujuk ke `front_of_house` dari
`eat_at_restaurant`. Berikutnya adalah modul `hosting` yang ditandai dengan
`pub`. Kita dapat mengakses modul induk dari `hosting`, sehingga kita dapat
mengakses `hosting`. Terakhir, fungsi `add_to_waitlist` ditandai dengan `pub`
dan kita dapat mengakses modul induknya, sehingga pemanggilan fungsi ini
berhasil!

Pada jalur relatif, logikanya sama dengan jalur absolut kecuali untuk langkah
pertama: alih-alih memulai dari crate root, jalur dimulai dari
`front_of_house`. Modul `front_of_house` didefinisikan di dalam modul yang sama
dengan `eat_at_restaurant`, sehingga jalur relatif yang dimulai dari modul tempat
`eat_at_restaurant` didefinisikan berhasil. Kemudian, karena `hosting` dan
`add_to_waitlist` ditandai dengan `pub`, sisa jalurnya berhasil, dan pemanggilan
fungsi ini valid!

Jika Anda berencana membagikan library crate Anda agar proyek lain dapat
menggunakan kode Anda, API publik Anda adalah kontrak Anda dengan pengguna crate
Anda yang menentukan bagaimana mereka dapat berinteraksi dengan kode Anda. Ada
banyak pertimbangan seputar pengelolaan perubahan pada API publik Anda untuk
memudahkan orang bergantung pada crate Anda. Pertimbangan-pertimbangan ini di
luar cakupan buku ini; jika Anda tertarik dengan topik ini, lihat [The Rust API
Guidelines][api-guidelines].

> #### Praktik Terbaik untuk Packages dengan Binary dan Library
>
> Kita telah menyebutkan bahwa sebuah package dapat berisi crate root binary
> _src/main.rs_ sekaligus crate root library _src/lib.rs_, dan kedua crate
> tersebut akan memiliki nama package secara bawaan. Biasanya, package dengan
> pola berisi library crate dan binary crate seperti ini hanya akan memiliki
> kode secukupnya di dalam binary crate untuk memulai executable yang memanggil
> kode di library crate. Ini memungkinkan proyek lain mendapatkan manfaat dari
> sebagian besar fungsionalitas yang disediakan package, karena kode library
> crate dapat dibagikan.
>
> Pohon modul sebaiknya didefinisikan di _src/lib.rs_. Kemudian, item publik
> apa pun dapat digunakan di binary crate dengan memulai jalur menggunakan nama
> package. Binary crate menjadi pengguna dari library crate persis seperti
> crate eksternal sepenuhnya menggunakan library crate: ia hanya dapat
> menggunakan API publiknya. Ini membantu Anda merancang API yang baik; Anda
> bukan hanya penulisnya, Anda juga menjadi kliennya!
>
> Di [Bab 12][ch12]<!-- ignore -->, kita akan mendemonstrasikan praktik
> organisasi ini dengan program baris perintah yang akan berisi binary crate
> sekaligus library crate.

### Memulai Jalur Relatif dengan `super`

Kita dapat menyusun jalur relatif yang dimulai dari modul induk, alih-alih
modul saat ini atau crate root, dengan menggunakan `super` di awal jalur. Ini
seperti memulai jalur sistem file dengan sintaks `..`. Menggunakan `super`
memungkinkan kita merujuk ke item yang kita tahu berada di modul induk, yang
dapat mempermudah penataan ulang pohon modul ketika modul tersebut terkait erat
dengan induknya, tetapi induknya mungkin suatu hari nanti dipindahkan ke tempat
lain di pohon modul.

Perhatikan kode pada Daftar 7-8 yang memodelkan situasi ketika seorang koki
memperbaiki pesanan yang salah dan secara pribadi membawanya keluar ke
pelanggan. Fungsi `fix_incorrect_order` yang didefinisikan di modul
`back_of_house` memanggil fungsi `deliver_order` yang didefinisikan di modul
induk dengan menentukan jalur ke `deliver_order` yang dimulai dengan `super`:

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground,test_harness
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

<span class="caption">Daftar 7-8: Memanggil fungsi menggunakan jalur relatif
yang dimulai dengan `super`</span>

Fungsi `fix_incorrect_order` berada di dalam modul `back_of_house`, sehingga
kita dapat menggunakan `super` untuk pergi ke modul induk dari
`back_of_house`, yang dalam kasus ini adalah `crate`, sang akar. Dari sana,
kita mencari `deliver_order` dan menemukannya. Berhasil! Kami berpikir modul
`back_of_house` dan fungsi `deliver_order` kemungkinan akan tetap berada dalam
hubungan yang sama satu sama lain dan dipindahkan bersama-sama jika kita
memutuskan untuk menata ulang pohon modul crate. Oleh karena itu, kita
menggunakan `super` agar lebih sedikit tempat untuk memperbarui kode di masa
mendatang jika kode ini dipindahkan ke modul yang berbeda.

### Menjadikan Struct dan Enum Publik

Kita juga dapat menggunakan `pub` untuk menetapkan struct dan enum sebagai
publik, tetapi ada beberapa detail tambahan dalam penggunaan `pub` dengan
struct dan enum. Jika kita menggunakan `pub` sebelum definisi struct, kita
membuat struct tersebut publik, tetapi field-field struct tersebut masih akan
bersifat privat. Kita dapat menjadikan setiap field publik atau tidak berdasarkan
kasus per kasus. Pada Daftar 7-9, kita telah mendefinisikan struct publik
`back_of_house::Breakfast` dengan field `toast` yang publik tetapi field
`seasonal_fruit` yang privat. Ini memodelkan kasus di restoran di mana
pelanggan dapat memilih jenis roti yang menyertai hidangan, tetapi koki
menentukan buah apa yang menyertai hidangan berdasarkan buah yang sedang musim
dan tersedia di stok. Buah yang tersedia berubah dengan cepat, sehingga
pelanggan tidak dapat memilih buah atau bahkan melihat buah apa yang akan
mereka dapatkan.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

<span class="caption">Daftar 7-9: Sebuah struct dengan beberapa field publik dan
beberapa field privat</span>

Karena field `toast` di dalam struct `back_of_house::Breakfast` bersifat publik,
di dalam `eat_at_restaurant` kita dapat menulis dan membaca field `toast`
menggunakan notasi titik. Perhatikan bahwa kita tidak dapat menggunakan field
`seasonal_fruit` di dalam `eat_at_restaurant` karena `seasonal_fruit` bersifat
privat. Cobalah hapus tanda komentar pada baris yang mengubah nilai field
`seasonal_fruit` untuk melihat kesalahan apa yang Anda dapatkan!

Juga, perhatikan bahwa karena `back_of_house::Breakfast` memiliki field privat,
struct tersebut perlu menyediakan fungsi terkait publik (*public associated
function*) yang membangun instans `Breakfast` (kami menamainya `summer` di
sini). Jika `Breakfast` tidak memiliki fungsi semacam itu, kita tidak akan bisa
membuat instans `Breakfast` di dalam `eat_at_restaurant` karena kita tidak bisa
mengatur nilai field privat `seasonal_fruit` di dalam `eat_at_restaurant`.

Sebaliknya, jika kita menjadikan sebuah enum publik, semua variannya juga
menjadi publik. Kita hanya memerlukan `pub` sebelum kata kunci `enum`, seperti
yang ditunjukkan pada Daftar 7-10.

<span class="filename">Nama file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

<span class="caption">Daftar 7-10: Menetapkan sebuah enum sebagai publik membuat
semua variannya menjadi publik</span>

Karena kita membuat enum `Appetizer` menjadi publik, kita dapat menggunakan
varian `Soup` dan `Salad` di dalam `eat_at_restaurant`.

Enum tidak terlalu berguna kecuali variannya bersifat publik; akan sangat
merepotkan jika harus menganotasi semua varian enum dengan `pub` di setiap kasus,
sehingga perilaku bawaan untuk varian enum adalah bersifat publik. Struct sering
kali berguna tanpa field-fieldnya bersifat publik, sehingga field struct
mengikuti aturan umum yaitu segala sesuatu bersifat privat secara bawaan
kecuali dianotasi dengan `pub`.

Ada satu lagi situasi yang melibatkan `pub` yang belum kita bahas, dan itu adalah
fitur sistem modul terakhir kita: kata kunci `use`. Kita akan membahas `use`
secara terpisah terlebih dahulu, dan kemudian kita akan menunjukkan cara
menggabungkan `pub` dan `use`.

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#mengekspos-jalur-dengan-kata-kunci-pub
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
