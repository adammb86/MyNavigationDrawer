# MyNavigationDrawer

Demo Navigation Drawer di Android (Java): menu samping dengan foto dan identitas pengguna.

## Yang bisa dicoba

- Geser layar dari kiri atau ketuk ikon menu untuk membuka menu samping.
- Ketuk salah satu menu untuk menutupnya lagi. Menunya belum diberi halaman tujuan.

## Isi proyek

- `MyNavigationDrawer.java`: mengatur menu samping dan memuat foto profil dengan Glide
- `res/menu/activity_my_navigation_drawer_drawer.xml`: daftar menu
- `res/layout/nav_header_my_navigation_drawer.xml`: bagian atas menu dengan foto dan nama

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.0.3 (API 15) ke atas
- Koneksi internet saat aplikasi dipakai

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MyNavigationDrawer.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MyNavigationDrawer
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
