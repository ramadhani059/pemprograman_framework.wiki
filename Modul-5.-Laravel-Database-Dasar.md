# **Pendahuluan**
Pada praktikum kali ini kita akan melanjutkan belajar tentang laravel database. Materi tentang laravel database akan diilustrasikan dalam bentuk studi kasus sederhana secara bertahap. Kegiatan ini agar mahasiswa dapat memahami dan menerapkan manajemen database pada laravel framework.

# **Aktifkan Service MySQL dan PhpMyAdmin**
1. Buka **XAMPP Control Panel**
2. Start service **Apache**
3. Start service **MySQL**
4. Buka **PhpMyAdmin** via **browser**
5. Buat database baru dengan nama **"data_master"** melalui **PhpMyAdmin**.

# **Setup Database Config**
1. Buka file **.env** pada project laravel kalian.
2. Set variabel **DB_DATABASE** dengan nilai **"data_master"** (sesuai dengan nama database yang dibuat melalui PhpMyAdmin)

   ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/71965704-dc12-4f95-9f60-d7b2bab560f6)

# **Skema Database**
1. Kita akan membuat skema database sederhana seperti di bawah ini. Terdapat 2 Tabel yaitu **employees** dan **positions**. Memiliki hubungan **one-to-many**, dimana pada tabel employees terdapat kolom **position_id** yang merujuk pada kolom id pada tabel positions.

   ![image](https://github.com/ramadhani059/pemprograman_framework/assets/65058295/803b6c7d-757e-4cd4-b19f-843c3a0329c9)

# **Membuat Skema Database Menggunakan Migration**
1. Generate file migration untuk tabel **positions** via Artisan

   ```
   php artisan make:migration create_positions_table
   ```
2. Buat kode program pada file migration yang telah dibuat yang mendefinisikan tabel **positions** seperti di bawah ini.

   ```php
   <?php

   use Illuminate\Database\Migrations\Migration;
   use Illuminate\Database\Schema\Blueprint;
   use Illuminate\Support\Facades\Schema;
   
   return new class extends Migration
   {
       /**
        * Run the migrations.
        */
       public function up(): void
       {
           Schema::create('positions', function (Blueprint $table) {
               $table->id();
               $table->string('code');
               $table->string('name');
               $table->string('description');
               $table->timestamps();
           });
       }
   
       /**
        * Reverse the migrations.
        */
       public function down(): void
       {
           Schema::dropIfExists('positions');
       }
   };
   ```
3. Generate file migration untuk tabel **employees** via Artisan

   ```
   php artisan make:migration create_employees_table
   ```
4. Buat kode program pada file migration yang telah dibuat yang mendefinisikan tabel **employees** seperti di bawah ini.

   ```php
   <?php

   use Illuminate\Database\Migrations\Migration;
   use Illuminate\Database\Schema\Blueprint;
   use Illuminate\Support\Facades\Schema;
   
   return new class extends Migration
   {
       /**
        * Run the migrations.
        */
       public function up(): void
       {
           Schema::create('employees', function (Blueprint $table) {
               $table->id();
               $table->string('firstname');
               $table->string('lastname')->nullable();
               $table->string('email')->unique();
               $table->integer('age');
               $table->foreignId('position_id')->constrained();
               $table->timestamps();
           });
       }
   
       /**
        * Reverse the migrations.
        */
       public function down(): void
       {
           Schema::dropIfExists('employees');
       }
   };
   ```
5. Eksekusi file **migration** yang telah dibuat via Artisan

   ```
   php artisan migrate
   ```

# **Membuat Data Dummy Menggunakan Seeder**
1. Generate file seeder untuk tabel **positions** via Artisan

   ```
   php artisan make:seeder PositionSeeder
   ```
2. Buat kode program pada file seeder yang telah dibuat untuk tabel **positions** seperti di bawah ini.

   ```php
   <?php

   namespace Database\Seeders;
   
   use Illuminate\Database\Console\Seeds\WithoutModelEvents;
   use Illuminate\Database\Seeder;
   use Illuminate\Support\Facades\DB;
   
   class PositionSeeder extends Seeder
   {
       /**
        * Run the database seeds.
        */
       public function run(): void
       {
           DB::table('positions')->insert([
               [
                   'code' => 'FE',
                   'name' => 'Front End Developer',
                   'description' => 'Front End Developer'
               ],
               [
                   'code' => 'BE',
                   'name' => 'Back End Developer',
                   'description' => 'Back End Developer'
               ],
               [
                   'code' => 'SA',
                   'name' => 'System Analist',
                   'description' => 'System Analist'
               ],
           ]);
       }
   }
   ```
3. Generate file seeder untuk tabel **employees** via Artisan

   ```
   php artisan make:seeder EmployeeSeeder
   ```
4. Buat kode program pada file seeder yang telah dibuat untuk tabel **employees** seperti di bawah ini.

   ```php
   <?php

   namespace Database\Seeders;
   
   use Illuminate\Database\Console\Seeds\WithoutModelEvents;
   use Illuminate\Database\Seeder;
   use Illuminate\Support\Facades\DB;
   
   class EmployeeSeeder extends Seeder
   {
       /**
        * Run the database seeds.
        */
       public function run(): void
       {
           DB::table('employees')->insert([
               [
                   'firstname' => 'Purnama',
                   'lastname' => 'Anaking',
                   'email'=> 'purnama.anaking@gmail.com',
                   'age' => 20,
                   'position_id' => 1
               ],
               [
                   'firstname' => 'Adzanil',
                   'lastname' => 'Rachmadhi',
                   'email'=> 'adzanil.rachmadhi@gmail.com',
                   'age' => 25,
                   'position_id' => 2
               ],
               [
                   'firstname' => 'Berlian',
                   'lastname' => 'Rahmy',
                   'email'=> 'berlian.rahmy@gmail.com',
                   'age' => 23,
                   'position_id' => 3
               ],
           ]);
       }
   }
   ```
5. Definiskan file seeder yang akan dieksekusi pada function **run()** di dalam file **DatabaseSeeder.php**

   ```php
   <?php

   namespace Database\Seeders;
   
   // use Illuminate\Database\Console\Seeds\WithoutModelEvents;
   use Illuminate\Database\Seeder;
   
   class DatabaseSeeder extends Seeder
   {
       /**
        * Seed the application's database.
        */
       public function run(): void
       {
           $this->call([
               PositionSeeder::class,
               EmployeeSeeder::class
           ]);
       }
   }
   ```
6. Eksekusi file **seeder** yang telah dibuat via Artisan

   ```
   php artisan db:seed
   ```