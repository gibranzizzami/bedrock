---
date: 2026-12-24T09:00:00+07:00
title: "Dual Boot Instalasi"
sorts: 2
heros:
    lead_bold: Learn by Doing,
    lead_base: Not Just Watching
    feat:
        darks: guides-light.png
        light: guides-light.png
    action_1:
        name: Konten
        icon: ph-rocket-launch
        link: https://test.com
    action_2:
        name: Pengelola
        icon: ph-users
        link: https://test.com 
    init: init 5
    peel: Baca dan diskusikan
    desc: Panduan praktis yang mudah diikuti, mulai dari pengaturan dasar hingga tips   penggunaan harian di Radova Linux.
owner: gibran-zizzami
description: "Daftar rilis resmi Radova Linux berbasis chapter kepulauan Jepang dengan dukungan LTS dan pembaruan keamanan bulanan."
---

## Persiapan
Pertama, unduh file ISO Radova Linux melalui situs resminya, yaitu [radova](https://radova.org/) Klik tombol Download untuk memulai proses pengunduhan file ISO.
![link download](link-download.jpeg)

Setelah file ISO berhasil diunduh, kamu perlu memasukkannya ke dalam flashdisk agar dapat digunakan untuk menginstal Radova Linux. Untuk melakukannya, unduh aplikasi Rufus melalui situs resminya: [Download Rufus](https://rufus.ie/en/), kemudian klik download
![rufus 1](rufus-1.png)

Setelah membuka halaman unduhan, pilih dan unduh file "rufus-4.16.exe".
![rufus 2](rufus-2.png)

Jika proses pengunduhan sudah selesai, buka aplikasi Rufus. Tampilan aplikasi akan terlihat seperti gambar di bawah ini. Kemudian, klik tombol SELECT untuk memilih file ISO.
![rufus 3](rufus-3.png)

Cari dan pilih file ISO Radova Linux yang sebelumnya sudah kamu unduh.
![rufus 4](rufus-4.png)

Kemudian anda pilih GPT pada bagian Partition Schema
![rufus 5](rufus-5.png)

Pastikan pengaturan Rufus sudah sesuai dengan gambar berikut. Jika sudah, klik tombol START untuk memulai proses.
![rufus 6](rufus-6.png)

Pada opsi ini anda pilih opsi yang paling atas artinya anda akan memulai pembuatan iso pada flashdisk anda
![rufus 7](rufus-7.png)

Kemudian akan ada warning seperti ini untuk memberi tahu bahwa pembuatan iso akan menghapus semua isi pada flashdisk
![rufus 8](rufus-8.png)

Tahapan selanjutnya adalah membuat free space atau lokasi penyimpanan. Tahapan ini akan membuat ruang penyimpanan yang akan digunakan untuk instalasi Linux Radova. Ketik "Disk Management" di menu start dan pilih opsi "Create and format hard disk partitions".
![disk management](ketik-disk-management.jpg)

tampilan saat sudah masuk ke disk management seperti gambar di bawah.
![tampilan awal](tampilan-awal-disk-management.jpg)

Klik kanan pada partisi atau lokasi penyimpanan yang anda pilih lalu klik opsi "shrink volume".
![shrink volume](shrink-volume.jpg)

akan muncul tampilan seperti ini
![tampilan shrink volume](tampilan-shrink-volume.jpg)

Lalu anda isi jumlah partisi atau penyimpanan yang anda inginkan pada bagian "enter the amount of space to shrink in MB", total minimum partisi atau penyimpanan Linux Radova ini adalah 20GB. Total partisi atau penyimpanan ini yang nanti akan anda gunakan untuk Linux Radova anda.
![contoh total partisi](contoh-total-partisi.jpg)

Hasil dari shrink volume anda akan muncul seperti ini. Bagian unallocated itu adalah hasil dari shrink yang anda buat
![selesai shrink volume](tampilan-selesai-shrink-volume.jpg)

## Langkah pertama
Masuk ke instalasi radova dengan memilih menu Radova install menu (X86_64, UEFI) seperti gambar di bawah
![tampilan awal](tampilan-awal.jpg)

Ini adalah tampilan saat sudah masuk ke instalasi seperti gambar di bawah ini
![tampilan saat masuk](tampilan-saat-masuk-ke-instalasi.jpg)

## Langkah kedua
Lalu setelah masuk instalasi, ketik "radova-install" untuk memulai penginstalan
![ketik radova install](ketik-radova-install.jpg)

## Langkah ketiga
Setelah menjalankan perintah radova-install, kamu akan diminta memilih lokasi penyimpanan yang akan digunakan untuk memasang Linux Radova. Pilih partisi atau ruang penyimpanan Unallocated yang sudah kamu buat sebelumnya melalui Disk Management. Pastikan kamu memilih ruang penyimpanan yang benar agar instalasi tidak mengganggu partisi Windows atau data lainnya.
![pemilihan free space](pemilihan-free-space-dual-boot.jpeg)

## Langkah keempat
Setelah itu, anda mengisi username untuk Linux Radova anda
![input username](input-username.jpg)

contoh penginputannya seperti ini
![contoh input username](contoh-input-username.jpg)

## Langkah kelima
Setelah memasukkan username, kamu akan diminta membuat password atau kata sandi untuk akun Linux Radova. Masukkan password yang ingin digunakan, kemudian tekan Enter. Tidak perlu khawatir jika karakter password tidak terlihat saat diketik. Hal tersebut merupakan kondisi normal, bukan kesalahan atau error pada sistem.
![input password](input-password.jpg)

## Langkah keenam 
Setelah anda membuat password, anda akan membuat hostname yang berfungsi untuk memberi nama laptop atau PC anda. Anda dibebaskan membuat hostname sesuai dengan kenyamanan anda
![input hostname](input-hostname.jpg)

contoh mengisi hostname seperti berikut
![contoh input hostname](contoh-input-hostname.jpg)

## Langkah ketujuh
Langkah selanjutnya adalah anda memilih layout keyboard yang akan digunakan di Linux Radova anda. Anda bisa scroll kebawah untuk mencari layout keyboard yang cocok dengan anda
![pemilihan country](pemilihan-country.jpg)

## Langkah ke delapan
Langkah selanjutnya adalah anda memilih region sesuai dengan negara atau benua anda berada. Scroll kebawah untuk mencari negara atau benua anda
![pemilihan region](pemilihan-region.jpg)

## Langkah ke sembilan
Langkah selanjutnya adalah anda memilih kota tempat anda berada
![pemilihan kota](pemilihan-kota.jpg)

## Langkah ke sepuluh
Setelah semua data terisi, akan muncul hasil data yang anda isi. Anda memvalidasi hasil isian data anda, jika ada data yang tidak sesuai anda bisa mengetik "no", jika sudah sesuai anda ketik "yes" sesuai instruksi pada gambar berikut
![konfirmasi data](konfirmasi-data.jpg)

lalu setelah itu, anda bisa menunggu proses instalasi sampai selesai. Jika proses instalasi sudah selesai, tampilannya akan seperti berikut
![tampilan selesai install](tampilan-jika-sudah-selesai-install.jpg)

Ternyata semudah itu. Ayo lakukan sendiri dan mulai gunakan Linux Radova sebagai sistem operasi anda

