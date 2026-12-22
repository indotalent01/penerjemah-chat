Perlu macOS 13 ke atas dan WhatsApp untuk Mac. Apple Silicon dan Intel memakai paket yang sama. Sekitar 5 menit.

## Siapkan layanan terjemahan (pilih satu)

- **Kode aktivasi**: 10 huruf dan angka dari kami. Berlaku 3 hari, sekali pakai, satu kode untuk satu komputer.
- **Key relay**: key yang kami kirim. Alamat dan model sudah terisi di aplikasi, cukup isi key. Jangan berikan ke orang lain.
- **API key Gemini sendiri**: buka [aistudio.google.com/apikey](https://aistudio.google.com/apikey), masuk dengan akun Google, klik "Create API key", lalu salin. Jangan berikan ke orang lain.

## Langkah 1: Unduh dan pasang

1. Unduh paket Mac, lalu klik dua kali.
2. Tarik 「聊天翻译助手」 ke folder 「应用程序」 (Applications) di sebelahnya.

## Langkah 2: Membuka pertama kali

Aplikasi ini belum memiliki sertifikasi developer dari Apple, jadi macOS menahannya saat pertama dibuka. Cukup lakukan ini sekali:

1. Di folder Applications, klik dua kali 「聊天翻译助手」. Saat muncul peringatan, klik "Selesai". **Jangan klik "Pindahkan ke Tong Sampah".**
2. Buka Pengaturan Sistem › Privasi & Keamanan, gulir ke bagian Keamanan di paling bawah.
3. Di samping tulisan bahwa 「聊天翻译助手」 diblokir, klik "Tetap Buka".
4. Klik "Tetap Buka" sekali lagi, lalu masukkan kata sandi Mac atau sidik jari.

Setelah terbuka, muncul ikon "Tr" atau 「译」 di bilah menu paling atas.

> Tombol "Tetap Buka" tidak ada? Ulangi langkah 1. Tombol itu hanya muncul selama satu jam setelah aplikasi ditahan.

## Langkah 3: Beri izin Aksesibilitas

Tanpa izin ini, aplikasi tidak bisa membaca pesan WhatsApp.

1. Buka Pengaturan Sistem › Privasi & Keamanan › Aksesibilitas.
2. Aktifkan 「聊天翻译助手」.

## Langkah 4: Atur bahasa dan layanan terjemahan

Klik ikon di bilah menu, pilih "Pengaturan…" (atau 「设置…」).

1. Di "Umum" (「通用」), pada **Bahasa saya** (「我的语言」) pilih Indonesia (「印尼语」). Tampilan langsung berganti ke bahasa Indonesia.
2. Buka "Layanan terjemahan". Punya kode? Isi di "Kode", lalu klik tombol untuk menghubungkan.

![Isi kode](mac-code-id.png)

Memakai key relay dari kami? Pada "Pakai", pilih "Key relay (alamat dan model sudah terisi)", tempel key di "API key", lalu klik "Uji satu kalimat". Alamat dan model tidak perlu diubah.

Memakai API key Gemini sendiri? Pada "Pakai", pilih "Gemini (Google)", tempel key di "API key", lalu klik "Uji satu kalimat".

![Isi API key sendiri](mac-gemini-id.png)

## Langkah 5: Mulai pakai

Buka WhatsApp untuk Mac, lalu buka sebuah chat. Panel terjemahan muncul di sebelah kanan.

![Panel terjemahan](mac-chat-id.png)

- **Membaca**: terjemahan tampil di panel.
- **Mengirim**: tulis bahasa Indonesia di kotak pesan WhatsApp, tekan Enter, yang terkirim bahasa Mandarin.
- **Kirim apa adanya**: ⌥ (Option) + Enter.
- **Chat ini tidak perlu diterjemahkan**: klik tombol jeda di atas panel.

## Pertanyaan umum

### Saya tekan Enter, tapi pesan terkirim tanpa diterjemahkan?

Kalau lawan bicara belum memakai Mandarin, pesan dikirim apa adanya. Klik "Terjemahkan" untuk menerjemahkan chat itu. Periksa juga apakah chat sedang dijeda.

### Kalau terjemahan gagal, apakah pesan tetap terkirim?

Tidak. Tulisan Anda tetap ada di kotak pesan, dan alasannya ditampilkan.

### Muncul "API key salah" atau "Kode salah"?

Key: salin ulang, tanpa spasi di depan atau belakang. Kode: tidak berlaku lagi setelah 3 hari atau setelah dipakai. Minta kode baru kepada kami.

### Panel tidak muncul?

Pastikan izin Aksesibilitas aktif. Kalau sudah aktif, matikan lalu nyalakan lagi, kemudian buka ulang aplikasinya.

### Bagaimana cara memperbarui?

Klik "Tr" di menu bar, lalu pilih keluar. Unduh paket baru, klik dua kali, seret aplikasi ke folder Applications, lalu pilih "Replace". Versi lama tidak perlu dihapus dulu.

Key, pengaturan, riwayat terjemahan, kamus, dan templat tersimpan di komputer ini. Semuanya tetap ada setelah diperbarui dan tidak perlu diisi ulang. Saat versi baru pertama kali dibuka, aplikasi juga membuat cadangan otomatis.

Daftar singkatan dan slang Indonesia sudah tersedia di dalam aplikasi dan diperbarui otomatis lewat internet.

### Bagaimana cara menghapus?

Keluar dari aplikasi, lalu hapus dari Applications.

### Ke mana isi chat saya dikirim?

Teks yang diterjemahkan dikirim ke layanan yang Anda pilih: dengan kode aktivasi, melalui server kami dan model AI penerjemah (kami hanya mencatat jumlah terjemahan, pemakaian, dan nama komputer, tidak menyimpan isi pesan); dengan key relay, ke server relay (api.vv666.ai) dan model AI di belakangnya; dengan key Gemini sendiri, langsung ke Google. Pada kuota gratis Google, isinya mungkin dipakai Google untuk meningkatkan produknya. Riwayat terjemahan dan key hanya disimpan di komputer Anda.

### Apakah aplikasi ini mengirim pesan sendiri?

Tidak. Pesan hanya terkirim saat Anda menekan Enter atau klik kirim.

Aplikasi ini bukan produk resmi WhatsApp.
