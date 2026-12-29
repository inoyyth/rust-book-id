# Tugas Akhir: Membangun Server Web Multithreaded

Ini adalah perjalanan yang panjang, tetapi kita telah mencapai akhir buku ini.
Pada bab ini, kita akan membangun satu proyek lagi bersama-sama untuk
mendemonstrasikan beberapa konsep yang telah kita bahas di bab-bab terakhir,
sekaligus mengulas kembali beberapa pelajaran sebelumnya.

Untuk tugas akhir kita, kita akan membuat sebuah server web yang mengatakan
“hello” dan terlihat seperti Gambar 20-1 di peramban web.

![halo dari rust](img/trpl20-01.png)

<span class="caption">Gambar 20-1: Proyek akhir bersama kita</span>

Berikut adalah rencana kita untuk membangun server web tersebut:

1. Mempelajari sedikit tentang TCP dan HTTP.
2. Mendengarkan koneksi TCP pada sebuah soket.
3. Mengurai sejumlah kecil permintaan HTTP.
4. Membuat respons HTTP yang tepat.
5. Meningkatkan throughput server kita dengan thread pool.

Sebelum memulai, kami perlu menyebutkan satu hal: metode yang akan kita gunakan
bukanlah cara terbaik untuk membangun server web dengan Rust. Anggota komunitas
telah menerbitkan sejumlah crate siap produksi yang tersedia di
[crates.io](https://crates.io/) yang menyediakan implementasi server web dan
thread pool yang lebih lengkap daripada yang akan kita bangun. Namun, tujuan
kami di bab ini adalah membantu Anda belajar, bukan mengambil jalan pintas.
Karena Rust adalah bahasa pemrograman sistem, kita dapat memilih tingkat
abstraksi yang ingin kita gunakan dan dapat turun ke tingkat yang lebih rendah
daripada yang dimungkinkan atau praktis di bahasa lain. Oleh karena itu, kita
akan menulis server HTTP dasar dan thread pool secara manual sehingga Anda
dapat mempelajari ide dan teknik umum di balik crate yang mungkin Anda gunakan
di masa mendatang.
