# MVC

Aplikasi web MAP ini dibuat menggunakan _Front Controller_ sebagai satu-satunya pintu masuk bagi request (`index.php`), kemudian request tersebut diarahkan ke komponen MVC (Model View Controller) yang sesuai.

Arsitektur MVC membagi aplikasi menjadi 3 komponen, _Model_ yang berperan dalam mengelola logika bisnis, _View_ yang berperan sebagai frontend yang dapat dilihat dan diinteraksi oleh user, dan _Controller_ yang berperan sebagai perantara komunikasi antara _View_ dan _Model_. Untuk saat ini, masih belum ada _Model_ yang jadi, sehingga _Controller_ masih menampung logika bisnis.

Pada aplikasi web MAP, direktori server tersusun seperti pada diagram di bawah. Setiap controller, model, dan view memiliki direktori masing-masing. Selain itu juga terdapat direktori `core` yang berisi variabel konfigurasi server dan singleton `Database`.

Untuk mencegah DRY (_Don't Repeat Yourself_) dan menjaga konsistensi UI, telah disediakan kerangka halaman (`skeleton`) yang berisi sidebar, _styling_ CSS utama, dan `container` untuk menampung fitur-fitur utama pada halaman. Untuk menggunakan _skeleton_ ini, isi `container` harus dibuat dalam _file script_ PHP terpisah, `FrontController` kemudian secara otomatis akan membungkus isi _container_ dengan meng`include_once` _file script_ PHP tersebut. Berikut ini adalah potongan _script_ dari halaman `skeleton` dimana _file script_ PHP akan dimasukkan ke dalam `container`:
```php
</div>

<div class="container no-transition">
    <?php
    if (isset($page_content) && file_exists($page_content)) {
        include_once $page_content;
    } else {
        echo "<h1>Error: Page not found.</h1>";
    }
    ?>
</div>

<script src="<?php echo SKELETON_PATH; ?>skeleton.js"></script>
```

Struktur direktori server:

```
/MAP-PAW-R3
├── controllers
│   ├── AuthController.php
│   └── FrontController.php
├── core
│   ├── Database.php
│   └── config.php
├── models
└── views
    ├── auth
    │   ├── php view
    │   ├── css
    │   └── js
    ├── budget-account
    │   ├── php view
    │   ├── css
    │   └── js
    └── skeleton
        ├── php view
        ├── css
        └── js
```

## Konfigurasi Apache (.htaccess)
Agar URL dari aplikasi web dapat dibuat sesuai keinginan dan mendukung _Front Controller_, perlu dibuat _file_ `.htaccess` yang terletak pada direktori root server. Jika menggunakan _Front Controller_ tanpa _file_ ini, URL akan tampak lebih berantakan karena harus terstruktur seperti ini: `https://url.com/index.php?page=budget-account`.

Pada _file_ konfigurasi ini, agar server Apache tidak menerjemahkan URL secara _literal_, seperti jika _user_ mengunjungi halaman `https://url.com/login` maka Apache akan mencari _file_ bernama `login`, `RewriteEngine` perlu dinyalakan.

`RewriteEngine` akan mengikuti `RewriteCond` dan `RewriteRule` yang ada di baris-baris berikutnya. `RewriteCond` pertama digunakan untuk mengecek apakah URL bukan merupakan direktori yang ada pada server, sedangkan `RewriteCond` kedua digunakan untuk mengecek apakah URL bukan merupakan _file_ yang ada pada server. Kedua kondisi ini akan terpenuhi jika URL yang dikunjungi adalah direktori atau file yang benar-benar ada pada server.

Selanjutnya, jika salah satu atau kedua kondisi tersebut tidak terpenuhi, arahkan _request_ ke `index.php`.

```
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f

RewriteRule ^ index.php [NC,L]
```

## index.php
File `index.php` berperan sebagai _Front Controller_, yaitu satu-satunya pintu masuk bagi request. Tahapan cara kerja dari _Front Controller_ ini adalah sebagai berikut:
1. Server memulai session untuk mengingat apakah user yang mengirim request telah login atau belum.
2. Server menginisialisasi konfigurasi (file `config.php`), singleton database (file `Database.php`), dan semua _Controller_ yang ada. Saat ini hanya ada 2 _Controller_, yaitu `FrontController` yang digunakan untuk menghandle perpindahan halaman dan `AuthController` yang digunakan untuk menghandle autentikasi _user_, seperti _login_, _signup_, atau _logout_.
3. Server kemudian melakukan normalisasi direktori _script_ `index.php` dengan mengganti delimiter yang berupa _backslash_ (\\) jika server dijalankan pada Windows menjadi _slash_ (/) agar menjadi sama baik jika server dijalankan pada Linux, macOS, atau Windows.
4. Server kemudian melakukan _parsing_ pada URI yang dikirimkan user pada _address bar browser_ (`REQUEST_URI`). URI tersebut hanya diambil bagian pathnya saja (`PHP_URL_PATH`) untuk mengambil nama halaman yang diinginkan _user_. Misalnya _user_ ingin membuka halaman signup, maka _user_ menginput `https://url.com/signup` pada _address bar browser_, kemudian server hanya mengambil bagian `/signup`nya pada URI saja. Setelah _path_ diambil, _path_ tersebut kemudian dibersihkan lagi dengan menghapus direktori _script_ agar benar-benar hanya terambil bagian `/signup`nya saja, pembersihan ini diperlukan karena aplikasi web ini dikembangkan dalam _container_ Podman sehingga URL server menjadi `http://localhost:port/www/signup`, tanpa tahap ini, bagian `/www` akan ikut terambil karena masih termasuk _path_. Selain alasan pengembangan, tahap pembersihan ini juga dapat berguna untuk membuat server menjadi _portable_ dan menjaga URL tetap bersih meski direktori server berada di dalam direktori lain (_nested_).
5. Tahap terakhir, server membuat objek `FrontController` dan mengecek apakah _user_ telah login atau belum menggunakan _session variable_. Jika _user_ telah login, gunakan `FrontController` untuk mengarahkan _user_ ke halaman yang diinginkan dan cegah _user_ tersebut agar tidak dapat mengunjungi halaman registrasi, tetapi jika belum login dan ingin mengunjungi halaman yang memerlukan _session_, arahkan _user_ ke halaman `signup`.

```php
<?php

session_start();

// Core
require_once __DIR__ . "/core/config.php";
require_once __DIR__ . "/core/Database.php";

// Controllers
require_once CONTROLLERS_PATH . "FrontController.php";
require_once CONTROLLERS_PATH . "AuthController.php";

// Replace backslash with slash (if the server runs on Windows)
$script_directory = str_replace("\\", "/", dirname($_SERVER["SCRIPT_NAME"]));

$page = parse_url($_SERVER["REQUEST_URI"], PHP_URL_PATH);
$page = str_replace($script_directory, "", $page);
$page = trim($page, "/");

try {
    $front_controller = new FrontController();

    if (isset($_SESSION["user_id"]) && ($page === "login" || $page === "signup")) {
        header("Location: " . DEFAULT_PAGE);
    } else {
        $front_controller->switchPage($page);
    }
} catch (Exception $exception) {
    echo "Something went wrong.";
}

?>
```

## AuthController
`AuthController` adalah sebuah _class_ yang berperan untuk menghandle permintaan _user_ yang ingin melakukan login, signup, atau logout.

Fungsi `login()` pada _class_ ini akan melakukan hal yang berbeda tergantung bagaimana _user_ melakukan request ke halaman `/login`. Jika _user_ melakukan _POST request_ pada halaman ini, maka _controller_ ini akan melakukan _sanity check_ untuk mengecek apakah email valid. Kemudian, server akan memulai koneksi ke _database_ untuk mengambil data _user_ dengan email yang cocok dan mengecek apakah _user_ benar-benar ada dalam _database_ dan menginput _password_ yang benar. Jika berhasil, set variabel _session_ agar server dapat mengingat bahwa _user_ ini telah login. Sedangkan jika _user_ mengakses halaman `/login` dengan _GET request_ (_web browser_), server akan menampilkan halaman login. Fungsi ini juga memiliki _error handling_ yang menampilkan pesan errorpada halaman `login.php` jika email tidak valid.

Sama seperti `login()`, fungsi `signup()` pada _class_ ini akan melakukan hal yang berbeda tergantung bagaimana _user_ melakukan request ke halaman `/signup`. Jika _user_ melakukan _POST request_ pada halaman ini, maka _controller_ ini akan melakukan _sanity check_ untuk mengecek apakah username, email, password, dan konfirmasi password valid. Kemudian, server akan memulai koneksi ke _database_ untuk mengecek apakah email yang diinput _user_ sudah ada pada _database_. Jika email belum ada pada _database_ dan identitas _user_ valid, simpan identitas _user_ dalam _database_. Sedangkan jika _user_ mengakses halaman `/signup` dengan _GET request_ (_web browser_), server akan menampilkan halaman signup. Fungsi ini juga memiliki _error handling_ yang menampilkan pesan error pada halaman `signup.php` jika identitas _user_ tidak valid.

Kemudian terdapat fungsi `logout()` yang digunakan untuk membersihkan variabel _session_ milik _user_, menghancurkan _session_ tersebut, dan meredirect _user_ ke halaman `/login`.

```php
<?php

class AuthController {
    public function login() {
        if ($_SERVER["REQUEST_METHOD"] === "POST" && isset($_POST["login_email"])) {
            $email = filter_var(trim($_POST["email_input"], FILTER_SANITIZE_EMAIL));
            $password = $_POST["password_input"] ?? "";

            if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
                $email_error = "Email tidak valid.";
                include_once VIEWS_PATH . "auth/login.php";
                exit;
            }

            $db = Database::getInstance();
            $user = $db->query("SELECT * FROM users WHERE email = ?", [$email])->fetch();

            if ($user && password_verify($password, $user["password"])) {
                $_SESSION["user_id"] = $user["id"];
                header("Location: " . DEFAULT_PAGE);
                exit;
            } else {
                include_once VIEWS_PATH . "auth/login.php";
            }
        } else {
            include_once VIEWS_PATH . "auth/login.php";
        }
    }

    public function signup() {
        if ($_SERVER["REQUEST_METHOD"] === "POST" && isset($_POST["signup_email"])) {
            $username = htmlspecialchars(trim($_POST["username_input"] ?? ""));
            $email = filter_var(trim($_POST["email_input"], FILTER_SANITIZE_EMAIL));
            $password = $_POST["password_input"] ?? "";
            $confirm = $_POST["password_confirm_input"] ?? "";

            if (empty($username)) {
                $username_error = "Username tidak boleh kosong.";
                include_once VIEWS_PATH . "auth/signup.php";
                exit;
            }

            if ($password !== $confirm) {
                $password_error = "Password tidak cocok.";
                include_once VIEWS_PATH . "auth/signup.php";
                exit;
            }

            if (strlen($password) < 6 || strlen($confirm) < 6) {
                $password_error = "Password minimal 6 karakter.";
                include_once VIEWS_PATH . "auth/signup.php";
                exit;
            }

            if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
                $email_error = "Email tidak valid.";
                include_once VIEWS_PATH . "auth/signup.php";
                exit;
            }

            $db = Database::getInstance();

            try {
                $email_check = $db->query("SELECT id FROM users WHERE email = ?", [$email])->fetch();

                if ($email_check) {
                    $email_error = "Email sudah terdaftar.";
                    include_once VIEWS_PATH . "auth/signup.php";
                    exit;
                }

                $db->query(
                    "INSERT INTO users (name, email, password) VALUES (?, ?, ?)",
                    [$username, $email, password_hash($password, PASSWORD_DEFAULT)]
                );

                $_SESSION["user_id"] = $db->getConnection()->lastInsertId();

                header("Location: " . DEFAULT_PAGE);
                exit;
            } catch (PDOException $exception) {
                die("Database Connection Error: "  . $exception->getMessage());
            }
        } else {
            include_once VIEWS_PATH . "auth/signup.php";
        }
    }

    public function logout() {
        if ($_SERVER["REQUEST_METHOD"] === "POST" && isset($_POST["logout_button"])) {
            session_unset();
            session_destroy();
            header("Location: login");
            exit;
        }
    }
}

?>
```

## FrontController
`FrontController` adalah sebuah _class_ yang berperan sebagai _middleman_ yang menentukan apa yang harus dilakukan pada halaman yang dikunjungi _user_. Misalnya pada halaman `signup`, jika fungsi `switchPage()` dipanggil, maka akan masuk ke `case` kedua yang akan membuat objek `AuthController` dan memanggil fungsi untuk menjalankan fungsi untuk melakukan _signup_.

Halaman yang memerlukan `skeleton` dihandle dengan cara membuat variabel `page_content` dan `page_title`, lalu me`requre_once` halaman `skeleton`. Kedua variabel tersebut nantinya akan digunakan oleh halaman `skeleton` untuk menampilkan halaman yang sesuai.

Jika _user_ mengunjungi halaman yang tidak valid, maka akan masuk ke `case` `default` yang akan meng`echo` error 404.

```php
<?php

class FrontController {
    private $publicPages = ["login", "signup"];

    public function switchPage(string $page) {
        if (!isset($_SESSION["user_id"]) && !in_array($page, $this->publicPages)) {
            header("Location: login"); 
            exit();
        }

        switch ($page) {
            case "login":
                $controller = new AuthController();
                $controller->login();
                break;
            case "signup":
                $controller = new AuthController();
                $controller->signup();
                break;
            case "logout":
                $controller = new AuthController();
                $controller->logout();
                break;
            case "budget-book":
                $page_content = VIEWS_PATH . "budget-book/budget-book.php";
                $page_title = "Budget Book";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "budget-category":
                $page_content = VIEWS_PATH . "budget-category/budget-category.php";
                $page_title = "Budget Category";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "budget-account":
                $page_content = VIEWS_PATH . "budget-account/budget-account.php";
                $page_title = "Budget Account";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "record-expense":
                $page_content = VIEWS_PATH . "record-expense/record-expense.php";
                $page_title = "Record Expense";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "general-journal":
                $page_content = VIEWS_PATH . "general-journal/general-journal.php";
                $page_title = "General Journal";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "general-ledger":
                $page_content = VIEWS_PATH . "general-ledger/general-ledger.php";
                $page_title = "General Ledger";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "budget-realization":
                $page_content = VIEWS_PATH . "budget-realization/budget-realization.php";
                $page_title = "Budget Realization";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            case "close-book":
                $page_content = VIEWS_PATH . "close-book/close-book.php";
                $page_title = "Close Book";
                require_once SKELETON_PATH . "skeleton.php";
                break;
            default:
                echo "<h1>404</h1>";
                break;
        }
    }
}

?>
```

## Singleton Database
`Database` merupakan sebuah _class singleton_. `Database` dibuat sebagai _singleton_ agar server hanya memiliki 1 koneksi ke _database_ sehingga dapat mengurangi _overhead_ dalam memulai koneksi ke _database_.

_Constructor_ pada _class_ `Database` ini dibuat menjadi `private` agar _file script_ lain tidak dapat membuat objek ini secara sembarangan. Sebagai gantinya, untuk membuat objek ini, fungsi `getInstance()` dapat digunakan. Fungsi tersebut akan me`return` objek `Database` yang disimpan dalam variabel `static` atau membuat objek baru jika variabel tersebut masih kosong, sehingga setiap _file script_ yang ingin menggunakan objek `Database` akan menggunakan objek yang sama.

_Class_ ini melakukan koneksi ke _database_ menggunakan PDO (PHP _Data Objects_). PDO dipilih karena menggunakan _prepared statement_, sehingga dapat mencegah SQL _injection_, selain itu PDO memiliki API yang lebih nyaman dilihat dan memiliki `PDOException` yang dapat ditangkap menggunakan _block_ `try catch`. Dalam _constructor_ PDO, _fetch mode_ yang digunakan secara _default_ adalah `PDO::FETCH_ASSOC`, mode ini akan membuat _database_ me`return` data sebagai _array associative_, sehingga misalnya jika ingin mengambil id _user_, yang diindeks adalah nama kolomnya (`$data["username"]`), bukan indeks kolomnya (`$data[0]`). Selain itu, mode _error_ juga disetting menjadi `PDO::ERRMODE_EXCEPTION` agar _error_ yang terjadi bukan merupakan _silent error_, sehingga dapat ditangkap oleh _block_ `try catch`.

Fungsi `__clone()` dan `__wakeup()` dibuat kosong untuk mencegah objek `Database` agar tidak dapat di`clone` atau diunserialize.

Untuk menjalankan _query database_, _class_ ini memiliki fungsi `query()` yang akan me`return` hasil _query_ berupa `PDOStatement` yang didapat dari hasil eksekusi _prepared statement_.

```php
<?php

class Database {
    private static $instance;
    private $connection;

    private function __construct() {
        try {
            $this->connection = new PDO(
                "mysql:host=" . DB_HOST . ";dbname=". DB_NAME .";charset=" . DB_CHARSET,
                DB_USER,
                DB_PASS,
                [
                 PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                 PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
                ]
            );
        } catch (PDOException $exception) {
            echo "Database Connection Error: " . $exception->getMessage();
        }
    }

    private function __clone() {}

    public function __wakeup() {}

    public function getConnection() {
        return $this->connection;
    }

    public static function getInstance() {
        if (!self::$instance) {
            self::$instance = new self();
        }

        return self::$instance;
    }

    public function query(string $sql, array $parameters = []) {
        $statement = $this->connection->prepare($sql);
        $statement->execute($parameters);
        return $statement;
    }
}

?>
```

## Konfigurasi Server (config.php)
File `config.php` adalah file yang digunakan untuk menampung konfigurasi server, yaitu path direktori, konfigurasi _database_, dan halaman _default_ yang digunakan untuk meredirect _user_ yang telah login.

```php
<?php

define("SERVER_ROOT_PATH", dirname(__DIR__));

define("CONFIG_PATH", SERVER_ROOT_PATH . DIRECTORY_SEPARATOR . "config" . DIRECTORY_SEPARATOR);
define("CORE_PATH", SERVER_ROOT_PATH . DIRECTORY_SEPARATOR. "core" . DIRECTORY_SEPARATOR);
define("MODELS_PATH", SERVER_ROOT_PATH . DIRECTORY_SEPARATOR. "models" . DIRECTORY_SEPARATOR);
define("VIEWS_PATH", SERVER_ROOT_PATH . DIRECTORY_SEPARATOR. "views" . DIRECTORY_SEPARATOR);
define("CONTROLLERS_PATH", SERVER_ROOT_PATH . DIRECTORY_SEPARATOR. "controllers" . DIRECTORY_SEPARATOR);

define("SKELETON_PATH", VIEWS_PATH . "skeleton" . DIRECTORY_SEPARATOR);

define("DB_HOST", "localhost");
define("DB_USER", "root");
define("DB_PASS", "");
define("DB_NAME", "map");
define("DB_CHARSET", "utf8mb4");

define("DEFAULT_PAGE", "budget-account");

?>
```
