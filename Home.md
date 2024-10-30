# Nama   :Sherli Amelia
# Nim    :09011282227097 
# Kelas  :SK3A

# REMOTE UBUNTU SERVER PADA SSH : 
**Linux Server** adalah sistem operasi berbasis Linux yang dioptimalkan untuk menjalankan fungsi server seperti web hosting, database, aplikasi, dan layanan jaringan lainnya. Distribusi Linux populer yang sering digunakan sebagai server mencakup Ubuntu Server, CentOS, Debian, dan Red Hat Enterprise Linux (RHEL). Linux Server dikenal karena kehandalannya, efisiensi sumber daya, dan tingkat keamanan tinggi yang melindungi dari serangan serta menjaga data. Keunggulannya antara lain:

1. **Keamanan Tinggi**: Mendukung autentikasi yang kuat, firewall, dan protokol enkripsi.
2. **Stabilitas dan Skalabilitas**: Mampu menangani beban kerja besar dan berjalan tanpa perlu reboot dalam waktu lama.
3. **Open Source**: Fleksibel dan dapat dimodifikasi tanpa biaya lisensi.
4. **Dukungan Virtualisasi dan Kontainerisasi**: Linux mendukung teknologi seperti Docker dan Kubernetes, sehingga ideal untuk kebutuhan cloud dan server virtual.

**Remote Server**, di sisi lain, adalah server yang dapat diakses dan dikelola dari jarak jauh menggunakan koneksi jaringan. Dengan menggunakan protokol seperti SSH (Secure Shell), pengguna bisa menjalankan perintah, mengelola file, dan mengendalikan sistem dari perangkat lain tanpa harus hadir secara fisik di lokasi server. Remote Server memungkinkan efisiensi yang besar karena administrator dapat mengontrol beberapa server dari mana saja, asalkan terhubung ke internet atau jaringan yang sama. 

Ketika menggunakan **Linux Server sebagai Remote Server**, protokol SSH biasanya digunakan untuk mengamankan akses. Setelah server Linux diatur untuk menerima koneksi SSH, administrator dapat mengelola server dari jarak jauh dengan cara yang aman dan terenkripsi, memastikan perlindungan data dan kelancaran operasional.

# Langkah-langkah pada remote server dengan ssh :

# 1.#  menginstal Openssh pada terminal ubuntu server
![image](https://github.com/user-attachments/assets/1bad028d-7b04-489d-8452-3e7385886066)

# 2.# kemudian ketik start dan cek status service pada openssh
![image](https://github.com/user-attachments/assets/7e70ea90-c95b-429d-8e1e-6a9c4e406d6d)

# 3.# mengganti port ssh menjadi 40 ( nano /etc/ssh/sshd_config)
![image](https://github.com/user-attachments/assets/18dbc6b8-44f7-4567-a341-1c480ee70df1)

# 4.# mengecek alamat ip 
![image](https://github.com/user-attachments/assets/6d77ecce-a6dc-4c1d-a7ff-4aa36579f08a)

# 5. # membuka aplikasi putty dan memasukkan ip dan port 40
![image](https://github.com/user-attachments/assets/0c303025-7893-4f96-9004-9a1b1c4c3246)

# 6.# jika sudah koneksi maka akan tampil login pada putty
![image](https://github.com/user-attachments/assets/3e048dc5-93a4-43ce-833e-275ec7d011f5)






