# Eye → Space (Web)

Versi website dari program Python yang semula memakai Tkinter. Algoritma animasi dan rendering berbasis NumPy tetap dijalankan dengan Python melalui Pyodide di browser; bagian jendela Tkinter diganti dengan HTML Canvas.

## Jalankan lokal di Windows

1. Ekstrak folder proyek.
2. Buka PowerShell di folder `eye-to-space-web`.
3. Jalankan salah satu server lokal:

   ```powershell
   py -m http.server 8000
   ```

4. Buka `http://localhost:8000` di Chrome/Edge.

Jangan membuka `index.html` dengan klik dua kali (`file://`), karena browser perlu mengambil `main.py` melalui HTTP.

Tidak perlu menginstal NumPy di Windows. Pyodide memuat runtime Python dan NumPy dari CDN saat halaman dibuka. Koneksi internet diperlukan saat pertama kali memuat.

## Deploy gratis dengan GitHub Pages

1. Buat akun atau login di [GitHub](https://github.com/).
2. Buat repository baru, misalnya `eye-to-space`.
3. Upload `index.html`, `main.py`, dan `README.md` ke root repository.
4. Buka **Settings → Pages**.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu proses deployment selesai. GitHub akan memberikan URL publik, biasanya `https://USERNAME.github.io/eye-to-space/`.
8. Kirim URL tersebut ke siapa pun. Mereka dapat membukanya dari HP atau laptop.

## Catatan

- Saat halaman pertama kali dibuka, browser mengunduh Pyodide dan NumPy. Waktu muat bergantung pada koneksi internet dan perangkat.
- Animasi berjalan di perangkat pengunjung, bukan di server. Performa bergantung pada kemampuan browser/perangkat.
- Karena menggunakan Pyodide CDN, pengunjung membutuhkan koneksi internet saat memuat aplikasi.
- Ini merupakan port browser dari program desktop. Tkinter tidak berjalan di browser; antarmuka jendelanya diganti dengan Canvas, sedangkan fungsi animasinya dipertahankan.
