Untuk mengelola database dengan mudah, Anda dapat menggunakan metode Migration dan seeding pada proyek yang sedang Anda kerjakan. Silahkan gunakan beberapa cara di bawah ini untuk dapat mengelola database Anda dengan mudah. 

Silahkan gunakan command prompt/terminal pada komputer Anda.

## 1. Buat Migration Baru

Format: `php index.php Migration create {table name}`

Contoh:

```sh
$ php index.php Migration create attribute
```
Format database Anda telah selesai dibuat. Lalu, setelah selesai silahkan periksa file Migration pada `{Direktori Anda}/application/libraries/migrations/Table_{db_name}.php`

Contoh:
~~~
D://Xampp/htdocs/shiza_ecoza/application/libraries/migrations/Table_attribute.php
~~~

Berikut adalah contoh file yang siap Anda modifikasi

```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');

class Table_attribute {
	/**
	 * !!! CAUTION !!!
	 * 
	 * Don't change the table name and class name because to important to seeder system
	 * 
	 * if you want to change the table name, copy your script code in this file
	 * remove this file with this bash 
	 * 
	 * php index.php Migration remove {table name}
	 * 
	 * then create new database with migration bash and paste you code before
	 */

	private $CI;

	public function __construct(){
		$this->CI =& get_instance();

		$this->CI->load->model('mc');
		$this->CI->load->library('Schema');
	}

	public function migrate(){
		$schema = $this->CI->schema->create_table('attribute');
		$schema->increments('attribute_Id', ['length' => '11']);
		$schema->string('Label', ['length' => '100']);
		$schema->integer('Sorting', ['length' => '5', 'unsigned' => TRUE]);
		$schema->run();

		// ADD index
		$schema->index('Sorting');
	}

	public function seeder(){
		$arr = [
			['Label' => 'Size', 'Sorting' => '1'],
		];
		return $arr;
	}

}
```

## 2. Installasi Migration

Setelah membuat file Migration database Anda dapat menjalankan perintah berikut:

Terdapat 2 perintah yang dapat Anda gunakan untuk mengimpor database local Anda.

### 1. Impor semua Migration yang telah Anda buat
```sh
$ php index.php Migration install
```
### 2. Impor Migration untuk database tertentu
```sh
$ php index.php Migration install {table name}
```
Contoh: 
```sh
$ php index.php Migration install attribute
```

> Note: Pada perintah ini Anda hanya dapat mengimpor database kosong tanpa data didalamnya.

## 3. Installasi Migration dengan Seeding

Silahkan tambah perintah `seeder` setelah `install` untuk mengimpor database. Namun sebelum itu silahkan buat data seeding Anda berupa variable Array pada method seeder().

Contoh: 
```php

...

public function seeder(){
	$arr = [
		['Label' => 'Size', 'Sorting' => '1'],
	];
	return $arr;
}
```

### 1. Impor semua Migration yang telah Anda buat serta data seeding yang terdapat didalamnya
```sh
$ php index.php Migration install seed
```
### 2. Impor semua Migration yang telah Anda buat serta data yang terdapat didalamnya namun hanya untuk database tertentu

```sh
$ php index.php Migration install seed {table name}
```

Contoh:
```sh
$ php index.php Migration install seed attribute
```

## Menghapus Migration

Untuk menghapus Migration beserta database local Anda dengan menggunakan perintah berikut.

### 1. Menghapus semua file Migration dan database Anda
```sh
$ php index.php Migration remove
```
### 2. Menghapus file Migration dan database tertentu
```sh
$ php index.php Migration remove {table name}
```

Contoh:
```sh
$ php index.php Migration remove attribute
```
> Berhati-hatilah dalam menggunakan Migration remove karena data yang Anda hapus bersifat permanen dan tidak dapat dikembalikan. Untuk itu silahkan periksa dan yakinkan bahwa file yang ingin Anda hapus adalah file memang seharusnya.