# Technical Design Document - Incremental Game

## Content Version History
| Time               | Version       | Author        | Changes / Improvement |
| -------------      | ------------- | ------------- | --------------------- |
| 11 September 2021  | 0.0           | Henry.T       | Initial Document      |
| 1 Oktober 2021     | 1.0           | Henry.T       | Membuat Repo baru dengan menambahkan readme, menambah 2 branch pada repository, menambah fitur penyimpanan lokal dan cloud pada game. |

## Table of Content
- Template Version History
- Content version history
- Table of Content
1. Introduction
2. Technical Overview

   2.1. Target System Requirements

   2.2. Tools Used

   2.3. Engines & Middleware

   2.4. File Format

   2.5. Technical Code

3. Technical Feature

   3.1. Feature A

   3.2. Feature B

4. Technical Design

   4.1. System Architecture

   4.2. Class Diagram

   4.3. Database Diagram

5. Administrative Data

   5.1. Server

   5.2. Database

   5.3. Other

6. Reusable Codes

   6.1. FB Module

   6.2. Blablabla Module

## 1. Introduction
Incremental Game adalah game yang dimainkan dengan cara mengklik-koin agar koin yang kita dapatkan bertambah, adapun fitur otomatis mendapatkan koin jika player sedang tidak bisa meng-klik koin. Dengan koin yang sudah didapatkan maka player bisa meng-unlock beberapa fitur untuk memudahkan player mendapatkan koin.

### 1.1 Purpose and Objective
Obcetive atau tugas dari game ini adalah mengumpulkan koin sebanyak - banyaknya. Target pemain untuk game ini adalah pemain yang mempunyai waktu sedikit dan bermain di sela - sela waktu aktifitas pemain.

### 1.2 Project Scope
Implementasi dari Game ini adalah :
- Fitur mendapatkan koin secara manual dan otomatis
- Fitur unlock untuk mempermudah mendapatkan koin
- Fitur Achievement ketika meng-unlock
- Fitur local save dan cloud save, jika save memakai cloud tidak akan hilang walaupun berpindah device

## 2. Technical Overview
### 2.1 Target System Requirements
- Platform/OS: Android 9 API level 28
- RAM: 512MB

### 2.2 Tools Used
| Users         | Tool              | Use Version   | 
| ------------- | -------------     | ------------- |
| Prog          | Visual Studio Code| 1.60.1        |
| Prog          | Unity             | 2018.3.3f1    |
| Prog          | Firebase          | 8.3           |  

### 2.3 Engines & Middleware
Pembuatan Singleton pada script.

### 2.4 File Format
| File Type  | Extension  | Description           | 
| -----------| -----------| --------------------  |
| Asset      | .png       | Sprite used in game   |
| Script     | .cs        | Scripts used by unity |
| json       | .json      | File used by firebase | 

### 2.5 Technical Code

**2.5.1 Technical specification**
| Type                | Description                      |
| ------------------- | -------------------------------- |
|Platform             |	Desktop, Window 10 & Android     |
|Programming Language |	C#                               |

## 3. Technical Feature
### 3.1 Auto Collect System
Fitur ini berguna untuk mendapatkan koin secara otomatis, pemain yang sedang tidak bisa meng-klik area koin untuk mendapatkan koin akan lebih terbantu oleh fitur ini.

**3.1.1 Solution 1**

Pada game ini diberikan fitur auto collect system, dengan fitur ini walaupun pemain tidak meng-klik area koin 
tetap bisa mendapatkan koin dengan jumlah yang ditentukan oleh system auto collect.

**3.1.2 Solution 2**

Pada game ini diberikan fitur upgrade, dengan fitur ini pemain dapat meningkatkan auto collect system 
dan juga mendapatkan koin lebih banyak ketika diklik di area koin berdasarkan level 
peningkatan yang sudah dibeli sebelumnya.

**3.1.3 Selected Implementation**

Solusi kedua memiliki sisi fun terhadap user yang meningkatkan kemampuan klik dalam mengumpulkan koin dengan berinteraksi langsung kepada game.

### 3.2 Local save & Cloud save
Fitur ini bisa menyimpan permainan yang sudah dimainkan oleh pemain. Ketika membuka kembali game tersebut maka pemain tidak perlu lagi mengulang permainan dari awal dan bisa melanjutkan sesuai pemain tersebut terakhir bermain.

**3.2.1 Solution 1**

Pada game ini diberikan fitur Local save. Dengan fitur ini walaupun pemain keluar dari game yang sedang dimainkan, tetapi saat pemain membuka gamenya kembali maka gamenya akan melanjuti sesuai pemain berhenti memainkan game sebelumnya. Kekurangan pada fitur ini adalah jika device yang digunakan berbeda atau save file nya terhapus maka pemain akan mengulang game nya dari awal.

**3.2.2 Solution 2**
Pada game ini diberikan fitur Cloud save. Dengan fitur ini walaupun pemain keluar dari game yang sedang dimainkan, tetapi saat pemain membuka gamenya kembali maka gamenya akan melanjuti sesuai pemain berhenti memainkan game sebelumnya. Kekurangan pada fitur ini adalah jika pemain memainkan game tidak menggunakan internet maka cloud save tidak akan berfungsi. Kelebihan fitur ini jika user mengganti device maka sistem save pada cloud tetap ada karena save ini bergantung pada internet.

**3.2.3 Selected Implementation**

Kedua solusi memiliki sisi fun terhadap user karena user tidak harus mengulang game dari awal lagi dan bisa melanjutkan game yang sekirannya sudah lama dimainkan.

## 4. Technical Design
### 4.1 Class Diagram
![](https://cdn.discordapp.com/attachments/518459158261923841/895367639742943252/unknown.png)

### 4.2 Activity Diagram
![](https://cdn.discordapp.com/attachments/518459158261923841/895346722673393726/unknown.png)

## 5. Administrative Data
### 5.1 server/cloud database
| Item                     | Value	                                        | Note                       |
| -------------------------| ---------------------------------------------------| -------------------------- |
| Host Ip	           | Dyanamic ip	                                | ip firebase berubah - ubah |
| Domain Name	           | gs://dilo---incremental-game-a05c2.appspot.com	| Storage Firebase           |
| Google Firebase Account  | henry.535180120@stu.untar.ac.id	                | Email Firebase             |

## 6. Reusable Codes
### 6.1 UserDataManager.Progress.Gold

**6.1.1 Description**

Modul ini digunakan untuk menyimpan nilai koin dalam game. Jika pemain terus meng-klik koin, maka nilai modul dapat meningkat. Dan jika nilai modul digunakan untuk meng-upgrade, maka nilai modul dapat berkurang.

**6.1.2 How to Use**

Modul ini digunakan saat kita ingin menambah atau mengurangi koin dalam permainan. Modul ini juga bisa digunakan sebagai perbandingan pada harga upgrade. Contoh: jika, nilai modul < harga barang, maka pemain tidak dapat meng-upgrade.

### 6.2 GameManager.AddGold(Double value)

**6.2.1 Description**

Modul ini digunakan untuk menambahkan nilai koin ke dalam game. Nilai modul UserDataManager.Progress.Gold otomatis akan meningkat sesuai dengan nilai parameternya, dan menyimpan pencapaian pemain dengan memanggil modul UserDataManager.Save(bool uploadToCloud = false).

**6.2.2 How to Use**

Modul ini digunakan saat kita ingin menambah/mengurangi koin di dalam game. Contoh : Saat memanggil modul GameManager.Instance.AddGold (-upgradeCost) di script TapArea.CS setelah meng-upgrade, yang akan mengurangi nilai koin dalam game.

### 6.3 UserDataManager.Save(bool uploadToCloud = false)

**6.3.1 Description**

Modul ini digunakan untuk menyimpan pencapaian pemain ke penyimpanan local dan cloud.

**6.3.2 How to Use**

Jika ingin menyimpan suatu pencapaian pemain ke cloud atau local storage, maka kita tinggal memanggil modul tersebut. Apabila kita ingin menyimpannya ke cloud storage maka beri nilai true pada parameter dalam modul.