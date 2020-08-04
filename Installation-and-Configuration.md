## Installation and Configuration

**1. Download atau Clone Ecommerce Shiza:**

Clone:

[https://github.com/shizadigital/shiza.git](https://github.com/shizadigital/shiza.git)

Download:

[https://github.com/shizadigital/shiza/archive/master.zip](https://github.com/shizadigital/shiza/archive/master.zip)

**2. Extract Hasil Download ke Localhost (Jika file didownload dari github)**

~~~
http(s)://localhost/ecoza/
~~~

atau

~~~
http(s)://example.com/
~~~

**3. Install Dependensi**

Install dependensi menggunakan composer pada direktori ecommerce shiza. silahkan download composer terlebih dahulu [disini](https://getcomposer.org/)

```sh
$ composer install
```

**4. Konfigurasi Database**

Rename file *.env.example* menjadi *.env*

Silahkan edit dan sesuaikan database pada file *.env* Anda:

```sh
DB_HOST=localhost
DB_USERNAME=root
DB_PASSWORD=mypassword
DB_DATABASE=example
DB_PREFIX=example_
DB_CHARSET=utf8
```

**5. Install Migration & Seeder Database**

Install database migration & seeder dengan menggunakan command PHP

```sh
$ php index.php Migration install seed
```

**6. Akses Ecommerce Shiza pada browser**

~~~
http(s)://localhost/ecoza/
~~~

atau

~~~
http(s)://example.com/
~~~

**7. Administrator**

~~~
http(s)://localhost/ecoza/shiza_admin
~~~

atau

~~~
http(s)://example.com/shiza_admin
~~~

~~~
username: superadmin
password: password
~~~
