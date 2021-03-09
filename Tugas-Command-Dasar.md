LINUX adalah sistem operasi yang menggunakan kernel linux sebagai kernelnya. Linux merupakan proyek perangkat lunak bebas dan sumber terbuka terbesar didunia. Linux ini sendiri bersifat open sorce, yang beraarti kode kode sumber linux dapat digunakan, dimodifikasi dan didistribusikan secara bebas oleh siapapun.
Maka dari itu banyak pula perintah-perintah atau command dasar yang dimiliki oleh Linux tersebut. Disinilah kita mencoba beberapa command dasar diantaranya:
1. mkdir<br>
mkdir ini berfungsi untuk membuat directory(folder baru).<br>
Singkatan dari mkdir adalah Make Director<br>
Perintah: mkdir (nama folder yang ingin dibuat)<br>
 
2. ls -lah<br>
ls -lah berfungsi untuk memperlihatkan list directory(folder) yang lebih rinci<br>
Perintah: ls -lah<br>
 ![](https://user-images.githubusercontent.com/78775262/110438175-b3aa9100-80e8-11eb-84ba-ad41e22dda60.jpg)<br>
*catatan: dari foto diatas kita juga bisa melihat 2 folder yang kita buat di contoh command mkdir'

3. ls<br>
ls berfungsi untuk memperlihatkan list directory(folder) secara singkat<br>
Perintah: ls<br>
![](https://user-images.githubusercontent.com/78775262/110438184-b5745480-80e8-11eb-95bf-ef1ae5771eaf.jpg)
 
4. lspci<br>
lspci berfungsi untuk memperlihatkan spesifikasi hardware dari komputer yang digunakan<br>
Perintah: lspci<br>
![](https://user-images.githubusercontent.com/78775262/110438187-b6a58180-80e8-11eb-9e79-56d7ac9a70e9.jpg)
 
5. nano<br>
nano berfungsi untuk teks editor atau pengubah text<br>
Perintah: nano atau nano (nama folder/file)<br>
![](https://user-images.githubusercontent.com/78775262/110438243-c329da00-80e8-11eb-86a4-c86bb0bcc674.jpg)<br>
Hasil dari nano<br>

 
6. wget<br>
wget berfungsi untuk mengunduh berbagai macam file didalam linux<br>
Perintah: wget (link file yang ingin diunduh)<br>
 
7.	who<br>
who berfungsi untuk mengetahui siapa saja yang telah login<br>
Perintah: who<br>
 
8. cat<br>
cat berfungsi untuk menggabungkan file dan juga dapat membaca dan menyatuka file<br>
Perintah: cat /etc/group<br>
 
Hasil dari cat
 
9.	w<br>
w berfungsi untuk untuk mengetahui siapa saja yang login dan apa saja yang dilakukan<br>
 
10.	lsusb<br>
lsusb berfungsi untuk menampilkan list perangkat yang ada diport usb<br>
Perintah: lsusb<br>
 
11.	whoami<br>
whoami berfungsi untuk memeriksa nama user yang menjalankan script<br>
Perintah: whoami<br>
 
12.	cp<br>
cp berfungsi untuk meng-copy file dan directory(folder)<br>
Perintah: cp (nama file lama + nama file baru)<br>
 
13.	df -h<br>
df -h berfungsi untuk menampilkan space filesystem dari hardisk komputer<br>
Perintah: df -h<br>
 
14.	chown<br>
chown berfungsi untuk memberikan akses kepemilikin ke sebuah file atau directory(folder)<br>
Perintah: chown -R (user):(nama folder) (nama file)<br>
 
15.	chmod<br>
chmod berfungsi untuk memberikan akses permission<br>
Perintah: chmod (kode permission) (nama file)<br>
 
Hasilnya
 
16.	ifconfig<br>
ifconfig berfungsi untuk melihat alamat ip, menampilkan info konfigurasi jaringan yang sedang aktif dan lain-lain<br>
Perintah: ifconfig<br>
 
17.	apt-get install<br>
apt-get install berfungsi untuk menginstall sebuah paket atau tools yang diinginkan<br>
PerintahL apt-get install (nama paket/tools)<br>
 
18.	du<br>
du berfungsi untuk menampilkan ukuran data<br>
Perintah: du<br>
 
19.	find<br>
find berfungsi untuk mencari fila yang diinginkan<br>
Perintah: find atau find (nama file)<br>
 
20.	groupadd<br>
groupadd berfungsi untuk membuat group baru<br>
Perintah: groupadd (nama group yang diinginkan)<br>
 
21.	groupdel<br>
groupdel berfungsi untuk menghapus group yang sudah ada<br>
Perintah: groupde (nama group yang ingin dihapus)<br>
 
22.	hostname<br>
hostname berfungsi untuk memberitahu nama host/network<br>
Perintah: hostname<br>
 
23.	mv<br>
mv berfungsi untuk mengubah nama file atau directory(folder)<br>
Perintah: mv (nama folder lama) (nama folder baru)<br>
 
24.	apt-get update<br>
apt-get update berfungsi untuk mengupdate paket atau repository<br>
Perintah: apt-get update<br>
 
25.	apt-get remove<br>
apt-get remove berfungsi untuk menghapus paket atau tools<br>
Perintah: apt-get remove (nama paket)<br>
 
26.	apt search<br>
apt search berfungsi untuk mencari dan menampilkan info terperinci mengenai suatu paket<br>
Perintah: apt search (nama paket)<br>
 
27.	env<br>
env berfungsi untuk mencetak informasi lingkungan<br>
Perintah: env<br>
 
28.	history<br>
history berfungsi untuk mengecek kembali(review) command yang sudah ditambahkan sebelumnya<br>
Perintah: history<br>
 
29.	less<br>
less berfungsi untuk menampilkan konten file dari suatu halaman/file<br>
Perintah: less (nama file)<br>
 
Hasilnya
 
27.	ps ax<br>
ps ax berfungsi untuk menampilkan proses yang menggunakan kata kunci<br>
Perintah: ps ax<br>
 
28.	pwd<br>
pwd berfungsi untuk mencari path dari directory(folder) yang digunakan<br>
Perintah: pwd<br>
 
29.	su<br>
su berfungsi untuk mengubah/beralih user yang ingin digunakan<br>
Perintah: su (nama user yang ingin digunakan)<br>
 
30.	tail<br>
tail berfungsi untuk menampilkan 10 baris terakhir dari suatu file atau jika kita gunakan -n maka hanya akan menampilkan kata/kalimat dari baris terakhir dari angka yang diinginkan<br>
Perintah: tail -n (angka baris yang ingin ditampilkan) (nama file)<br>
 
31.	tar<br>
tar berfungsi untuk mengompres serangkaian file atau folder<br>
Perintah: tar -czf namafile.tar.gz namafile<br>
 
32.	gzip<br>
gzip berfungsi untuk mengompres dan mendekompresi file, jika gzip ditambahkan -k gzip tidak akan menghapus file input(file asli) setelah proses kompres<br>
Perintah: gzip -k (namafile)<br>
 
33.	unzip<br>
unzip berfungsi untuk menguji dan mengekstrak arsip yang terkompresi dengan ekstensi zip<br>
Perintah: unzip -e namafile.zip<br>
 
34.	zip<br>
zip berfungsi untuk mengekstrak file yang berada dilinux<br>
Perintah: zip (nama folder untuk menaruh file yang ingin diekstrak).zip (file yang ingin di ekstrak)<br>
 
35.	useradd<br>
useradd berfungsi untuk menambahkan user pada linux<br>
Perintah: user (nama user yang baru)<br>
 
Maka user akan terdaftar di cat /etc/group
 
36.	userdel<br>
userdel berfungsi untuk menghapus user yang sudah ada<br>
Perintah: userdel (nama user yang ingin dihapus)<br>
 
Maka user akan menghilang
 
37.	vi/vim<br>
vi berfungsi untuk menampilkan isi dari sebuah file<br>
Perintah: vi (nama file)<br>
 
Hasilnya akan seperti ini
 
38.	cal<br>
cal berfungsi untuk menampilkan kalender bulan saat ini<br>
Perintah: cal<br>
 
39.	cd<br>
cd berfungsi untuk mengubah atau masuk ke directory(folder)<br>
Perintah: cd (nama directory)<br>
 
40.	cd ..<br>
cd .. berfungsi untuk berpindah directory(folder) sebelumnya<br>
Perintah: cd ..<br>
 
41.	date<br>
date berfungsi untuk menampilkan tanggal saat ini<br>
Perintah: date<br>
 
42.	ps<br>
ps berfungsi untuk snapshoot saat ini<br>
Perintah: ps
 
43.	touch<br>
touch berfungsi untuk membuat file baru<br>
Perintah: touch (namafile)<br>
 
44.	rm<br>
rm berfungsi untuk menghapus file atau folder<br>
Perintah: rm (nama file yang ingin dihapus)<br>
 
45.	reboot<br>
reboot berfungsi untuk merestart ulang linux<br>
Perintah: reboot<br>
 

