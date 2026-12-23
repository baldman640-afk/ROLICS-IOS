ROLICS iOS - Classic 2011 Edition

Isi proyek:
- www/index.html: website ROLICS versi navigasi fixed yang sudah berhasil.
- package.json: dependensi Capacitor.
- capacitor.config.json: identitas aplikasi dan konfigurasi iOS.

PENTING:
Ini adalah proyek sumber aplikasi, BUKAN file IPA yang sudah ditandatangani.
File IPA harus dibangun dan ditandatangani untuk perangkat iOS. Proses build iOS memerlukan Xcode pada Mac atau layanan build cloud yang mendukung iOS signing.

Build di Mac:
1. Install Node.js dan Xcode.
2. Buka Terminal di folder proyek.
3. Jalankan: npm install
4. Jalankan: npx cap add ios
5. Jalankan: npx cap sync ios
6. Jalankan: npx cap open ios
7. Di Xcode, pilih signing team dan perangkat, lalu build/archive.

Untuk iPad tanpa Mac:
Unggah folder proyek ke repositori Git, lalu gunakan layanan build cloud iOS yang mendukung Capacitor dan Apple code signing. Kamu tetap perlu mengatur signing/provisioning yang valid. Jangan berikan password Apple ID kepada pihak yang tidak dipercaya.

Catatan:
- Proyek ini menggunakan HTML lokal yang dibundel ke dalam aplikasi.
- Fitur yang membutuhkan server eksternal/internet tetap memerlukan koneksi internet.
- Akun demo yang disimpan di browser tidak otomatis menjadi akun online lintas perangkat.
