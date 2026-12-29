## `panic!` atau jangan `panic!`

Jadi bagaimana Anda memutuskan kapan harus memanggil `panic!` dan kapan harus
mengembalikan `Result`? Ketika kode panik, tidak ada cara untuk pulih. Anda
dapat memanggil `panic!` untuk situasi kesalahan apa pun, baik ada cara untuk
pulih maupun tidak, tetapi dengan begitu Anda membuat keputusan atas nama kode
pemanggil bahwa situasi tersebut tidak dapat dipulihkan. Ketika Anda memilih
untuk mengembalikan nilai `Result`, Anda memberi opsi kepada kode pemanggil.
Kode pemanggil dapat memilih untuk mencoba memulihkan diri dengan cara yang
sesuai untuk situasinya, atau dapat memutuskan bahwa nilai `Err` dalam kasus
ini tidak dapat dipulihkan, sehingga dapat memanggil `panic!` dan mengubah
kesalahan Anda yang dapat dipulihkan menjadi kesalahan yang tidak dapat
dipulihkan. Oleh karena itu, mengembalikan `Result` adalah pilihan default yang
baik ketika Anda mendefinisikan fungsi yang mungkin gagal.

Dalam situasi seperti contoh, kode prototipe, dan tes, lebih tepat menulis
kode yang panik alih-alih mengembalikan `Result`. Mari kita jelajahi alasannya,
lalu bahas situasi di mana kompiler tidak dapat mengetahui bahwa kegagalan
adalah hal yang mustahil, tetapi Anda sebagai manusia mengetahuinya. Bab ini
akan ditutup dengan beberapa panduan umum tentang cara memutuskan apakah akan
panik di dalam kode pustaka (*library*).

### Contoh, Kode Prototipe, dan Tes

Saat Anda menulis contoh untuk mengilustrasikan suatu konsep, menyertakan kode
penanganan kesalahan yang tangguh juga dapat membuat contoh tersebut menjadi
kurang jelas. Dalam contoh, dipahami bahwa pemanggilan ke method seperti
`unwrap` yang dapat panik dimaksudkan sebagai penanda tempat (*placeholder*)
untuk cara Anda ingin aplikasi Anda menangani kesalahan, yang dapat berbeda
berdasarkan apa yang dilakukan bagian lain dari kode Anda.

Demikian pula, method `unwrap` dan `expect` sangat praktis saat membuat
prototipe, sebelum Anda siap memutuskan cara menangani kesalahan. Keduanya
meninggalkan penanda yang jelas dalam kode Anda untuk saat Anda siap membuat
program Anda lebih tangguh.

Jika pemanggilan method gagal dalam sebuah tes, Anda pasti ingin seluruh tes
tersebut gagal, meskipun method itu bukan fungsionalitas yang sedang diuji.
Karena `panic!` adalah cara sebuah tes ditandai gagal, memanggil `unwrap` atau
`expect` adalah hal yang tepat untuk dilakukan.

### Kasus di Mana Anda Memiliki Informasi Lebih Banyak daripada Kompiler

Akan tepat juga untuk memanggil `unwrap` atau `expect` ketika Anda memiliki
logika lain yang memastikan `Result` akan memiliki nilai `Ok`, tetapi logika
tersebut bukan sesuatu yang dipahami oleh kompiler. Anda tetap akan memiliki
nilai `Result` yang perlu ditangani: operasi apa pun yang Anda panggil tetap
memiliki kemungkinan gagal secara umum, meskipun secara logis hal itu mustahil
dalam situasi spesifik Anda. Jika Anda dapat memastikan dengan memeriksa kode
secara manual bahwa Anda tidak akan pernah mendapatkan varian `Err`, dapat
diterima sepenuhnya untuk memanggil `unwrap`, dan bahkan lebih baik lagi untuk
mendokumentasikan alasan mengapa Anda yakin tidak akan pernah mendapatkan
varian `Err` di dalam teks `expect`. Berikut contohnya:

```rust
{{#rustdoc_include ../../listings/ch09-error-handling/no-listing-08-unwrap-that-cant-fail/src/main.rs:here}}
```

Kita membuat instans `IpAddr` dengan mengurai (*parsing*) string yang ditulis
langsung (*hardcoded*). Kita dapat melihat bahwa `127.0.0.1` adalah alamat IP
yang valid, jadi penggunaan `expect` di sini dapat diterima. Namun, memiliki
string valid yang ditulis langsung tidak mengubah tipe kembalian dari method
`parse`: kita tetap mendapatkan nilai `Result`, dan kompiler tetap akan memaksa
kita menangani `Result` seolah-olah varian `Err` merupakan suatu kemungkinan,
karena kompiler tidak cukup pintar untuk melihat bahwa string ini selalu
merupakan alamat IP yang valid. Jika string alamat IP tersebut berasal dari
pengguna alih-alih ditulis langsung di dalam program sehingga *memang* memiliki
kemungkinan gagal, kita tentu ingin menangani `Result` dengan cara yang lebih
tangguh sebagai gantinya. Menyebutkan asumsi bahwa alamat IP ini ditulis
langsung akan mengingatkan kita untuk mengubah `expect` menjadi kode penanganan
kesalahan yang lebih baik jika di masa depan kita perlu mengambil alamat IP
dari sumber lain.

### Panduan untuk Penanganan Kesalahan

Sebaiknya kode Anda panik ketika ada kemungkinan kode Anda berakhir dalam
keadaan buruk (*bad state*). Dalam konteks ini, _keadaan buruk_ adalah ketika
suatu asumsi, jaminan, kontrak, atau invarian telah dilanggar, seperti ketika
nilai yang tidak valid, nilai yang bertentangan, atau nilai yang hilang
diteruskan ke kode Anda—ditambah satu atau beberapa hal berikut:

- Keadaan buruk tersebut adalah sesuatu yang tidak terduga, bukan sesuatu yang
  kemungkinan akan terjadi sesekali, seperti pengguna memasukkan data dalam
  format yang salah.
- Kode Anda setelah titik ini perlu bergantung pada kondisi tidak berada dalam
  keadaan buruk ini, alih-alih memeriksa masalahnya di setiap langkah.
- Tidak ada cara yang baik untuk menyandikan informasi ini dalam tipe yang Anda
  gunakan. Kita akan membahas contoh dari apa yang kami maksud di bagian
  [“Mengodekan State dan Perilaku sebagai Tipe”][encoding]<!-- ignore --> di Bab
  17.

Jika seseorang memanggil kode Anda dan meneruskan nilai yang tidak masuk akal,
sebaiknya kembalikan kesalahan jika bisa sehingga pengguna pustaka tersebut dapat
memutuskan apa yang ingin mereka lakukan dalam kasus itu. Namun, dalam kasus di
mana melanjutkan eksekusi bisa menjadi tidak aman atau berbahaya, pilihan
terbaik mungkin adalah memanggil `panic!` dan memperingatkan orang yang
menggunakan pustaka Anda mengenai bug di kode mereka agar dapat memperbaikinya
selama pengembangan. Demikian pula, `panic!` sering kali tepat jika Anda
memanggil kode eksternal yang berada di luar kendali Anda dan kode tersebut
mengembalikan keadaan yang tidak valid yang tidak dapat Anda perbaiki.

Namun, ketika kegagalan sudah diperkirakan (*expected*), lebih tepat
mengembalikan `Result` daripada memanggil `panic!`. Contohnya mencakup *parser*
yang diberi data yang cacat (*malformed*) atau permintaan HTTP yang
mengembalikan status yang menunjukkan bahwa Anda telah mencapai batas laju
(*rate limit*). Dalam kasus-kasus ini, mengembalikan `Result` menandakan bahwa
kegagalan adalah kemungkinan yang sudah diperkirakan yang harus diputuskan cara
penanganannya oleh kode pemanggil.

Ketika kode Anda melakukan operasi yang dapat membahayakan pengguna jika
dipanggil menggunakan nilai yang tidak valid, kode Anda harus memverifikasi
terlebih dahulu bahwa nilainya valid dan melakukan panik jika nilainya tidak
valid. Ini terutama demi alasan keamanan: mencoba beroperasi pada data yang
tidak valid dapat mengekspos kode Anda terhadap kerentanan. Inilah alasan utama
pustaka standar akan memanggil `panic!` jika Anda mencoba mengakses memori di
luar batas (*out-of-bounds*): mencoba mengakses memori yang bukan milik struktur
data saat ini adalah masalah keamanan yang umum terjadi. Fungsi sering kali
memiliki _kontrak_: perilakunya hanya dijamin jika masukannya memenuhi
persyaratan tertentu. Melakukan panik ketika kontrak dilanggar adalah hal yang
masuk akal karena pelanggaran kontrak selalu menunjukkan adanya bug di sisi
pemanggil dan bukan jenis kesalahan yang Anda ingin agar harus ditangani secara
eksplisit oleh kode pemanggil. Faktanya, tidak ada cara yang masuk akal bagi
kode pemanggil untuk memulihkan diri; _pemrogram_ yang memanggilnya perlu
memperbaiki kode tersebut. Kontrak untuk sebuah fungsi, terutama ketika
pelanggaran akan menyebabkan panik, harus dijelaskan dalam dokumentasi API
untuk fungsi tersebut.

Namun, memiliki banyak pemeriksaan kesalahan di semua fungsi Anda akan terasa
bertele-tele dan menjengkelkan. Untungnya, Anda dapat menggunakan sistem tipe
Rust (dan dengan demikian pemeriksaan tipe yang dilakukan oleh kompiler) untuk
melakukan banyak pemeriksaan tersebut bagi Anda. Jika fungsi Anda memiliki
tipe tertentu sebagai parameter, Anda dapat melanjutkan logika kode Anda dengan
keyakinan bahwa kompiler telah memastikan Anda memiliki nilai yang valid.
Misalnya, jika Anda memiliki sebuah tipe alih-alih `Option`, program Anda
berharap memiliki _sesuatu_ alih-alih _tidak ada apa-apa_. Kode Anda kemudian
tidak perlu menangani dua kasus untuk varian `Some` dan `None`: ia hanya akan
memiliki satu kasus yang pasti memiliki sebuah nilai. Kode yang mencoba
meneruskan nilai kosong ke fungsi Anda bahkan tidak akan berhasil dikompilasi,
sehingga fungsi Anda tidak perlu memeriksa kasus tersebut pada waktu berjalan
(*runtime*). Contoh lainnya adalah menggunakan tipe bilangan bulat tak bertanda
(*unsigned integer*) seperti `u32`, yang memastikan parameternya tidak pernah
negatif.

### Membuat Tipe Kustom untuk Validasi

Mari kita bawa gagasan menggunakan sistem tipe Rust untuk memastikan kita
memiliki nilai yang valid selangkah lebih maju dan lihat cara membuat tipe
kustom untuk validasi. Ingat kembali permainan tebak-tebakan di Bab 2 di mana
kode kita meminta pengguna menebak angka antara 1 dan 100. Kita tidak pernah
memvalidasi bahwa tebakan pengguna berada di antara angka-angka tersebut sebelum
memeriksanya terhadap angka rahasia kita; kita hanya memvalidasi bahwa
tebakannya positif. Dalam kasus tersebut, konsekuensinya tidak terlalu fatal:
keluaran “Terlalu besar” atau “Terlalu kecil” kita tetap akan benar. Namun,
akan menjadi peningkatan yang berguna untuk membimbing pengguna menuju tebakan
yang valid dan memiliki perilaku yang berbeda ketika pengguna menebak angka di
luar rentang dibandingkan ketika pengguna mengetikkan, misalnya, huruf sebagai
gantinya.

Salah satu cara untuk melakukannya adalah mengurai tebakan sebagai `i32`
alih-alih hanya `u32` agar memungkinkan angka yang berpotensi negatif, lalu
menambahkan pemeriksaan untuk memastikan angkanya berada dalam rentang, seperti
berikut:

```rust,ignore
{{#rustdoc_include ../../listings/ch09-error-handling/no-listing-09-guess-out-of-range/src/main.rs:here}}
```

Ekspresi `if` memeriksa apakah nilai kita berada di luar rentang, memberi tahu
pengguna tentang masalah tersebut, dan memanggil `continue` untuk memulai
iterasi perulangan berikutnya serta meminta tebakan lain. Setelah ekspresi
`if`, kita dapat melanjutkan perbandingan antara `guess` dan angka rahasia
dengan mengetahui bahwa `guess` berada di antara 1 dan 100.

Namun, ini bukanlah solusi yang ideal: jika sangat krusial bahwa program hanya
beroperasi pada nilai antara 1 dan 100, dan program memiliki banyak fungsi
dengan persyaratan ini, memiliki pemeriksaan seperti ini di setiap fungsi akan
membosankan (dan dapat memengaruhi performa).

Sebagai gantinya, kita dapat membuat tipe baru dan menempatkan validasi tersebut
di dalam fungsi untuk membuat instans dari tipe tersebut alih-alih mengulang
validasi di mana-mana. Dengan begitu, aman bagi fungsi-fungsi untuk menggunakan
tipe baru tersebut dalam tanda tangan (*signature*) mereka dan dengan percaya
diri menggunakan nilai yang mereka terima. Daftar 9-13 menunjukkan salah satu
cara untuk mendefinisikan tipe `Guess` yang hanya akan membuat instans `Guess`
jika fungsi `new` menerima nilai antara 1 dan 100.

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file requires the `rand` crate. We do want to include it for reader
experimentation purposes, but don't want to include it for rustdoc testing
purposes. -->

```rust
{{#include ../../listings/ch09-error-handling/listing-09-13/src/main.rs:here}}
```

<span class="caption">Daftar 9-13: Tipe `Guess` yang hanya akan melanjutkan
dengan nilai antara 1 dan 100</span>

Pertama, kita mendefinisikan struct bernama `Guess` yang memiliki field bernama
`value` yang menyimpan `i32`. Di sinilah angka tersebut akan disimpan.

Kemudian kita mengimplementasikan fungsi terkait (*associated function*) bernama
`new` pada `Guess` yang membuat instans nilai `Guess`. Fungsi `new` didefinisikan
memiliki satu parameter bernama `value` bertipe `i32` dan mengembalikan sebuah
`Guess`. Kode di dalam badan fungsi `new` menguji `value` untuk memastikannya
berada di antara 1 dan 100. Jika `value` tidak lolos pengujian ini, kita
melakukan pemanggilan `panic!`, yang akan memberi tahu pemrogram yang menulis
kode pemanggil bahwa mereka memiliki bug yang perlu diperbaiki, karena membuat
`Guess` dengan `value` di luar rentang ini akan melanggar kontrak yang menjadi
andalan `Guess::new`. Kondisi-kondisi saat `Guess::new` mungkin mengalami panik
harus dibahas dalam dokumentasi API publiknya; kita akan membahas konvensi
dokumentasi yang menunjukkan kemungkinan terjadinya `panic!` dalam dokumentasi
API yang Anda buat di Bab 14. Jika `value` lolos pengujian, kita membuat `Guess`
baru dengan field `value` yang diatur ke parameter `value` lalu mengembalikan
`Guess` tersebut.

Selanjutnya, kita mengimplementasikan method bernama `value` yang meminjam
`self`, tidak memiliki parameter lain, dan mengembalikan `i32`. Method jenis ini
terkadang disebut _getter_, karena tujuannya adalah mengambil beberapa data
dari field-fieldnya dan mengembalikannya. Method publik ini diperlukan karena
field `value` dari struct `Guess` bersifat privat. Penting agar field `value`
bersifat privat sehingga kode yang menggunakan struct `Guess` tidak diizinkan
mengatur `value` secara langsung: kode di luar modul _harus_ menggunakan fungsi
`Guess::new` untuk membuat instans `Guess`, sehingga memastikan tidak ada cara
bagi `Guess` untuk memiliki `value` yang belum diperiksa oleh kondisi-kondisi
dalam fungsi `Guess::new`.

Sebuah fungsi yang memiliki parameter atau hanya mengembalikan angka antara 1
dan 100 kemudian dapat mendeklarasikan dalam tanda tangannya bahwa ia menerima
atau mengembalikan `Guess` alih-alih `i32`, dan tidak perlu melakukan
pemeriksaan tambahan apa pun di dalam badannya.

## Ringkasan

Fitur penanganan kesalahan Rust dirancang untuk membantu Anda menulis kode yang
lebih tangguh. Makro `panic!` memberi sinyal bahwa program Anda berada dalam
keadaan yang tidak dapat ditanganinya dan memungkinkan Anda memberi tahu proses
untuk berhenti alih-alih mencoba melanjutkan dengan nilai yang tidak valid atau
salah. Enum `Result` menggunakan sistem tipe Rust untuk menandakan bahwa
operasi mungkin gagal dengan cara yang dapat dipulihkan oleh kode Anda. Anda
dapat menggunakan `Result` untuk memberi tahu kode yang memanggil kode Anda bahwa
ia juga perlu menangani potensi keberhasilan atau kegagalan. Menggunakan
`panic!` dan `Result` dalam situasi yang tepat akan membuat kode Anda lebih
andal dalam menghadapi masalah yang tak terhindarkan.

Sekarang setelah Anda melihat cara-cara berguna pustaka standar menggunakan
generik dengan enum `Option` dan `Result`, kita akan membahas bagaimana generik
bekerja dan bagaimana Anda dapat menggunakannya dalam kode Anda.

[encoding]: ch17-03-oo-design-patterns.html#mengodekan-status-dan-perilaku-sebagai-tipe
