# **Definisi Framework**
Framework adalah kumpulan kode program siap pakai dengan aturan penulisan tertentu yang bertujuan untuk memudahkan dan mempercepat pengembangan aplikasi.
Framework dibuat untuk mempermudah kinerja programmer. Dengan demikian, seorang programmer tidak perlu menulis kode berulang kali. Karena di dalamnya hanya perlu mengkompilasi komponen-komponen pemrograman. 

Tujuan utama penggunaan framework adalah untuk mempercepat pembuatan aplikasi, karena di dalam framework terdapat berbagai fitur yang sudah jadi. Kita hanya perlu menggunakan fitur tersebut tanpa harus membuat semuanya dari awal. Selain itu, aturan penulisan dalam kerangka akan memaksa kita untuk menggunakan cara penulisan yang baik (mengikuti standar praktik terbaik).

# **Keuntungan Menggunakan Framework**
Berikut ini keuntungan menggunakan framework :

####  1. Menjadikan Kode Program Lebih Terstruktur
Framework biasanya memiliki pola arsitektur dalam penulisan kode. Dengan demikian, kode yang ditulis lebih mudah dan lebih terstruktur. Hasilnya, Anda dapat menemukan kesalahan dengan cepat dan segera memperbaikinya.

####  2. Meningkatkan Keamanan
Selain membuat kode lebih terstruktur, kerangka kerja dapat meningkatkan keamanan situs web Anda. Misalnya, framework Laravel telah mengadopsi berbagai sistem keamanan seperti otentikasi, enkripsi, dan hashing.

####  3. Mempercepat Pembuatan Situs Web
Karena developer dapat menggunakan komponen yang telah disediakan dan tidak perlu menulis kode dari awal, maka dapat mempercepat pembuatan website.

####  4. Pemeliharaan Situs Web Lebih Mudah
Perbaikan bug, pemeliharaan hingga penambahan fitur dan peningkatan keamanan website akan lebih mudah karena kebanyakan framework sudah menggunakan berbagai pola arsitektur.

# **Perbandingan Framework dengan Library**
Framework dan Library berisi kode program yang dibuat oleh programmer lain dan dapat digunakan untuk mempercepat pengembangan aplikasi. 

### Library
Library umumnya berisi kumpulan kode program untuk tugas yang lebih spesifik (biasanya untuk 1 fungsi saja) sehingga lebih sederhana daripada kerangka kerja. Misalnya jika kita perlu membuat perhitungan statistik, maka kita bisa mencari library yang berisi rumus statistik yang sudah jadi. Kode program ini biasanya berupa fungsi atau kelas. Misalnya, dompdf adalah library PHP yang bisa digunakan untuk membuat file pdf dan masih banyak lagi.

### Framework
Framework lebih kompleks daripada library dan digunakan untuk membuat keseluruhan aplikasi, tidak hanya untuk satu tugas. Dalam praktiknya, sebuah framework dapat berisi lusinan pustaka yang bekerja bersama. Prinsip utama kerangka kerja adalah kita tidak memiliki kendali atas bagaimana kode program ditulis. Framework sudah memiliki aturan penulisan standar yang harus diikuti.

# **Tipe-Tipe Framework**
Ada banyak sekali tipe-tipe framework. Pada pemprograman web framework yang dapat digunakan adalah seperti berikut ini :

### CSS Framework
1. Bootstrap
2. Materialize
3. SemanticUI
4. Fondation
5. Tailwind

### Javascript Framework
1. React Native
2. AngularJS
3. Vue.js
4. Node.js
5. Next.js

### PHP Framework
1. Laravel
2. CodeIgniter
3. Yii 
4. Symfony
5. Zend

# **MVC Architecture (Model, View, Controller)**
MVC (Model, View, Controller) adalah arsitektur untuk merancang kode program. Tujuannya adalah memecah kode program utama menjadi 3 komponen terpisah dengan tugas tertentu.
1. Model -> Mengakses Database
2. View -> Desain Tampilan (Antarmuka Pengguna)
3. Controller -> Alur Logika Program

Ide awal perlunya konsep MVC adalah agar aplikasi dapat dikelola dan dikembangkan dengan mudah, terutama untuk aplikasi berukuran besar. Dengan penerapan konsep MVC yang baik, setiap bagian tidak tergantung satu sama lain. Jika ada perubahan atau modifikasi, cukup edit bagian yang diperlukan saja, tidak harus merombak keseluruhan aplikasi. Penerapannya di setiap bahasa pemrograman dapat bervariasi karena lingkungan pemrograman desktop berbeda dengan pemrograman web. Khusus untuk PHP, hampir semua framework PHP populer menggunakan arsitektur MVC, termasuk Laravel. 

# **Contoh Spaghetti Code**
```html
<?php
    // buat koneksi dengan database mysql
    $dbhost = "localhost";
    $dbuser = "root";
    $dbpass = "";
    $dbname = "kampusku";
    $link = mysqli_connect($dbhost,$dbuser,$dbpass,$dbname);
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tabel Mahasiswa</title>
    <style>
        /* ===GLOBAL STYLE=== */
        body {
            background-color: #f8f8f8;
        }
        div.container{
            width: 960px;
            padding: 10px 50px 50px;
            background-color: white;
            margin: 20px auto;
            box-shadow: 1px 0px 10px, -1px 0px 10px;
        }
        h1 {
            text-align: center;
            font-family: Cambria, 'Times New Roman', serif;
            clear: both;
        }

        /* =======TABLE======= */
        table {
            border-collapse: collapse;
            border-spacing: 0;
            border: 1px black solid;
            width: 100%;
        }
        th, td {
            padding: 8px 15px;
            border: 1px black solid;
        }
        tr:nth-child(2n+3){
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Data Mahasiswa</h1>
        <table border="1">
            <tr>
                <th>NIM</th>
                <th>Nama</th>
                <th>Tempat Lahir</th>
                <th>Tanggal Lahir</th>
                <th>Fakultas</th>
                <th>Jurusan</th>
                <th>IPK</th>
            </tr>
            <?php
                // jalankan query
                $query = "SELECT * FROM mahasiswa";
                $result = mysqli_query($link, $query);

                // buat perulangan untuk element tabel dari data mahasiswa
                while($data = mysqli_fetch_assoc($result)){
                    // konversi data MySQL (yyy-mm-dd) menjadi dd-mm-yyyy
                    $tanggal_php = strtotime($data["tanggal_lahir"]);
                    $tanggal = date("d - m - Y", $tanggal_php);

                    echo "<tr>";
                        echo "<td>$data[nim]</td>";
                        echo "<td>$data[nama]</td>";
                        echo "<td>$data[tempat_lahir]</td>";
                        echo "<td>$tanggal</td>";
                        echo "<td>$data[fakultas]</td>";
                        echo "<td>$data[jurusan]</td>";
                        echo "<td>$data[ipk]</td>";
                    echo "</tr>";
                }
            ?>
        </table>
    </div>
</body>
</html>
```

# **Contoh MVC Code**
### View
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tabel Mahasiswa</title>
    <style>
        /* ===GLOBAL STYLE=== */
        body {
            background-color: #f8f8f8;
        }
        div.container{
            width: 960px;
            padding: 10px 50px 50px;
            background-color: white;
            margin: 20px auto;
            box-shadow: 1px 0px 10px, -1px 0px 10px;
        }
        h1 {
            text-align: center;
            font-family: Cambria, 'Times New Roman', serif;
            clear: both;
        }

        /* =======TABLE======= */
        table {
            border-collapse: collapse;
            border-spacing: 0;
            border: 1px black solid;
            width: 100%;
        }
        th, td {
            padding: 8px 15px;
            border: 1px black solid;
        }
        tr:nth-child(2n+3){
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Data Mahasiswa</h1>
        <table border="1">
            <tr>
                <th>NIM</th>
                <th>Nama</th>
                <th>Tempat Lahir</th>
                <th>Tanggal Lahir</th>
                <th>Fakultas</th>
                <th>Jurusan</th>
                <th>IPK</th>
            </tr>
            <?php
                // jalankan query
                $query = "SELECT * FROM mahasiswa";
                $result = mysqli_query($link, $query);

                // buat perulangan untuk element tabel dari data mahasiswa
                while($data = mysqli_fetch_assoc($result)){
                    // konversi data MySQL (yyy-mm-dd) menjadi dd-mm-yyyy
                    $tanggal_php = strtotime($data["tanggal_lahir"]);
                    $tanggal = date("d - m - Y", $tanggal_php);

                    echo "<tr>";
                        echo "<td>$data[nim]</td>";
                        echo "<td>$data[nama]</td>";
                        echo "<td>$data[tempat_lahir]</td>";
                        echo "<td>$tanggal</td>";
                        echo "<td>$data[fakultas]</td>";
                        echo "<td>$data[jurusan]</td>";
                        echo "<td>$data[ipk]</td>";
                    echo "</tr>";
                }
            ?>
        </table>
    </div>
</body>
</html>
```html
<?php
    // buat koneksi dengan database mysql
    $dbhost = "localhost";
    $dbuser = "root";
    $dbpass = "";
    $dbname = "kampusku";
    $link = mysqli_connect($dbhost,$dbuser,$dbpass,$dbname);
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tabel Mahasiswa</title>
    <style>
        /* ===GLOBAL STYLE=== */
        body {
            background-color: #f8f8f8;
        }
        div.container{
            width: 960px;
            padding: 10px 50px 50px;
            background-color: white;
            margin: 20px auto;
            box-shadow: 1px 0px 10px, -1px 0px 10px;
        }
        h1 {
            text-align: center;
            font-family: Cambria, 'Times New Roman', serif;
            clear: both;
        }

        /* =======TABLE======= */
        table {
            border-collapse: collapse;
            border-spacing: 0;
            border: 1px black solid;
            width: 100%;
        }
        th, td {
            padding: 8px 15px;
            border: 1px black solid;
        }
        tr:nth-child(2n+3){
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Data Mahasiswa</h1>
        <table border="1">
            <tr>
                <th>NIM</th>
                <th>Nama</th>
                <th>Tempat Lahir</th>
                <th>Tanggal Lahir</th>
                <th>Fakultas</th>
                <th>Jurusan</th>
                <th>IPK</th>
            </tr>
            <?php
                // jalankan query
                $query = "SELECT * FROM mahasiswa";
                $result = mysqli_query($link, $query);

                // buat perulangan untuk element tabel dari data mahasiswa
                while($data = mysqli_fetch_assoc($result)){
                    // konversi data MySQL (yyy-mm-dd) menjadi dd-mm-yyyy
                    $tanggal_php = strtotime($data["tanggal_lahir"]);
                    $tanggal = date("d - m - Y", $tanggal_php);

                    echo "<tr>";
                        echo "<td>$data[nim]</td>";
                        echo "<td>$data[nama]</td>";
                        echo "<td>$data[tempat_lahir]</td>";
                        echo "<td>$tanggal</td>";
                        echo "<td>$data[fakultas]</td>";
                        echo "<td>$data[jurusan]</td>";
                        echo "<td>$data[ipk]</td>";
                    echo "</tr>";
                }
            ?>
        </table>
    </div>
</body>
</html>
```

### Controller
```html
<?php
    include 'model_mahasiswa.php';
    $isiTabelMahasiswa = getTableMahasiswa();
    include 'view_mahasiswa.php';
?>
```

### Model
```html
<?php
    // buat koneksi dengan database mysql
    function buatKoneksi(){
        $dbhost = "localhost";
        $dbuser = "root";
        $dbpass = "";
        $dbname = "kampusku";
        return mysqli_connect($dbhost,$dbuser,$dbpass,$dbname);
    }

    // ambil tabel mahasiswa
    function getTableMahasiswa(){
        $link = buatKoneksi();
        $query = "SELECT * FROM mahasiswa";
        $result = mysqli_query($link, $query);

        // ambil semua isi tabel ke dalam bentuk array 2 dimensi
        $hasil = mysqli_fetch_all($result, MYSQLI_ASSOC);
        return $hasil;
    }
?>
```

# **MVC Flow Diagram**
![MVC Flow Diagram](https://assets.website-files.com/6344c9cef89d6f2270a38908/6384d84be610628f8d7c55c6_a3.webp)

# **Tugas !!!**
1. Tugas **Individu**
2. **Review** dan **kembangkan** materi perkuliahan **Minggu 1**.
3. Susun dalam bentuk laporan (cover ITTelkom Surabaya, Nama, NIM, Isi laporan)
    * Di antara isi laporan: **WAJIB** terdapat contoh kode program yang masih **spaghetti code** dan setelah dalam bentuk **MVC code**.
4. Dikumpulkan via **E-Learning** dalam format **.pdf** paling lambat **sebelum** perkuliahan Minggu 02 dimulai.