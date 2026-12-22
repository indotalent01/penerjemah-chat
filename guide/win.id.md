Perlu Windows 10 atau 11, dan browser Chrome atau Edge. Sekitar 5 menit.

## Siapkan layanan terjemahan (pilih satu)

- **Kode aktivasi**: 10 huruf dan angka dari kami. Berlaku 3 hari, sekali pakai, satu kode untuk satu komputer.
- **Key relay**: key yang kami kirim. Alamat dan model sudah terisi di aplikasi, cukup isi key. Jangan berikan ke orang lain.
- **API key Gemini sendiri**: buka [aistudio.google.com/apikey](https://aistudio.google.com/apikey), masuk dengan akun Google, klik "Create API key", lalu salin. Jangan berikan ke orang lain.

## Langkah 1: Unduh dan ekstrak

1. Unduh paket Windows.
2. Di folder Downloads, klik kanan file itu, pilih "Extract All" (Ekstrak Semua).
3. Simpan folder hasilnya di tempat tetap, misalnya `C:\penerjemah-chat`.

> Setelah terpasang, jangan pindahkan, ganti nama, atau hapus folder ini. Kalau dihapus, penerjemah berhenti bekerja.

## Langkah 2: Buka halaman ekstensi

Ketik di bilah alamat browser, lalu tekan Enter:

- Chrome: `chrome://extensions`
- Edge: `edge://extensions`

## Langkah 3: Aktifkan "Mode developer"

Di Chrome, tombolnya di kanan atas. Di Edge, di sebelah kiri halaman.

![Aktifkan Mode developer](win-ext-off-id.png)

## Langkah 4: Masukkan foldernya

1. Klik "Muat yang belum dibuka" (dalam bahasa Inggris: "Load unpacked").
2. Pilih folder dari Langkah 1, lalu klik "Pilih Folder".

![Klik Muat yang belum dibuka](win-ext-dev-id.png)

Kalau muncul ikon hijau 「译」 dan tombol di kanan bawahnya biru, berarti sudah terpasang.

![Sudah terpasang](win-ext-done-id.png)

> Kalau muncul pesan file manifes tidak ada, foldernya salah. Pilih folder yang langsung berisi `manifest.json`.

## Langkah 5: Atur bahasa dan layanan terjemahan

Halaman pengaturan terbuka otomatis. Kalau tidak, klik ikon puzzle di kanan atas browser, lalu "Penerjemah Chat" (atau 「聊天翻译助手」).

1. **Bahasa saya**: pilih Bahasa Indonesia.
2. **Layanan terjemahan**: isi kode 10 karakter, atau pilih "API key Gemini (Google) milik sendiri" lalu tempel key Anda. Untuk key relay dari kami, pilih "Key relay (alamat dan model sudah terisi)" dan cukup isi key.
3. Klik "Simpan dan tes". Kalau muncul tulisan hijau "Siap dipakai", sudah beres.

![Halaman pengaturan](win-options-id.png)

## Langkah 6: Mulai pakai

Buka [web.whatsapp.com](https://web.whatsapp.com), masuk dengan memindai kode QR dari HP (kalau sudah terbuka, tekan F5), lalu buka sebuah chat.

![Dipakai di chat](win-chat-id.png)

- **Membaca**: terjemahan hijau muncul di bawah pesan.
- **Mengirim**: tulis bahasa Indonesia, tekan Enter, yang terkirim bahasa Mandarin.
- **Kirim apa adanya**: Alt + Enter.
- **Lihat dulu**: klik "Pratinjau". Enter menampilkan terjemahan, Enter sekali lagi untuk kirim.
- **Chat ini tidak perlu diterjemahkan**: klik tombol jeda.

## Pertanyaan umum

### Saya tekan Enter, tapi pesan terkirim tanpa diterjemahkan?

Kalau lawan bicara belum memakai Mandarin, pesan dikirim apa adanya. Klik "Terjemahkan" untuk menerjemahkan chat itu. Periksa juga apakah chat sedang dijeda.

### Kalau terjemahan gagal, apakah pesan tetap terkirim?

Tidak. Tulisan Anda tetap ada di kotak pesan, dan alasannya ditampilkan.

### Muncul "API key salah" atau "Kode salah"?

Key: salin ulang, tanpa spasi di depan atau belakang. Kode: tidak berlaku lagi setelah 3 hari atau setelah dipakai. Minta kode baru kepada kami.

### Sudah terpasang tapi tidak ada reaksi?

Tekan F5 di WhatsApp Web. Kalau belum bisa, buka pengaturan, klik "Simpan dan tes", dan baca pesannya.

### Browser meminta menonaktifkan ekstensi mode developer?

Tutup saja pesannya. Jangan klik "Nonaktifkan".

### Bagaimana cara memperbarui?

Unduh paket baru, ekstrak, lalu timpa isi folder lama. Buka halaman ekstensi, klik panah melingkar di kartu ekstensi, lalu muat ulang WhatsApp Web.

**Jangan klik "Hapus"**: menghapus ekstensi juga menghapus key dan riwayat terjemahan. Jika hanya menimpa file, key, pengaturan, dan riwayat tetap ada. Pengecualian hanya untuk pembaruan dari 0.2.1 ke 0.2.2: kode atau key perlu diisi sekali lagi. Pembaruan berikutnya tidak perlu.

Daftar singkatan dan slang Indonesia sudah tersedia di dalam ekstensi dan diperbarui otomatis lewat internet.

### Bagaimana cara menghapus?

Klik "Hapus" di halaman ekstensi, lalu hapus foldernya.

### Ke mana isi chat saya dikirim?

Teks yang diterjemahkan dikirim ke layanan yang Anda pilih: dengan kode aktivasi, melalui server kami dan model AI penerjemah (kami hanya mencatat jumlah terjemahan, pemakaian, dan nama komputer, tidak menyimpan isi pesan); dengan key relay, ke server relay (api.vv666.ai) dan model AI di belakangnya; dengan key Gemini sendiri, langsung ke Google. Pada kuota gratis Google, isinya mungkin dipakai Google untuk meningkatkan produknya. Riwayat terjemahan dan key hanya disimpan di komputer Anda.

### Apakah aplikasi ini mengirim pesan sendiri?

Tidak. Pesan hanya terkirim saat Anda menekan Enter atau klik kirim.

Aplikasi ini bukan produk resmi WhatsApp.
