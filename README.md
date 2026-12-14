# MyMinimalist Habit

Penjejak habit harian untuk lima tonggak hidup: Fitness (Sihat), Finance (Wang), Faith (Iman), Family (Sosial) dan Fulfillment (Makna).

Semua data disimpan pada telefon anda. Tiada akaun, tiada internet diperlukan.

## Cara dapatkan APK (percuma, tanpa pasang apa-apa)

GitHub akan membina APK untuk anda. Buat langkah ini di komputer, atau di telefon dengan pelayar dalam mod "Desktop site".

1. Buat akaun percuma di https://github.com
2. Tekan **New repository**, namakan `myminimalist-habit`, pilih **Public**, tekan **Create repository**.
3. Nyahzip fail ini. Dalam halaman repository, tekan **uploading an existing file**, seret SEMUA isi folder (termasuk folder `www` dan `.github`), kemudian tekan **Commit changes**.
4. Buka tab **Actions**. Jika tiada aliran kerja bernama **Bina APK**, folder `.github` tidak ikut naik. Betulkan begini:
   - Tekan **Add file > Create new file**.
   - Pada kotak nama, taip tepat: `.github/workflows/build-apk.yml`
   - Buka fail `build-apk-workflow.txt` daripada zip ini, salin semua isinya, tampal dalam kotak besar, kemudian tekan **Commit changes**.
5. Tunggu kira-kira 5 hingga 8 minit sehingga Actions menunjukkan tanda hijau.
6. Buka bahagian **Releases** (di sebelah kanan halaman repository). Muat turun `MyMinimalist-Habit.apk` ke telefon.
7. Buka fail APK itu. Jika Android bertanya, benarkan **Install unknown apps** untuk pelayar anda, kemudian pasang.

Jika build gagal (tanda merah), buka butirannya dan hantar mesej ralat kepada Claude.

## Cara alternatif: Android Studio

1. Pasang Node.js 20 dan Android Studio.
2. Dalam folder ini jalankan: `npm install`, `npx cap add android`, `npx cap sync android`, `npx cap open android`.
3. Dalam Android Studio pilih **Build > Build APK(s)**.

## Sandaran data

Data hanya ada pada telefon. Jika anda nyahpasang app, data hilang. Guna butang **Sandaran** dalam app untuk menyalin teks sandaran, dan **Pulihkan** untuk memasukkannya semula, contohnya selepas tukar telefon.

## Mengubah app

Semua kod app ada dalam `www/index.html`. Selepas ubah, naikkan fail itu ke GitHub dan APK baharu akan dibina semula secara automatik.
