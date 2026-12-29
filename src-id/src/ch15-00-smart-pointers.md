# Smart Pointer

*Pointer* adalah konsep umum untuk variabel yang menyimpan sebuah alamat di
memori. Alamat ini merujuk pada, atau “menunjuk ke,” suatu data lain. Jenis
pointer yang paling umum di Rust adalah reference, yang telah Anda pelajari di
Bab 4. Reference ditandai dengan simbol `&` dan meminjam (_borrow_) nilai yang
ditunjuknya. Reference tidak memiliki kemampuan khusus selain merujuk ke data,
dan tidak memiliki overhead.

Di sisi lain, *smart pointer* adalah struktur data yang bertindak seperti
pointer tetapi juga memiliki metadata dan kemampuan tambahan. Konsep smart
pointer tidaklah unik untuk Rust: smart pointer berasal dari C++ dan juga ada
di bahasa pemrograman lain. Rust memiliki beragam smart pointer yang
didefinisikan di pustaka standar yang menyediakan fungsionalitas di luar apa
yang disediakan oleh reference. Untuk mengeksplorasi konsep umumnya, kita akan
melihat beberapa contoh smart pointer yang berbeda, termasuk tipe smart pointer
*reference counting*. Pointer ini memungkinkan data memiliki banyak pemilik
(_multiple owners_) dengan melacak jumlah pemilik dan, ketika tidak ada pemilik
yang tersisa, membersihkan data tersebut.

Rust, dengan konsep ownership dan borrowing-nya, memiliki perbedaan tambahan
antara reference dan smart pointer: sementara reference hanya meminjam data,
dalam banyak kasus, smart pointer *memiliki* (_own_) data yang ditunjuknya.

Meskipun saat itu kita tidak menyebutnya demikian, kita sebenarnya telah
menemui beberapa smart pointer dalam buku ini, termasuk `String` dan `Vec<T>` di
Bab 8. Kedua tipe ini terhitung sebagai smart pointer karena keduanya memiliki
sejumlah memori dan memungkinkan Anda memanipulasinya. Keduanya juga memiliki
metadata serta kemampuan atau jaminan ekstra. `String`, misalnya, menyimpan
kapasitasnya sebagai metadata dan memiliki kemampuan ekstra untuk memastikan
datanya akan selalu berupa UTF-8 yang valid.

Smart pointer biasanya diimplementasikan menggunakan struct. Berbeda dengan
struct biasa, smart pointer mengimplementasikan trait `Deref` dan `Drop`. Trait
`Deref` memungkinkan sebuah instance dari struct smart pointer berperilaku
seperti reference sehingga Anda dapat menulis kode yang bekerja baik dengan
reference maupun smart pointer. Trait `Drop` memungkinkan Anda menyesuaikan
kode yang dijalankan ketika sebuah instance dari smart pointer keluar dari
cakupan. Dalam bab ini, kami akan membahas kedua trait tersebut dan
mendemonstrasikan mengapa keduanya penting bagi smart pointer.

Mengingat pola smart pointer adalah pola desain umum yang sering digunakan di
Rust, bab ini tidak akan membahas setiap smart pointer yang ada. Banyak library
memiliki smart pointer-nya sendiri, dan Anda bahkan dapat menulis smart pointer
Anda sendiri. Kami akan membahas smart pointer yang paling umum di pustaka
standar:

* `Box<T>` untuk mengalokasikan nilai di heap
* `Rc<T>`, tipe reference counting yang memungkinkan kepemilikan ganda
  (_multiple ownership_)
* `Ref<T>` dan `RefMut<T>`, yang diakses melalui `RefCell<T>`, tipe yang
  menegakkan aturan borrowing saat runtime alih-alih pada waktu kompilasi

Selain itu, kami akan membahas pola *mutabilitas interior* (_interior
mutability_) di mana tipe yang tidak dapat diubah (_immutable_) mengekspos API
untuk mengubah nilai di dalamnya. Kami juga akan membahas *siklus reference*
(_reference cycles_): bagaimana hal itu dapat membocorkan memori dan bagaimana
cara mencegahnya.

Mari kita mulai!
