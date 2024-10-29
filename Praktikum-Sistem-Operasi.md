**Nama           : Ester Salsallina BR Brahmana**  
**Nim            : 09011182328016**  
**Kelas          : SK3A**  
**Dosen Pengampu : Adi Hermansyah, S.Kom., M.T**  


***

## **Pengertian SSH**  

SSH (Secure Shell) adalah protokol jaringan yang memungkinkan koneksi aman antara dua perangkat, biasanya digunakan untuk mengakses dan mengelola server secara remote. Protokol ini mengenkripsi data yang ditransmisikan, seperti perintah dan informasi login, sehingga aman dari penyadapan. SSH biasanya memanfaatkan autentikasi berbasis password atau kunci kriptografi untuk memastikan hanya pengguna yang berwenang yang bisa mengakses sistem.  

## **remoote server**  

Remote server adalah komputer yang berada di lokasi berbeda dari tempat kita dan bisa diakses melalui internet. Bayangkan seperti menyimpan data di kantor pusat, tetapi kita bisa mengaksesnya dari mana saja, seperti rumah atau kafe. Dengan menggunakan remote server, kita bisa menyimpan file, menjalankan aplikasi, dan berbagi informasi tanpa harus berada di tempat yang sama. Ini memudahkan kerja sama tim yang berada di berbagai tempat dan juga membantu perusahaan menghemat biaya untuk perangkat keras. Selain itu, remote server biasanya memiliki fitur keamanan untuk melindungi data kita.  


***

## **Langkah Kerja**  

1. buka virtual box lalu login ke halaman root  
![pict 16](https://github.com/user-attachments/assets/b67f4566-56ed-4d70-ad36-d077a4be896b)  
Untuk membuka VirtualBox dan login ke halaman root, pertama, buka aplikasi VirtualBox di komputer dan pilih mesin virtual yang ingin dijalankan. Setelah itu, klik tombol Start dan tunggu hingga sistem operasi dalam mesin virtual selesai booting.  


2. buka terminal lalu install SSH Server  
![pict 17](https://github.com/user-attachments/assets/571f9c4f-137e-403d-a38a-ed52cab90cae)
![pict 11](https://github.com/user-attachments/assets/86acc012-0eab-431c-a64d-c2cb7e4acf22)  
Untuk menginstal SSH Server, buka aplikasi Terminal, lalu jalankan sudo apt update untuk memperbarui daftar paket. Setelah itu, ketik sudo apt install openssh-server dan tekan Enter; masukkan kata sandi jika diminta dan konfirmasi dengan mengetik Y saat diminta. Setelah instalasi selesai, verifikasi bahwa SSH Server aktif dengan mengetik sudo systemctl status ssh.


3. membuka dan mengkonfigurasi SSH Server, dengan perintah " nano /etc/ssh/sshd_config "  
![pict 13](https://github.com/user-attachments/assets/3b58bbfe-ed1a-4b4a-8289-c2eb9848dbb0)  
Untuk membuka dan mengonfigurasi SSH Server, buka terminal dan jalankan perintah sudo nano /etc/ssh/sshd_config. Ini akan membuka file konfigurasi SSH menggunakan editor teks Nano. Di dalam file ini, Anda dapat mengubah pengaturan seperti port, izin root login, dan opsi lainnya sesuai kebutuhan. Setelah selesai mengedit, simpan perubahan dengan menekan Ctrl + O, lalu  Enter lalu Ctrl + X untuk konfirmasi, dan Enter untuk menyimpan di lokasi yang sama. Terakhir, restart SSH Server dengan perintah sudo systemctl restart ssh agar perubahan diterapkan.  


4. membuka dan mengkonfigurasi network interfaces, dengan perintah " nano /etc/network/interfaces "  
![pict 7](https://github.com/user-attachments/assets/97b71766-fc78-495a-b1c3-425f5a8c4099)  
Untuk membuka dan mengonfigurasi network interfaces, buka terminal dan jalankan perintah sudo nano /etc/network/interfaces. Ini akan membuka file konfigurasi jaringan menggunakan editor teks Nano. Dalam file ini, Anda dapat mengatur konfigurasi jaringan seperti alamat IP statis, gateway, dan DNS. Setelah melakukan perubahan, simpan konfigurasi dengan menekan Ctrl + O, lalu Enter kemudian Ctrl + X untuk konfirmasi, dan Enter untuk menyimpan.


5. membuka dan mengkonfigurasi ip address dengan membuka kontrol panel  
![pict 15](https://github.com/user-attachments/assets/c87a1543-b005-4875-8eb1-b817df8a8adc)  
Untuk membuka dan mengonfigurasi alamat IP melalui Control Panel, pertama, buka Control Panel dan masuk ke Network and Sharing Center. Pilih jaringan yang ingin dikonfigurasi, lalu klik Properties. Di jendela properti, pilih Internet Protocol Version 4 (TCP/IPv4) dan klik Properties. Di sini, Anda dapat mengatur IP secara manual dengan memilih opsi Use the following IP address dan memasukkan alamat IP, subnet mask, dan default gateway yang diinginkan. Setelah selesai, klik OK untuk menyimpan pengaturan, lalu tutup semua jendela konfigurasi untuk menerapkan perubahan.  


6. memastikan ip address bisa saling terhubung (ping)  
* ping virtualbox  
![pict 2](https://github.com/user-attachments/assets/6bd8ebcc-cdda-4297-b4c6-3c0089597035)  
* ping di CMD  
![pict 18](https://github.com/user-attachments/assets/00110c63-63b1-432b-b2c6-6f722a425ba5)  
Untuk memastikan alamat IP dapat saling terhubung, buka Command Prompt atau Terminal dan gunakan perintah ping diikuti oleh alamat IP tujuan, misalnya ping 192.168.5.1. Jika koneksi berhasil, akan muncul balasan dengan waktu respons dari perangkat tujuan, menunjukkan bahwa kedua perangkat saling terhubung. Jika gagal, periksa kembali konfigurasi jaringan dan pastikan tidak ada firewall atau aturan keamanan lain yang memblokir koneksi.


7. masukkan ke aplikasi puTTY dan masukkan ip address () dengan pott 40  
![pict 19](https://github.com/user-attachments/assets/fae6ad4b-addb-421c-b4c7-9ece83eae0ae)  
Untuk masuk ke aplikasi PuTTY, buka aplikasi PuTTY di komputer Anda. Di bagian Host Name (or IP address), masukkan alamat IP tujuan, yaitu 192.168.5.1. Di kolom Port, masukkan angka 40. Pastikan Connection type disetel ke SSH jika menggunakan SSH, lalu klik Open untuk memulai koneksi. Jika berhasil, PuTTY akan menampilkan prompt login untuk masuk ke server dengan IP dan port yang ditentukan.



8. login ke halaman root pada aplikasi putty  
![pict 12](https://github.com/user-attachments/assets/27830c29-926a-4cbb-b8f0-cccaff2aff19)  
Untuk login ke halaman root menggunakan aplikasi PuTTY, setelah membuka PuTTY dan memasukkan alamat IP serta port, klik Open untuk memulai koneksi. Jika ini adalah koneksi pertama ke server, Anda mungkin akan melihat peringatan keamanan; klik Yes untuk melanjutkan. Kemudian, pada prompt login yang muncul, masukkan username root dan tekan Enter. Setelah itu, masukkan kata sandi untuk akun root dan tekan Enter lagi. Jika informasi yang dimasukkan benar, Anda akan berhasil login ke halaman root dan dapat menjalankan perintah administratif di server.  

9. perangkat sudah bisa dikendalikan menggunakan metode SSH Server.  


***

## **Kesimpulan**  

SSH (Secure Shell) memungkinkan pengguna untuk mengakses server dengan aman dari jarak jauh. Dengan menggunakan perintah SSH di terminal, kita dapat terhubung ke server Debian dan menjalankan berbagai perintah seolah-olah kita berada langsung di server tersebut. Praktikum ini menunjukkan cara mengamankan koneksi dan mengelola server berbasis OS Debian secara efisien, sehingga mempermudah administrasi server dan pengelolaan sistem tanpa harus hadir secara fisik di lokasi server.  