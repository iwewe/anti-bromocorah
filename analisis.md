# Catatan Analisis Kode

## Gambaran Umum
- Repositori menyediakan skrip Lua `anti_ddos_challenge.lua` untuk proteksi DDoS berbasis Nginx/OpenResty. Konfigurasi utama berada pada tabel `localized.anti_ddos_table` yang berisi batas koneksi, rate limit, filter slowloris, dan aturan header Range yang dapat diaktifkan per-domain/path melalui regex pertama pada entri tabel.【F:anti_ddos_challenge.lua†L171-L218】

## Observasi Teknis
- Skrip memanfaatkan beberapa `lua_shared_dict` untuk pencatatan permintaan, daftar blokir, penghitung serangan, dan pelacak kegagalan puzzle JavaScript. Penggunaan shared dict ini membutuhkan deklarasi pada blok `http` di konfigurasi Nginx/OpenResty dan menjadi prasyarat agar fitur rate limit dan mode serangan bekerja stabil.【F:anti_ddos_challenge.lua†L156-L166】
- Pengaturan default menetapkan jendela 5 detik dengan maksimal 60 permintaan sebelum memblokir IP selama 24 jam dan mengembalikan status 444. Ada pula batas ukuran permintaan (min 40 byte, maks 1 MB) serta pemeriksaan slowloris (Content-Length minimum, timeout permintaan, dan batas header `Connection`).【F:anti_ddos_challenge.lua†L183-L205】
- Perlindungan header `Range` disiapkan dalam mode blacklist dengan contoh aturan yang memblokir permintaan multi-segmen untuk tipe konten teks serta batas jumlah segmen yang diizinkan. Kode menyertakan template whitelist/blacklist lain yang dapat diaktifkan sesuai kebutuhan.【F:anti_ddos_challenge.lua†L206-L218】
- Fungsi `check_system` dapat mengeksekusi perintah sistem (`os.execute`) saat alamat IP diblokir, bergantung pada konfigurasi tabel anti-DDoS. Kemampuan ini memberi fleksibilitas (mis. menambah aturan firewall), tetapi berpotensi disalahgunakan jika perintah yang diisikan tidak divalidasi dengan ketat atau jika variabel IP dapat dimanipulasi. Idealnya, fitur ini dinonaktifkan atau dibatasi pada daftar perintah yang aman.【F:anti_ddos_challenge.lua†L2917-L2948】

## Catatan Instalasi
- Skrip `install_bilingual.sh` melakukan instalasi dependensi melalui `apt-get`, menyalin skrip Lua ke `/usr/share/nginx/anti_ddos/`, serta menghasilkan snippet `anti_ddos.conf` di `/etc/nginx/snippets/` dengan ukuran `lua_shared_dict` yang bisa diatur. Ini terjadi sebelum injeksi konfigurasi sehingga jalur dan izin file sudah disiapkan.【F:install_bilingual.sh†L104-L118】
- Deteksi layanan menggunakan `systemctl` untuk mencari unit Nginx atau OpenResty, dengan opsi memasang OpenResty jika belum tersedia. Hal ini memudahkan setup tetapi menambahkan ketergantungan pada akses paket dan jaringan saat instalasi.【F:install_bilingual.sh†L119-L131】
- Penyisipan proteksi dilakukan via fungsi injeksi: untuk Debian/Ubuntu skrip menambahkan `include snippets/anti_ddos.conf;` pada blok server (mode global) atau membuat blok `location` khusus (mode location) sebelum menjalankan `nginx -t` dan `systemctl reload`. Versi OpenResty menambahkan `access_by_lua_file` langsung di blok server dan memastikan deklarasi `lua_shared_dict` tersedia. Proses ini menambah komentar penanda sehingga uninstall dapat melakukan rollback lebih mudah.【F:install_bilingual.sh†L151-L199】

## Pemeliharaan & Uninstall
- Skrip `uninstall_bilingual.sh` menyediakan rollback dengan opsi restore berkas `.bak` atau sekadar menghapus injeksi bertanda untuk Debian/Ubuntu maupun OpenResty, lalu mencoba `nginx -t` atau `openresty -t` diikuti reload layanan. Ada pula mode `--purge` yang menghapus snippet `anti_ddos.conf`, skrip Lua terinstal, dan direktori penunjangnya apabila kosong.【F:uninstall_bilingual.sh†L52-L80】

## Rekomendasi Tindak Lanjut
- Tinjau kembali default yang agresif (blokir 24 jam) agar sesuai dengan pola trafik nyata; pertimbangkan parameterisasi lewat konfigurasi eksternal untuk meminimalkan perubahan kode.
- Jika fitur eksekusi perintah eksternal dibutuhkan, batasi pada whitelist perintah atau gunakan wrapper yang memvalidasi input untuk mencegah injeksi perintah.
- Dokumentasikan dependensi shared dict di README konfigurasi server sehingga operator tidak lupa menambahkannya pada `nginx.conf`.
