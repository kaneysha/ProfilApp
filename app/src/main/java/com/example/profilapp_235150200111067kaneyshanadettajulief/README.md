Aplikasi ini menampilkan nama, NIM, dan deskripsi. Ada juga 
tombol untuk follow dan unfollow. SetContent berfungsi untuk 
mengatur konten. Column berarti konten dibuat dengan bentuk
kolom-kolom ke bawah. Kolom diatur sehingga kontennya berada
di tengah secara horizontal. Modifier digunakan untuk mengatur
agar isi mengisi penuh halaman dan memberi padding di semua 
sisi. Dalam fungsi ini terdapat gambar dan isi. Gambar diambil 
dari folder res > drawable. Modifier digunakan untuk mengatur 
ukuran dan bentuk gambar. Pada bagian teks, terdapat spacer di
atas dan bawah teks untuk memberikan jarak dengan gambar dan
tombol. Konten memanggil tombol follow.

Fungsi FollowButton digunakan untuk mem-follow atau unfollow.
Menggunakan remember untuk menyimpan state isFollowed agar 
nilainya tetap diingat dan jika berubah maka UI akan langsung
diperbarui. Tombol digunakan untuk mengganti status follow dan
menampilkan "unfollow" jika isFollow bernilai true dan "follow" 
jika isFollowed bernilai false. 

Jetpack Compose menggunakan pendekatan deklaratif sehingga 
lebih simpel dibandingkan XML layout. UI ditulis langsung 
dengan Kotlin tanpa file layout terpisah. Kode lebih ringkas, 
mudah dipelihara, dan mempercepat proses pengembangan.