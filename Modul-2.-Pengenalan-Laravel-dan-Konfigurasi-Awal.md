# **Pendahuluan**
Pada praktikum kali ini kita akan fokus melakukan instalasi dan setup seluruh kebutuhan untuk memulai belajar pemrograman php dengan framework Laravel. Mulai dari install XAMPP, Composer, sampai install sebuah project Laravel. Kegiatan ini dilakukan agar mahasiswa siap untuk belajar Laravel dengan komputer / laptop masing-masing.

# **Konfigurasi Awal Aplikasi**
### Install dan Jalankan Xampp
1. Download XAMPP pada link berikut: [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html)

2. Jalankan installer 

3. Jalankan XAMPP Control Panel seperti berikut ini :

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/f3c62951-f524-4f1c-bca8-be3901235569)

4. Jalankan PHPMyAdmin (MySQL Client) dengan mengakses URL pada browser: [http://localhost/phpmyadmin](http://localhost/phpmyadmin)

### Install dan Jalankan Visual Studio Code
1. Download Visual Studio Code pada link berikut: [https://code.visualstudio.com/download](https://code.visualstudio.com/download)

2. Jalankan Visual Studio Code

3. Install **Laravel Extension Pack** seperti berikut ini :

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/47f6567f-118f-480d-be1e-c2248484223e)

### Install dan Jalankan Composer
1. Download Composer pada link berikut: [https://getcomposer.org/download/](https://getcomposer.org/download/) (bagian Windows Installer)

2. Jalankan installer

3. Buka **Command Prompt** kemudian jalankan perintah **composer** untuk memastikan proses instalasi telah berhasil.

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/149949d0-ae2f-449c-ae01-2b92b0ddadf3)

### Install dan Jalankan Project Laravel ( Via Composer )
1. Jika komputer Anda sudah terinstal **PHP** dan **Composer**, Anda dapat membuat proyek Laravel baru dengan menggunakan **Composer** secara langsung.

2. Setelah aplikasi dibuat, Anda dapat memulai Local Development Server Laravel menggunakan perintah serve dari Artisan CLI:

    ```
    composer create-project laravel/laravel example-app
    ```

    ```
    cd example-app
    ```

    ```
    php artisan serve
    ```

### Install dan Jalankan Project Laravel ( Via Laravel Installer )
1. Anda dapat menginstal Laravel Installer sebagai global Composer dependency.

    ```
    composer global require laravel/installer
    ```

    ```
    laravel new example-app
    ```

    ```
    cd example-app
    ```

    ```
    php artisan serve
    ```

2. Pastikan untuk menempatkan direktori **/bin** Composer di seluruh sistem di **$PATH** Anda agar eksekusi **laravel** dapat ditemukan oleh sistem Anda. Direktori ini ada di lokasi yang berbeda berdasarkan sistem operasi Anda.

    > **macOS :** $HOME/.composer/vendor/bin

    > **Windows :** %USERPROFILE%\AppData\Roaming\Composer\vendor\bin

    > **GNU / Linux Distributions :** $HOME/.config/composer/vendor/bin **or** $HOME/.composer/vendor/bin

# **Tugas !!!**
1. Praktekkan seluruh poin praktikum yang ada di atas secara **INDIVIDU**.
2. Dokumentasikan hasil praktikum tersebut **(screenshot proses dan hasil instalasi)** dalam bentuk Laporan Praktikum.
3. Kumpulkan Laporan Praktikum yang telah dibuat di dalam praktikum via E-Learning dalam format **.pdf** paling lambat sebelum jadwal praktikum minggu depan.