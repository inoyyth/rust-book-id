# Mengelola Proyek yang Berkembang dengan Packages, Crates, dan Modul

Saat Anda menulis program yang besar, mengorganisasi kode Anda menjadi semakin
penting. Dengan mengelompokkan fungsionalitas terkait dan memisahkan kode
dengan fitur yang berbeda, Anda akan memperjelas di mana menemukan kode yang
mengimplementasikan fitur tertentu dan ke mana harus pergi untuk mengubah cara
kerja suatu fitur.

Program yang telah kita tulis sejauh ini berada dalam satu modul di satu file.
Seiring berkembangnya proyek, Anda sebaiknya mengorganisasi kode dengan
memecahnya menjadi beberapa modul dan kemudian beberapa file. Sebuah package
dapat berisi beberapa binary crate dan secara opsional satu library crate.
Seiring berkembangnya package, Anda dapat mengekstrak bagian-bagiannya menjadi
crate terpisah yang menjadi dependensi eksternal. Bab ini membahas semua teknik
tersebut. Untuk proyek yang sangat besar yang terdiri dari sekumpulan package
yang saling terkait dan berkembang bersama, Cargo menyediakan *workspaces*, yang
akan kita bahas di bagian [“Ruang Kerja Cargo”][workspaces]<!-- ignore --> di
Bab 14.

Kami juga akan membahas enkapsulasi detail implementasi, yang memungkinkan Anda
menggunakan kembali kode pada tingkat yang lebih tinggi: setelah Anda
mengimplementasikan suatu operasi, kode lain dapat memanggil kode Anda melalui
antarmuka publiknya tanpa harus mengetahui bagaimana implementasinya bekerja.
Cara Anda menulis kode menentukan bagian mana yang bersifat publik agar dapat
digunakan kode lain dan bagian mana yang merupakan detail implementasi privat
yang Anda miliki hak untuk mengubahnya. Ini adalah cara lain untuk membatasi
jumlah detail yang harus Anda ingat dalam pikiran Anda.

Konsep terkait adalah cakupan (*scope*): konteks bersarang tempat kode ditulis
memiliki sekumpulan nama yang didefinisikan sebagai “berada dalam cakupan.”
Saat membaca, menulis, dan mengompilasi kode, pemrogram dan kompiler perlu
mengetahui apakah nama tertentu di tempat tertentu merujuk pada variabel,
fungsi, struct, enum, modul, konstanta, atau item lainnya dan apa arti item
tersebut. Anda dapat membuat cakupan dan mengubah nama mana yang berada di
dalam atau di luar cakupan. Anda tidak dapat memiliki dua item dengan nama yang
sama dalam cakupan yang sama; tersedia alat untuk menyelesaikan konflik nama.

Rust memiliki sejumlah fitur yang memungkinkan Anda mengelola organisasi kode
Anda, termasuk detail mana yang diekspos, detail mana yang bersifat privat, dan
nama apa saja yang berada di setiap cakupan dalam program Anda. Fitur-fitur
ini, yang terkadang secara kolektif disebut sebagai *sistem modul*, meliputi:

* **Packages:** Fitur Cargo yang memungkinkan Anda membangun, menguji, dan
  berbagi crates
* **Crates:** Pohon modul yang menghasilkan library atau executable
* **Modul** dan **use:** Memungkinkan Anda mengontrol organisasi, cakupan, dan
  privasi jalur (*paths*)
* **Jalur (*Paths*):** Cara menamai suatu item, seperti struct, fungsi, atau
  modul

Dalam bab ini, kita akan membahas semua fitur ini, mendiskusikan bagaimana
mereka berinteraksi, dan menjelaskan cara menggunakannya untuk mengelola
cakupan. Di akhir bab, Anda diharapkan memiliki pemahaman yang kuat tentang
sistem modul dan mampu bekerja dengan cakupan layaknya seorang profesional!

[workspaces]: ch14-03-cargo-workspaces.html
