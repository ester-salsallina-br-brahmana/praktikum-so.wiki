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


2. buka terminal lalu install SSH Server  
![pict 17](https://github.com/user-attachments/assets/571f9c4f-137e-403d-a38a-ed52cab90cae)
![pict 11](https://github.com/user-attachments/assets/86acc012-0eab-431c-a64d-c2cb7e4acf22)


3. membuka dan mengkonfigurasi SSH Server, dengan perintah " nano /etc/ssh/sshd_config "  
![pict 13](https://github.com/user-attachments/assets/3b58bbfe-ed1a-4b4a-8289-c2eb9848dbb0)


4. membuka dan mengkonfigurasi network interfaces, dengan perintah " nano /etc/network/interfaces "  
![pict 7](https://github.com/user-attachments/assets/97b71766-fc78-495a-b1c3-425f5a8c4099)


5. membuka dan mengkonfigurasi ip address dengan membuka kontrol panel  
![pict 15](https://github.com/user-attachments/assets/c87a1543-b005-4875-8eb1-b817df8a8adc)


6. memastikan ip address bisa saling terhubung (ping)  
![pict 2](https://github.com/user-attachments/assets/6bd8ebcc-cdda-4297-b4c6-3c0089597035)
![pict 18](https://github.com/user-attachments/assets/00110c63-63b1-432b-b2c6-6f722a425ba5)


7. masukkan ke aplikasi puTTY dan masukkan ip address () dengan pott 40  \
![pict 19](https://github.com/user-attachments/assets/fae6ad4b-addb-421c-b4c7-9ece83eae0ae)



8. login ke halaman root pada aplikasi putty  
![pict 12](https://github.com/user-attachments/assets/27830c29-926a-4cbb-b8f0-cccaff2aff19)


***

## **Kesimpulan**  

SSH (Secure Shell) memungkinkan pengguna untuk mengakses server dengan aman dari jarak jauh. Dengan menggunakan perintah SSH di terminal, kita dapat terhubung ke server Debian dan menjalankan berbagai perintah seolah-olah kita berada langsung di server tersebut. Praktikum ini menunjukkan cara mengamankan koneksi dan mengelola server berbasis OS Debian secara efisien, sehingga mempermudah administrasi server dan pengelolaan sistem tanpa harus hadir secara fisik di lokasi server.  