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

7. Other Notes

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
| Type   | Description |
|Platform :	Desktop, Window 10
|Programming Language	C#
    2.5.1 Technical specification