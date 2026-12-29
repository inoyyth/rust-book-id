## Konkurensi yang Dapat Diperluas dengan Trait `Sync` dan `Send`

Menariknya, bahasa Rust memiliki *sangat* sedikit fitur konkurensi. Hampir
semua fitur konkurensi yang telah kita bahas sejauh ini di bab ini merupakan
bagian dari pustaka standar, bukan bahasanya sendiri. Pilihan Anda untuk
menangani konkurensi tidak terbatas pada bahasa atau pustaka standar; Anda dapat
menulis fitur konkurensi sendiri atau menggunakan fitur yang ditulis oleh orang
lain.

Namun, dua konsep konkurensi tertanam di dalam bahasa ini: trait `std::marker`
yaitu `Sync` dan `Send`.

### Mengizinkan Pemindahan Ownership Antar Thread dengan `Send`

Trait penanda (_marker trait_) `Send` menunjukkan bahwa ownership dari nilai
bertipe yang mengimplementasikan `Send` dapat ditransfer antar thread. Hampir
setiap tipe Rust adalah `Send`, tetapi ada beberapa pengecualian, termasuk
`Rc<T>`: tipe ini tidak dapat menjadi `Send` karena jika Anda mengkloning nilai
`Rc<T>` dan mencoba mentransfer ownership hasil klonnya ke thread lain, kedua
thread dapat memperbarui jumlah reference pada waktu yang bersamaan. Untuk
alasan ini, `Rc<T>` diimplementasikan untuk digunakan dalam situasi
single-threaded di mana Anda tidak ingin menanggung penalti performa demi
keamanan thread.

Oleh karena itu, sistem tipe dan batasan trait (_trait bound_) Rust memastikan
bahwa Anda tidak akan pernah secara tidak sengaja mengirim nilai `Rc<T>` antar
thread secara tidak aman. Ketika kita mencoba melakukan ini pada Daftar 16-14,
kita mendapatkan kesalahan `the trait Send is not implemented for
Rc<Mutex<i32>>`. Ketika kita beralih ke `Arc<T>`, yang merupakan `Send`, kode
tersebut berhasil dikompilasi.

Tipe apa pun yang seluruhnya tersusun dari tipe-tipe `Send` secara otomatis
ditandai sebagai `Send` juga. Hampir semua tipe primitif adalah `Send`, selain
raw pointer, yang akan kita bahas di Bab 19.

### Mengizinkan Akses dari Banyak Thread dengan `Sync`

Trait penanda `Sync` menunjukkan bahwa aman bagi tipe yang mengimplementasikan
`Sync` untuk dirujuk dari banyak thread. Dengan kata lain, tipe `T` apa pun
adalah `Sync` jika `&T` (reference yang tidak dapat diubah ke `T`) adalah `Send`,
yang berarti reference tersebut dapat dikirim secara aman ke thread lain. Mirip
dengan `Send`, tipe primitif adalah `Sync`, dan tipe yang seluruhnya tersusun
dari tipe-tipe yang merupakan `Sync` juga merupakan `Sync`.

Smart pointer `Rc<T>` juga bukan `Sync` karena alasan yang sama mengapa ia
bukan `Send`. Tipe `RefCell<T>` (yang kita bahas di Bab 15) dan keluarga tipe
`Cell<T>` terkait bukanlah `Sync`. Implementasi pemeriksaan peminjaman (_borrow
checking_) yang dilakukan `RefCell<T>` saat runtime tidak aman terhadap thread.
Smart pointer `Mutex<T>` adalah `Sync` dan dapat digunakan untuk berbagi akses
dengan banyak thread seperti yang Anda lihat di bagian [“Berbagi `Mutex<T>`
Antar Beberapa Thread”][sharing-a-mutext-between-multiple-threads]<!-- ignore
-->.

### Mengimplementasikan `Send` dan `Sync` Secara Manual Bersifat Unsafe

Karena tipe yang terdiri dari trait `Send` dan `Sync` secara otomatis juga
merupakan `Send` dan `Sync`, kita tidak perlu mengimplementasikan trait tersebut
secara manual. Sebagai trait penanda, keduanya bahkan tidak memiliki method apa
pun untuk diimplementasikan. Keduanya hanya berguna untuk menegakkan invarian
yang berkaitan dengan konkurensi.

Mengimplementasikan trait ini secara manual melibatkan penulisan kode Rust yang
unsafe. Kita akan membahas penggunaan kode Rust unsafe di Bab 19; untuk saat
ini, informasi pentingnya adalah bahwa membangun tipe konkuren baru yang tidak
tersusun dari bagian-bagian `Send` dan `Sync` memerlukan pemikiran cermat untuk
mempertahankan jaminan keamanan. [“The Rustonomicon”][nomicon] memiliki informasi
lebih lanjut tentang jaminan-jaminan ini dan cara mempertahankannya.

## Ringkasan

Ini bukanlah kali terakhir Anda melihat konkurensi dalam buku ini: proyek pada
Bab 20 akan menggunakan konsep-konsep di bab ini dalam situasi yang lebih
realistis daripada contoh-contoh kecil yang dibahas di sini.

Seperti yang disebutkan sebelumnya, karena sangat sedikit dari cara Rust
menangani konkurensi merupakan bagian dari bahasa, banyak solusi konkurensi
diimplementasikan sebagai crate. Crate-crate ini berkembang lebih cepat daripada
pustaka standar, jadi pastikan untuk mencari secara daring crate terkini dan
mutakhir yang digunakan dalam situasi multithreaded.

Pustaka standar Rust menyediakan channel untuk message passing dan tipe smart
pointer, seperti `Mutex<T>` dan `Arc<T>`, yang aman digunakan dalam konteks
konkuren. Sistem tipe dan borrow checker memastikan bahwa kode yang menggunakan
solusi-solusi ini tidak akan berakhir dengan data race atau reference yang tidak
valid. Begitu kode Anda berhasil dikompilasi, Anda dapat merasa tenang karena
kode tersebut akan berjalan dengan lancar di banyak thread tanpa jenis bug yang
sulit dilacak seperti yang umum ditemukan di bahasa lain. Pemrograman konkuren
bukan lagi konsep yang perlu ditakuti: majulah dan buat program Anda konkuren,
tanpa takut!

Berikutnya, kita akan membahas cara-cara idiomatis untuk memodelkan masalah dan
menyusun solusi seiring program Rust Anda semakin besar. Selain itu, kita akan
membahas bagaimana idiom Rust berhubungan dengan hal-hal yang mungkin sudah Anda
kenal dari pemrograman berorientasi objek.

[sharing-a-mutext-between-multiple-threads]:
ch16-03-shared-state.html#berbagi-mutext-antar-beberapa-thread
[nomicon]: ../nomicon/index.html
