# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [x] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [x] Commit: `Create Subscriber model struct.`
    -   [x] Commit: `Create Notification model struct.`
    -   [x] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [x] Commit: `Implement add function in Subscriber repository.`
    -   [x] Commit: `Implement list_all function in Subscriber repository.`
    -   [x] Commit: `Implement delete function in Subscriber repository.`
    -   [x] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [x] Commit: `Create Notification service struct skeleton.`
    -   [x] Commit: `Implement subscribe function in Notification service.`
    -   [x] Commit: `Implement subscribe function in Notification controller.`
    -   [x] Commit: `Implement unsubscribe function in Notification service.`
    -   [x] Commit: `Implement unsubscribe function in Notification controller.`
    -   [x] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [x] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [x] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [x] Commit: `Implement publish function in Program service and Program controller.`
    -   [x] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [x] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. Do we still need an interface (or trait in Rust) in this BambangShop case, or a single Model struct is enough?
Di kasus BambangShop ini, satu struct Subscriber saja sudah cukup. Kita belum membutuhkan interface/trait karena semua subscriber saat ini memiliki atribut (URL dan nama) serta perilaku yang persis sama. Memaksakan penggunaan trait sekarang hanya akan memperumit kode yang belum dibutuhkan atau overengineering.

2. Is using Vec (list) sufficient or using DashMap (map/dictionary) like we currently use is necessary for this case?
Karena atribut `url` bertindak sebagai identifier yang unik, penggunaan DashMap sangat diperlukan. Jika menggunakan Vec, program harus melakukan pencarian satu per satu (dengan kompleksitas O(n)) yang sangat lambat untuk data besar. Sebaliknya, DashMap memungkinkan operasi pencarian dan pengecekan data secara instan (O(1)).

3. Do we still need DashMap or we can implement Singleton pattern instead?
Kita tetap membutuhkan DashMap (atau struktur data yang sinkron). Pola Singleton fungsinya hanya untuk memastikan bahwa instance database dibuat tepat satu kali. Namun, Singleton tidak otomatis membuat datanya aman dari tabrakan saat diakses oleh banyak thread bersamaan (thread-safe). DashMap secara internal sudah menangani keamanan thread tersebut.

#### Reflection Publisher-2
1. why we need to separate “Service” and “Repository” from a Model?
Pemisahan ini sesuai dengan prinsip Single Responsibility Principle (SRP) dan Separation of Concerns. Model hanya fokus sebagai representasi/cetakan data, Repository fokus menangani interaksi dengan database (penyimpanan, pencarian, penghapusan data), dan Service fokus untuk logika bisnis. Hal ini membuat kode lebih modular, mudah dibaca, dan jauh lebih mudah untuk di-test secara terpisah.

2. What happens if we only use the Model?
Jika semua digabung ke dalam Model, Model akan menjadi objek yang melakukan terlalu banyak hal. Interaksi antara Program, Subscriber, dan Notification akan menjadi sangat tightly coupled (ketergantungan erat). Ini akan membuat kode menjadi sangat kompleks dan jika ada satu perubahan kecil, berisiko merusak sistem lainnya.
Misalnya, Model Product harus menulis data ke database, sekaligus mencari data Subscriber, lalu mengirimkan notifikasi. Jika nantinya ada perubahan pada cara notifikasi dikirim, kita harus merombak ulang seluruh kode di Model Product. Kode yang tightly coupled seperti ini akan sangat sulit dimaintain, rentan memunculkan bug baru juga saat diedit.

3. Postman Features
Postman sangat membantu untuk melakukan testing pada API atau backend yang kita buat tanpa harus menjalankan frontendnya. Fitur yang paling berguna adalah Postman Collections yang bisa menyimpan dan membagikan API-API ke teman kelompok serta pengaturan Environment Variables yang memudahkan untul berpindah environment. 

#### Reflection Publisher-3
1. In this tutorial case, which variation of Observer Pattern that we use?
Pada tutorial ini, kita menggunakan variasi Push Model. Hal ini terlihat dari cara Publisher (BambangShop) yang secara aktif mengirimkan data lengkap (payload Notification berisi detail produk dan status) langsung ke URL masing-masing Subscriber. Subscriber hanya pasif menerima data tersebut.

2. What are the advantages and disadvantages of using the other variation of Observer Pattern for this tutorial case?
Jika skenario ini diubah menggunakan Pull Model (di mana Subscriber yang secara berkala melakukan request untuk menarik data dari Publisher):
Kelebihan: Subscriber memiliki kontrol penuh. Mereka bisa memilih kapan waktu yang tepat untuk mengambil data, dan hanya mengambil data spesifik yang benar-benar mereka butuhkan. Sehingga mencegah terjadinya overload di sisi Subscriber jika Publisher tiba-tiba membuat sangat banyak produk dalam satu detik misalnya.

Kekurangan: Sistem menjadi sangat tidak efisien karena Subscriber harus melakukan polling meskipun bisa jadi sebenarnya tidak ada perubahan data, sehingga membuang-buang resource. Selain itu, update menjadi tidak real-time (ada latency), dan menambah kerumitan logika di sisi Subscriber karena mereka harus melacak pembaruan mana yang terakhir kali mereka ambil (misalnya menggunakan timestamp).

3. Explain what will happen to the program if we decide to not use multi-threading in the notification process.
Jika proses notifikasi tidak menggunakan multi-threading (misalnya tanpa thread::spawn), pengiriman HTTP request akan berjalan secara sekuensial dan sinkron (blocking). Jadi, sistem harus memproses pengiriman notifikasi ke Subscriber A sampai tuntas, baru bisa lanjut ke Subscriber B. Jika ada satu saja URL Subscriber yang down atau sangat lambat responnya, seluruh aplikasi Publisher akan ikut tertahan. Hal ini akan menghambat proses bisnis dan membuat sistem menjadi tidak efisien saat jumlah subscriber semakin banyak.
