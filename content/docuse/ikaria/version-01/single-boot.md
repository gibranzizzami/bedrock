---
date: 2026-12-24T09:00:00+07:00
title: "Instalation"
sorts: 1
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
description: "Radova Linux Single Boot Installation Guide"
---

## Preparation
First, download the Radova Linux ISO file from the official website [Radova](https://radova.org/) Click the download button to start downloading the ISO file.
![download link](link-download.jpeg)

After downloading the ISO file, you need to copy it to a USB flash drive so you can use it to install Radova Linux. To do this, download Rufus from its official website:[Download Rufus](https://rufus.ie/en/)
![rufus 1](rufus-1.png)

Once you have clicked download, select the "rufus-4.16.exe" file.
![rufus 2](rufus-2.png)

Once the download is complete, open Rufus. You will see a window like the one below. Click the SELECT button to choose your ISO file.
![rufus 3](rufus-3.png)

Find and select the Radova Linux ISO file that you downloaded earlier.
![rufus 4](rufus-4.png)

Then, select "GPT" under the "Partition scheme" option.
![rufus 5](rufus-5.png)

The setup should look like this and then click the "START" button.
![rufus 6](rufus-6.png)

Select the top option to begin the process of writing the ISO to your flash drive.
![rufus 7](rufus-7.png)

A warning will appear, indicating that this process will erase all existing data on the flash drive.
![rufus 8](rufus-8.png)

## Step 1
Restart your PC or laptop and boot from the USB flash drive. When the boot menu appears, select Radova install menu (X86_64, UEFI) to start the installation.
![initial screen](tampilan-awal.jpg)

After selecting the option, you will enter the Radova Linux installation environment. The screen should look like the image below.
![screen upon entering the installer](tampilan-saat-masuk-ke-instalasi.jpg)

## Step 2
Once you enter the installation environment, type the following command: radova-install and then press Enter to start the installer.
![type radova-install](ketik-radova-install.jpg)

## Step 3
After typing "radova-install", you will be asked to select the PC or laptop storage to use for installing Radova. Since you are installing it with no other operating system, click "Yes, install".
![free space selection](pemilihan-free-space.png)

## Step 4
Next, enter a username for your Radova Linux. This username will be used when you log in to your system.
![username input](input-username.jpg)

Here is an example of how to enter it:
![username input example](contoh-input-username.jpg)

## Step 5
After entering your username, create a password for your Radova Linux system. Do not worry if nothing appears on the screen while typing. This is normal and your password is still being entered.
![password input](input-password.jpg)

## Step 6
Next, enter a hostname for your PC or laptop. A hostname is simply the name used to identify your computer on the network. You can choose any name you like.
![hostname input](input-hostname.jpg)

Here is an example of how to enter the hostname:
![hostname input example](contoh-input-hostname.jpg)

## Step 7
Next, select the keyboard layout you want to use on Radova Linux. You can scroll down to find the keyboard layout that suits you.
![country selection](pemilihan-country.jpg)

## Step 8
Next, select the region matching the country or continent you are in. Scroll down to find your country or continent.
![region selection](pemilihan-region.jpg)

## Step 9
Next, select the city where you are located.
![city selection](pemilihan-kota.jpg)

## Step 10
Once all information has been filled in, the data you entered will appear. Verify your entries: if any data is incorrect, type "no"; if everything is correct, type "yes", following the instructions in the image below.
![data confirmation](konfirmasi-data.jpg)

After that, wait for the installation process to complete. Once the installation is finished, the screen will look like this:
![installation complete screen](tampilan-jika-sudah-selesai-install.jpg)

It really is that easy. Try it yourself and start using Radova Linux as your operating system.

---
