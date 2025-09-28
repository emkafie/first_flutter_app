# Tugas Pemrograman Mobile - Codelab05

## Nama: Farrel Muchammad Kafie
## NIM : 2341720176

Tugas codelab05 "My_First_App"

![This is an alt text.](/images/01.png)
> Tampilan awal aplikasi, menampilkan kata acak

![This is an alt text.](/images/02.gif)
> Interaksi tombol Next, kata acak berubah setiap kali tombol ditekan.

![This is an alt text.](/images/03.gif)
> Interaksi tombol Next, setelah center the UI

![This is an alt text.](/images/04.gif)
> Interaksi dengan tombol like, namun belum bisa untuk navigasi ke halaman favorite

![This is an alt text.](/images/05.gif)
> Responsivitas NavigationRail, berubah menjadi extended saat lebar layar cukup besar.

![This is an alt text.](/images/06.gif)
> Interaksi keseluhuran tombol like, next. dan menampilkan yang difavoritkan dengan navigasi ke halaman favorite



1. **State Management dengan Provider**
   - Menggunakan `ChangeNotifierProvider` untuk membungkus aplikasi dan menyediakan state global (`MyAppState`).
   - State utama meliputi kata acak (`current`), daftar favorit (`favorites`), dan fungsi untuk mendapatkan kata baru serta toggle favorit.

2. **Navigasi dengan NavigationRail**
   - Menambahkan navigasi dua halaman: Home dan Favorites menggunakan `NavigationRail`.
   - Navigasi ini responsif terhadap lebar layar (extended jika >= 600px).

3. **Halaman Generator Kata**
   - Halaman utama (`GeneratorPage`) menampilkan kata acak dan dua tombol: Like (menambah/menghapus favorit) dan Next (mengambil kata baru).
   - Komponen `BigCard` digunakan untuk menampilkan kata dengan desain card besar.

4. **Halaman Favorit**
   - Halaman kedua (`FavoritesPage`) menampilkan daftar kata yang sudah difavoritkan.
   - Jika belum ada favorit, muncul pesan "No favorites yet.".

5. **Penggunaan Package**
   - Menggunakan package `english_words` untuk kata acak dan `provider` untuk state management.
