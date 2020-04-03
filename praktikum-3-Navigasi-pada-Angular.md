
Pada pertemuan ini saya membuat navigasi pada angular diwindows:
1.	Halaman baru pada Angular
2.	Navigasi untuk mengarahkan ke halaman baru tersebut, dan kembali ke halaman semula.

Berikut langkah-langkahnya 

pertama kita melakukan perintah (ng g component pages/home, student dan teacher) untuk mengawali membuat isi baru dalam pages. 
![1](https://user-images.githubusercontent.com/62327333/78370410-cd964680-75f0-11ea-86b5-90a68ea10c26.png)

Kemudian kita cek apa yang telah kita buat di pages
![2](https://user-images.githubusercontent.com/62327333/78370441-d5ee8180-75f0-11ea-9d4a-9714e28abd9a.png)

Kemudian kita membuka (app-routing.module.ts) Lalu pada bagian ini kita membuat path baru beserta component nya seperti gambar dibawah ini. 
![3](https://user-images.githubusercontent.com/62327333/78370459-e0108000-75f0-11ea-8646-e5992a25abe9.png)

Lalu kita membuka bagian (app.module.ts) untuk dapat melihat import dan declarations yang kita buat
![4](https://user-images.githubusercontent.com/62327333/78370513-f0285f80-75f0-11ea-8adf-09999c48d13b.png)
 
Kita buka pada bagian (halaman-utama.html) disini kita membuat bagian yang akan kita bikin link. contoh dibawah ini sesuai yang sudah saya tandai 
![5](https://user-images.githubusercontent.com/62327333/78370531-f6b6d700-75f0-11ea-9ebe-92eb5f1bb3fe.png)

Pada bagian ini masih sama pada langkah sebelumnya hanya saja disini kita menambahkan untuk mengatur tata letak bagian. 
![6](https://user-images.githubusercontent.com/62327333/78370552-fcacb800-75f0-11ea-90c3-73d9046cb4ef.png)
 
Pada bagian ini adalah isi dari sebuah link praktikumnya yang dapat di edit. 
![7](https://user-images.githubusercontent.com/62327333/78370561-020a0280-75f1-11ea-843b-5d761fc6572e.png)

Disini saya menampilkan beberapa bagian yang sudah menjadi link beserta tampilan isinya dibagian bawah. 
![8](https://user-images.githubusercontent.com/62327333/78370589-09311080-75f1-11ea-9044-2cee5f86c59b.png)


Saya meminta maaf sebesar-besarnya jikalau telat, dikarenakan laptop yang bermasalah


