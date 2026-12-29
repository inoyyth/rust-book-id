# Menggunakan Struct untuk Menyusun Data Terkait

Sebuah *struct*, atau *structure*, adalah tipe data kustom yang memungkinkan Anda
mengemas bersama dan memberi nama beberapa nilai terkait yang membentuk sebuah
kelompok yang bermakna. Jika Anda akrab dengan bahasa berorientasi objek,
sebuah *struct* mirip seperti atribut data milik sebuah objek. Di bab ini, kita
akan membandingkan dan membedakan tuple dengan struct untuk membangun pemahaman
dari apa yang sudah Anda ketahui dan menunjukkan kapan struct menjadi cara yang
lebih baik untuk mengelompokkan data.

Kita akan mendemonstrasikan cara mendefinisikan dan membuat instance struct.
Kita akan membahas cara mendefinisikan fungsi terkait (_associated
functions_), khususnya jenis fungsi terkait yang disebut *method*, untuk
menentukan perilaku yang terkait dengan suatu tipe struct. Struct dan enum
(yang dibahas di Bab 6) merupakan blok penyusun untuk membuat tipe baru dalam
domain program Anda agar dapat memanfaatkan sepenuhnya pemeriksaan tipe pada
waktu kompilasi di Rust.
