# Konkurensi Tanpa Takut

Menangani pemrograman konkuren secara aman dan efisien adalah salah satu tujuan
utama Rust. *Pemrograman konkuren*, di mana berbagai bagian program dieksekusi
secara independen, dan *pemrograman paralel*, di mana berbagai bagian program
dieksekusi pada waktu yang bersamaan, menjadi semakin penting seiring semakin
banyaknya komputer yang memanfaatkan banyak prosesor. Secara historis, pemrograman
dalam konteks ini tergolong sulit dan rentan terhadap kesalahan: Rust berharap
dapat mengubah hal tersebut.

Awalnya, tim Rust mengira bahwa memastikan keamanan memori dan mencegah masalah
konkurensi adalah dua tantangan terpisah yang harus diselesaikan dengan metode
yang berbeda. Seiring berjalannya waktu, tim menemukan bahwa sistem ownership
dan tipe adalah seperangkat alat yang ampuh untuk membantu mengelola keamanan
memori *dan* masalah konkurensi! Dengan memanfaatkan ownership dan pemeriksaan
tipe, banyak kesalahan konkurensi menjadi kesalahan waktu kompilasi di Rust,
alih-alih kesalahan saat runtime. Oleh karena itu, alih-alih membuat Anda
menghabiskan banyak waktu mencoba mereproduksi situasi persis saat bug
konkurensi runtime terjadi, kode yang salah akan menolak untuk dikompilasi dan
menampilkan pesan kesalahan yang menjelaskan masalahnya. Hasilnya, Anda dapat
memperbaiki kode saat sedang mengerjakannya, bukan setelah berpotensi dikirim ke
produksi. Kami menjuluki aspek Rust ini sebagai *fearless concurrency*
(*konkurensi tanpa takut*). Konkurensi tanpa takut memungkinkan Anda menulis kode
yang bebas dari bug tersembunyi dan mudah direfaktor tanpa menimbulkan bug
baru.

> Catatan: Demi kesederhanaan, kami akan menyebut banyak masalah sebagai
> *konkuren* alih-alih lebih tepatnya mengatakan *konkuren dan/atau paralel*.
> Jika buku ini membahas secara khusus tentang konkurensi dan/atau paralelisme,
> kami akan lebih spesifik. Untuk bab ini, silakan ganti secara mental istilah
> *konkuren* dengan *konkuren dan/atau paralel* setiap kali kami menggunakannya.

Banyak bahasa bersifat dogmatis mengenai solusi yang mereka tawarkan untuk
menangani masalah konkuren. Misalnya, Erlang memiliki fungsionalitas yang elegan
untuk konkurensi message-passing, tetapi hanya memiliki cara yang kurang jelas
untuk berbagi state antar thread. Mendukung hanya sebagian dari solusi yang
mungkin merupakan strategi yang masuk akal untuk bahasa tingkat tinggi, karena
bahasa tingkat tinggi menjanjikan manfaat dari melepaskan sebagian kendali demi
mendapatkan abstraksi. Namun, bahasa tingkat rendah diharapkan menyediakan solusi
dengan performa terbaik dalam situasi apa pun dan memiliki lebih sedikit
abstraksi di atas perangkat keras. Oleh karena itu, Rust menawarkan beragam
alat untuk memodelkan masalah dengan cara apa pun yang sesuai dengan situasi dan
kebutuhan Anda.

Berikut adalah topik-topik yang akan kita bahas dalam bab ini:

* Cara membuat thread untuk menjalankan beberapa bagian kode pada waktu yang
  bersamaan
* Konkurensi *message-passing*, di mana channel mengirimkan pesan antar thread
* Konkurensi *shared-state*, di mana beberapa thread memiliki akses ke suatu
  bagian data
* Trait `Sync` dan `Send`, yang memperluas jaminan konkurensi Rust ke tipe yang
  didefinisikan pengguna serta tipe yang disediakan oleh pustaka standar
