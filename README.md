# Tic Tac Toe — Donz Games

Game Tic Tac Toe untuk Android dengan tampilan modern ala game: splash screen, koin, toko, level, pencapaian, dan efek suara penuh. Dibuat **ringan**: tanpa library tambahan, tanpa file audio, dan APK-nya kecil.

## Fitur

- **Splash screen** animasi dengan loading bar
- **Lawan komputer** dengan 3 level: Mudah, Sedang, Sulit (Sulit memakai minimax, jadi tidak bisa dikalahkan)
- **Mode 2 pemain** di satu HP
- **Koin**: menang +10 / +20 / +40 sesuai level, seri +5, kalah +2
- **Level dan XP**: naik level memberi bonus 25 koin
- **Hadiah harian** dengan bonus streak
- **Toko**: 6 set simbol (X/O, hati/bintang, api/es, tengkorak/hantu, kucing/anjing, mahkota/permata) dan 4 tema warna
- **Undo** (5 koin) dan **Petunjuk** (10 koin)
- **Pencapaian** dengan hadiah koin dan **statistik** permainan
- **Suara penuh**: efek tap, X, O, menang, kalah, seri, koin, plus musik latar
- **Getar**, confetti, dan animasi kotak pemenang
- Ikon **Font Awesome 6** dan font **Poppins**
- Pengaturan suara, musik, dan getar
- Progres tersimpan otomatis di perangkat

## Kenapa ringan

- Satu Activity berisi `WebView`, game ditulis dengan HTML/CSS/JS
- Tidak ada dependency AndroidX atau library lain
- Semua suara dibuat langsung oleh synth WebAudio, tanpa file audio
- Aset hanya satu font ikon (sekitar 150 KB) dan dua font Poppins
- Animasi memakai CSS saja, tanpa blur berat

## Struktur project

```
.
├── settings.gradle
├── build.gradle
├── gradle.properties
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/donz/tictactoe/MainActivity.java
        ├── res/                  # tema dan ikon launcher
        └── assets/
            └── index.html        # seluruh game (UI, logika, suara)
```

Folder `assets/fa/` dan `assets/fonts/` **tidak ada di repo**. Keduanya diunduh otomatis oleh GitHub Actions saat build.

## Build APK lewat GitHub Actions

1. Upload isi project ini ke repo GitHub (atau taruh file `.zip`-nya di root repo, workflow akan meng-unzip sendiri).
2. Buka tab **Actions**, pilih **Donz APK Builder**, lalu klik **Run workflow**.
3. Setelah selesai, unduh APK dari bagian **Artifacts** dengan nama `Donz-APK`.

Workflow memakai JDK 17, Gradle 8.9, dan Android SDK 34. Step unduh font bersifat wajib: kalau gagal, build ikut gagal, supaya tidak ada APK dengan ikon kosong.

## Build manual

Butuh JDK 17 dan Android SDK 34.

```bash
# unduh aset web dulu
A=app/src/main/assets
mkdir -p $A/fa/css $A/fa/webfonts $A/fonts
FA=https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2
curl -fsSL $FA/css/all.min.css -o $A/fa/css/all.min.css
curl -fsSL $FA/webfonts/fa-solid-900.woff2 -o $A/fa/webfonts/fa-solid-900.woff2
B=https://github.com/google/fonts/raw/main/ofl/poppins
curl -fsSL $B/Poppins-SemiBold.ttf -o $A/fonts/poppins-semibold.ttf
curl -fsSL $B/Poppins-Bold.ttf -o $A/fonts/poppins-bold.ttf

# build
gradle assembleDebug
```

Hasilnya ada di `app/build/outputs/apk/debug/`.

## Kustomisasi

| Yang ingin diubah | Di mana |
|---|---|
| Nama app | `android:label` di `AndroidManifest.xml` |
| Package ID | `applicationId` di `app/build.gradle` |
| Ikon launcher | `res/drawable/ic_launcher.xml` |
| Harga dan skin toko | array `SK` dan `TH` di `index.html` |
| Reward koin | fungsi `end()` di `index.html` |
| Pencapaian | array `A` di `index.html` |
| Warna | variabel CSS di `body` pada `index.html` |

## Teknologi

Android (Java, WebView) · HTML/CSS/JavaScript · WebAudio API · Font Awesome 6 · Poppins

## Lisensi

Kode project ini bebas dipakai dan diubah. Font Awesome Free berlisensi [CC BY 4.0 / SIL OFL / MIT](https://fontawesome.com/license/free) dan Poppins berlisensi [SIL OFL](https://github.com/google/fonts/blob/main/ofl/poppins/OFL.txt).
