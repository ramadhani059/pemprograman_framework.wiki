# **Pendahuluan**
Pada praktikum kali ini kita akan melanjutkan belajar tentang Laravel Authentication. Mahasiswa akan mencoba menerapkan fitur login dan lain-lain pada sebuah project laravel. Kegiatan ini dilakukan agar mahasiswa dapat menerapkan fitur authentication untuk mendukung sebuah pengembangan aplikasi web berbasis laravel.

# **Authentication via Laravel UI**
1. Buat project Laravel baru dengan command di bawah ini. Perhatikan kondisi project laravel tersebut pada bagian controllers, views, dan routes nya.

    ```
    composer create-project laravel/laravel laravel-project-name
    ```
2. Kemudian masuk ke project laravel yang baru dibuat.

    ```
    cd laravel-project-name
    ```
3. Install package Laravel UI via composer.

    ```
    composer require laravel/ui
    ```
4. Generate Scafolding Bootstrap dengan fitur Authentication pada project laravel kita. Perhatikan kondisi project laravel tersebut pada bagian controllers, views, dan routes nya.

    ```
    php artisan ui bootstrap --auth
    ```
5. Analisis kondisi project laravel antara **sebelum** dan **sesudah** menjalankan tahapan di atas. Jelaskan pada laporan praktikum!

6. Jalankan project laravel tersebut via browser, akan muncul menu & fitur **login** dan **register** pada halaman welcome.

# **Setup Database**
1. Jalankan service **MySQL** dan **Apache** via control panel **XAMPP**.

2. Buat database dengan name **"laravel_auth"** via **PhpMyAdmin**.

3. Buka file **.env** dan atur dan sesuaikan value variabel **DB_DATABASE, DB_USERNAME, DB_PASSWORD**.

4. Lakukan laravel migration.

    ```
    php artisan migrate
    ```

# **Menjalankan Fitur Register dan Login**
1. Jalankan project laravel via browser dan coba fitur **Register** untuk membuat akun user baru pada sistem.

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/8e3923ab-956a-4597-8690-c391918a526d)

2. Coba fitur **Login** menggunakan akun user yang baru saja dibuat.

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/ef0d7740-c08f-41f9-bf9f-18b51e31aad3)

3. Analisis alur program ketika menjalankan fitur login dan register. Bagaimana hubungan antara file-file **views, controllers** dan juga **routes** yang ada. Jelaskan pada laporan praktikum!

# **Proses Authentication Secara Manual**
1. Buka file **LoginController**, tambahkan function dengan nama **authenticate()** menjadi seperti di bawah ini.

    ```php
    <?php

    namespace App\Http\Controllers\Auth;
    
    use App\Http\Controllers\Controller;
    use App\Providers\RouteServiceProvider;
    use Illuminate\Foundation\Auth\AuthenticatesUsers;
    use Illuminate\Http\Request;
    use Illuminate\Support\Facades\Auth;
    
    class LoginController extends Controller
    {
        /*
        |--------------------------------------------------------------------------
        | Login Controller
        |--------------------------------------------------------------------------
        |
        | This controller handles authenticating users for the application and
        | redirecting them to your home screen. The controller uses a trait
        | to conveniently provide its functionality to your applications.
        |
        */
    
        use AuthenticatesUsers;
    
        /**
         * Where to redirect users after login.
         *
         * @var string
         */
        protected $redirectTo = RouteServiceProvider::HOME;
    
        /**
         * Create a new controller instance.
         *
         * @return void
         */
        public function __construct()
        {
            $this->middleware('guest')->except('logout');
        }
    
        public function authenticate(Request $request)
        {
            $credentials = $request->validate([
                'email' => ['required', 'email'],
                'password' => ['required'],
            ]);
    
            if (Auth::attempt($credentials)) {
                $request->session()->regenerate();
    
                return redirect()->intended('home');
            }
    
            return back()->withErrors([
                'email' => 'The provided credentials do not match our records.',
            ])->onlyInput('email');
        }
    }
    ```
2. Buka file **routes/web.php** kemudian buat route baru dan arahkan ke function **authenticate()** pada **LoginController** seperti di bawah ini.

    ```php
    Route::post('/login', [LoginController::class, 'authenticate']);
    ```
3. Jalankan kembali fitur **Login** via Browser.

# **Latihan**
1. **Lanjutkan (bukan buat dari awal lagi)** Project Laravel yang kita kerjakan pada **Modul 06 Praktikum (aplikasi sederhana data master employee)** dengan menerapkan Laravel Authentication yang sudah dipelajari pada project laravel tersebut. Manfaatkan command **Laravel UI** yang ada pada **php artisan** di bawah ini.

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/130758b1-64c6-4f6f-a8d7-87908780a24f)

2. Hasil akhir yang diinginkan adalah sebuah aplikasi sederhana data master employee yang telah memiliki:

    a. Halaman **Login** dan fitur **Authenticatio**n (tidak ada halaman & fitur Register)

    b. Halaman Login langsung muncul atau tampil ketika user mengakses [http://localhost:8000/](http://localhost:8000/) via browser.

    c. Menu **Logout** pada bagian **Navbar**

    d. Ketika berhasil login, user diarahkan ke halaman **home.**

    e. Semua halaman aplikasi hanya bisa diakses **setelah login.**

    f. Buat satu data **user awal**, via **Seeder** dengan:

    * **name:** Administrator

    * **email/username:** admin@admin

    * **password:** adminadmin 

    * Password yang disimpan di database adalah password yang terenkripsi

    * Gunakan method atau function **bcrypt()** untuk mengenkripsi text string password anda ketika akan melakukan insert data user ke database.

      > bcrypt('adminadmin')

    g. Sesuaikan tampilan UI dengan tampilan aplikasi data master employee yang dimiliki sebelumnya.

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/b5bd8257-536f-43bf-b1f1-d5fe3f5830e9)

    ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/97d42aff-4468-4bc3-91f8-a465c5c78c73)

3. Simulasikan fitur **Login** dengan **user awal** tersebut dan jelaskan proses apa saja yang dilakukan pada Laporan Praktikum.

# **Tugas !!!**
1. **Praktekkan** seluruh poin **praktikum dan latihan (bab 1 - 5)** yang ada di atas secara **INDIVIDU**. Buat pada **2 repository** Github yang berbeda. Infokan URL Repository tersebut pada laporan praktikum.

2. Dokumentasikan seluruhnya **(screenshot output)** dalam bentuk Laporan Praktikum.

3. Kumpulkan Laporan Praktikum **(.pdf)** yang telah dibuat di dalam praktikum via **E-Learning** paling lambat sebelum jadwal praktikum minggu depan.