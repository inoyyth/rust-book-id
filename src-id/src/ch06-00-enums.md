# Enum dan Pencocokan Pola

Dalam bab ini, kita akan membahas *enumerasi*, yang juga sering disebut
*enum*. Enum memungkinkan Anda mendefinisikan sebuah tipe dengan menyebutkan
daftar *varian* yang mungkin dimilikinya. Pertama, kita akan mendefinisikan
dan menggunakan enum untuk menunjukkan bagaimana enum dapat menyandikan makna
bersamaan dengan data. Berikutnya, kita akan mengeksplorasi sebuah enum yang
sangat berguna, bernama `Option`, yang menyatakan bahwa sebuah nilai dapat
berupa sesuatu atau tidak ada apa-apa. Kemudian kita akan melihat bagaimana
pencocokan pola dalam ekspresi `match` memudahkan kita menjalankan kode yang
berbeda untuk nilai enum yang berbeda. Terakhir, kita akan membahas bagaimana
konstruk `if let` menjadi idiom lain yang praktis dan ringkas untuk menangani
enum dalam kode Anda.
