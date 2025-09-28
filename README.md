# Do Something on Linux Ubuntu

## Install Chrome (via .deb + dpkg)
Step 1 – Unduh Paket
```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb\
```
Step 2 - Install 
```
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

## Install Brave (via repo)
Step 1 - Install curl (jika belum ada)
```
sudo apt install apt-transport-https curl -y
```

Step 2 - Tambahkan GPG key Brave
```
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg \
https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg

```
Step 3 - Tambahkan repository Brave
```
echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg] \
https://brave-browser-apt-release.s3.brave.com/ stable main" \
| sudo tee /etc/apt/sources.list.d/brave-browser-release.list
```
Step 4 - Update list paket
```
sudo apt update
```
Step 5 - Install
```
sudo apt install brave-browser -y
```

## Install xampp (via run file)
Step 1 Unduh file installer (bisa dilakukan melalui website)
```
wget https://sourceforge.net/projects/xampp/files/XAMPP%20Linux/8.2.12/xampp-linux-x64-8.2.12-0-installer.run
```
Step 2 beri izin eksekusi file .run
```
chmod +x xampp-linux-x64-8.2.12-0-installer.run
```
Step 3 jalankan installer
```
sudo ./xampp-linux-x64-8.2.12-0-installer.run
```
Step 4 buka GUI xampp
```
sudo /opt/lampp/manager-linux-x64.run
```

## Install php (memungkinkan untuk berpindah versi php)
Step 1 Tambahkan PPA 
```
sudo add-apt-repository ppa:ondrej/php
```
Step 2
```
sudo apt update
```
Step 3 install versi php yang diperlukan
```
sudo apt install php8.2 php8.2-cli php8.2-fpm php8.2-mysql php8.2-mbstring php8.2-xml
sudo apt install php8.3 php8.3-cli php8.3-fpm php8.3-mysql php8.3-mbstring php8.3-xml
```
Step 4 Kelola versi php
```
sudo update-alternatives --config php
```
Step 5 cek php versi
```
php -v
```
## Install virtual box (via repo resmi oracle)
Step 1 Pasang dependensi
```
sudo apt install apt-transport-https curl gnupg -y
```
Step 2 Tambahkan GPG key VirtualBox
```
curl -fsSL https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/oracle-virtualbox.gpg
```
Step 3 Tambahkan repo VirtualBox\
\
Note :Untuk ubuntu versi 22 ubah noble -> jammy
        
```
echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/oracle-virtualbox.gpg] \
https://download.virtualbox.org/virtualbox/debian noble contrib" \
| sudo tee /etc/apt/sources.list.d/virtualbox.list
```
Step 4 update package list
```
sudo apt update
```
Step 5 install virtual box
```
sudo apt install virtualbox-7.0 -y
```
## Install Composer 
Step 1 Unduh Composer 
```
curl -sS https://getcomposer.org/installer -o composer-setup.php
```
Step 2 Verifikasi Installer (Opsional, tapi Direkomendasikan)\
\
Untuk memastikan installer tidak dimanipulasi, Anda bisa membandingkan checksum SHA-384-nya. Ambil checksum terbaru dari halaman resmi Composer dan bandingkan dengan checksum lokal.
Untuk mendapatkan checksum terbaru, kunjungi https://composer.org/download/ dan cari nilai di bawah "Installer Checksum".
Ganti SHASUM_YANG_TERBARU di bawah ini dengan nilai yang Anda dapatkan dari situs web 
```
php -r "if (hash_file('sha384', 'composer-setup.php') === 'SHASUM_YANG_TERBARU') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```
Step 3 Instal Composer secara Global
```
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
Step 4 cek versi
```
composer -V
```

## Install node menggunakan nvm (memungkinkan untuk berpindah versi)
Step 1
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
Step 2
```
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # Ini memuat nvm
```
Step 3 install versi lts atau versi yang spesifik
```
nvm install --lts
nvm install 20
```
Step 4 Mengubah versi
```
nvm use 20
nvm use 18
```
Step 5 
```
node -v
npm -v
```
Tambahan 
```
nvm ls //untuk melihat versi node yang telah terinstal
nvm current // unutk melihat versi node yang sedang aktiv
nvm uninstall 20 // menghapus node versi tertentu
```
## install vs code 
Step 1 install dependensi
```
sudo apt install apt-transport-https curl gpg -y
```
Step 2 Tambahkan GPG key Microsoft
```
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
```
Step 3 Tambahkan repo vs code
```
echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/microsoft.gpg] \
https://packages.microsoft.com/repos/code stable main" \
| sudo tee /etc/apt/sources.list.d/vscode.list
```
Step 4 Update package list
```
sudo apt update
```
Step 5 install vs code 
```
sudo apt install code -y
```

