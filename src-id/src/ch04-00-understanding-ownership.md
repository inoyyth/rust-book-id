# Memahami Ownership

Ownership adalah fitur paling unik di Rust dan memiliki implikasi mendalam
terhadap bagian lain dari bahasa ini. Fitur ini memungkinkan Rust untuk
memberikan jaminan keamanan memori tanpa memerlukan garbage collector, sehingga
penting untuk memahami cara kerja ownership. Dalam bab ini, kita akan membahas
ownership serta beberapa fitur terkait: borrowing, slice, dan cara Rust menyusun
data di dalam memori.
