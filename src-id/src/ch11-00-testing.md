# Menulis Tes Otomatis

Dalam esainya pada tahun 1972 berjudul “The Humble Programmer,” Edsger W.
Dijkstra mengatakan bahwa “Pengujian program dapat menjadi cara yang sangat
efektif untuk menunjukkan adanya bug, tetapi sama sekali tidak memadai untuk
menunjukkan ketiadaannya.” Itu bukan berarti kita tidak boleh berusaha menguji
sebanyak mungkin!

Kebenaran dalam program kita adalah sejauh mana kode kita melakukan apa yang
kita maksudkan. Rust dirancang dengan tingkat kepedulian yang tinggi terhadap
kebenaran program, tetapi kebenaran adalah hal yang kompleks dan tidak mudah
dibuktikan. Sistem tipe Rust memikul sebagian besar beban ini, tetapi sistem
tipe tidak dapat menangkap semuanya. Oleh karena itu, Rust menyertakan dukungan
untuk menulis tes perangkat lunak otomatis.

Katakanlah kita menulis sebuah fungsi `add_two` yang menambahkan 2 ke angka
apa pun yang diteruskan kepadanya. Tanda tangan (*signature*) fungsi ini
menerima sebuah integer sebagai parameter dan mengembalikan sebuah integer
sebagai hasil. Ketika kita mengimplementasikan dan mengompilasi fungsi
tersebut, Rust melakukan semua pemeriksaan tipe (*type checking*) dan
pemeriksaan pinjaman (*borrow checking*) yang telah Anda pelajari sejauh ini
untuk memastikan bahwa, misalnya, kita tidak meneruskan nilai `String` atau
reference yang tidak valid ke fungsi ini. Namun, Rust *tidak bisa* memeriksa
apakah fungsi ini akan melakukan tepat seperti yang kita maksudkan, yaitu
mengembalikan parameter ditambah 2, alih-alih, katakanlah, parameter ditambah 10
atau parameter dikurangi 50! Di sinilah peran tes.

Kita dapat menulis tes yang menegaskan (*assert*), misalnya, bahwa ketika kita
meneruskan `3` ke fungsi `add_two`, nilai yang dikembalikan adalah `5`. Kita
dapat menjalankan tes-tes ini setiap kali kita membuat perubahan pada kode kita
untuk memastikan perilaku benar yang sudah ada tidak berubah.

Pengujian adalah keterampilan yang kompleks: meskipun kita tidak dapat membahas
setiap detail tentang cara menulis tes yang baik dalam satu bab, kita akan
membahas mekanisme fasilitas pengujian Rust. Kita akan membahas anotasi dan
makro yang tersedia bagi Anda saat menulis tes, perilaku default dan opsi yang
disediakan untuk menjalankan tes Anda, serta cara mengorganisasi tes menjadi tes
unit dan tes integrasi.
