# YMOR V3.7.6.5 — Auralys Video UI

## Perubahan dari video referensi
- Beranda mempertahankan pola sapaan besar tanpa bilah atas, Speed Dial dua kolom dengan cover di kiri, kartu streak, chip suasana, rak Lanjutkan, mini-player, dan navigasi melayang.
- Halaman Kamu ditata ulang: sapaan, streak pribadi, kelompok Aktivitas Musik, Akun, Pengaturan & layanan, dan lagu terbaru. Tombol Kenali Lagu dan Ekualiser mengarah ke fitur internal yang telah tersedia.
- Semua permukaan YMOR yang memakai `liquidGlass` sekarang memiliki fallback transparan dan rim/refleksi yang konsisten. Blur latar asli digunakan bila tersedia dan mode ringan tidak memaksa perekaman layar.
- Speed Dial memiliki animasi tekan spring dan ripple; chip mood menggunakan permukaan kaca saat Efek glass aktif.
- Mini-player dan dock navigasi memakai tint kaca abu-abu netral.
- Ditambahkan 8 warna: Lavender, Sunset, Ice Blue, Lime, Navy, Peach, Burgundy, Silver. Total 25 preset warna; gaya palet yang sudah ada tetap tersedia.

## Batasan yang perlu diketahui
- Video memperlihatkan Beranda, tab Kamu, navigasi, dan bagian penggunaan aplikasi. Video tidak memperlihatkan editor video CapCut, sehingga editor tidak diubah berdasarkan dugaan dari video ini.
- Blur latar native mengikuti dukungan Android dan mode ringan. Pada perangkat/konfigurasi yang tidak menyediakan blur native, efek memakai tint transparan, kilap, dan rim sebagai fallback; tampilannya tetap seragam tetapi bukan blur latar asli.
- Font proyek belum dibundel ulang. Tampilan memakai font sans-serif sistem yang tersedia pada perangkat. Nama font yang dekat dengan contoh: Inter ExtraBold/Black.
- APK tidak berhasil dikompilasi pada lingkungan penyusunan paket karena wrapper Gradle 9.8.2 memerlukan unduhan dari services.gradle.org dan DNS host tersebut gagal. Jalankan GitHub Actions untuk kompilasi final.
- Source dan XML diperiksa secara statis; ini bukan pengganti build Kotlin/Android atau uji langsung di perangkat.

## Keamanan
Source upstream memiliki konfigurasi API pada beberapa fitur AI. Jangan unggah repository menjadi publik sebelum memeriksa dan membatasi kunci API tersebut. Jangan menaruh kunci rahasia di source publik.


## Perbaikan native build V3.7.6.5
- Menambahkan `CMAKE_SUPPRESS_REGENERATION=ON` pada konfigurasi CMake libopus. Task Gradle selalu menghapus dan membuat ulang direktori build native, sehingga pemeriksaan regenerasi otomatis tidak diperlukan.
- Workflow menormalkan timestamp sumber JNI dan input CMake/NDK ke waktu runner untuk menghindari input yang dianggap selalu lebih baru daripada `build.ninja`.
- Metadata `.git` untuk libopus dipertahankan sampai CMake selesai membaca tag v1.5.2; `.git` metroproto tetap dihapus.
- Peringatan `WRITE_EXTERNAL_STORAGE` duplikat pada manifest tidak menyebabkan kegagalan di log ini dan tidak diubah dalam patch.

Log yang ditangani: `ninja: error: manifest 'build.ninja' still dirty after 100 tries, perhaps system time is not set` pada task `:opusDecoder:buildOpusJni`.

Patch ini mengatasi loop regenerasi yang terlihat pada log, tetapi belum dianggap build sukses sebelum workflow GitHub selesai dan artifact APK terunggah.
