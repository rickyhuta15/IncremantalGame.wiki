Welcome to the IncremantalGame wiki!

## Technical Design Document (InCremental Game)

### Content version history
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/Tabelcontent.png)

### Table of Content
### Content version history1
### 1.	Introduction3
### 1.1	Purpose & Objective3
### 2.1	Project Scope3
### 2.	Technical Overview3
### 2.1	Target System Requirements3
### 2.2	Tools Used3
### 2.3	Engines & Middleware3
### 2.4	File Format3
### 2.5	Technical Code4
### 3.	Technical Feature4
### 3.1	TAP Area4
### 3.2	Auto Collect4
### 3.3	Achievment4
### 3.4	BackSound And Sound Efek5
### 4.	Technical Design6
### 4.1	Class Diagram6
### 4.2	Activity Diagram7
### 5.	Administrative Data8
### 5.1	Other8
### 6.	Other Notes8
##
### 1 Introduction
Incremental game adalah game tap sederhana yang dimana pelayer di minta mentap pada area yang telah di sedikan dan mendapatkan koin dan membuka level dengan minimal koin. Game ini juga mengimplemantisikan inheritance dalam Object-Oriented Programming (OOP) .

### 1.1	Purpose & Objective
Incremental adalah game untuk saat saat santai/senggang target utama permainan ini adalah mengumpulkan koin sebanyaknya dan membuka level yang telah di berikan minimal koin untuk membuka nya, pemain akan melihat koin dan mentap nya agar mendapatkan koin

### 1.2	Project Scope
* sistem Auto Collect Resource
* Mengimplementasi fitur Unlock dan Upgrade Resource
* implementasi Achievement dalam Game

##

### 2	Technical Overview
### 2.1	Target System Requirements
Platform/OS: Andoroid 4.1 Api level 16
RAM:512 MB
### 2.2	Tools Used
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/Tabeltools%20used.png)
### 2.3	Engines & Middleware
Game ini mengunakan Unity 2DGameEngine
### 2.4	File Format
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/Tabelfileformat.png)
##
### 2.5	Technical Code
### 2.5.1 Technical specification
![](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/Tabel%20Technical.png)
##
### 3 Technical Feature
### 3.1	TAP Area
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Game Mebuat Area Tap Untuk Di Tap
### 3.1.1 Solution 1- Membuat Canvas dan di dalam nya membuat Tap Area
### 3.1.2 Solution 2- membuat script Tap area
Membuat script bernama Tap area dan ketika pemain mentap nilai bertambah
### 3.1.3	Selected Implementation
Canvas akan membuat area text dan memasukan script kedalam Canvas Image Tap Area agar ketika di tap koin akan muncul dan bertambah
##
### 3.2	Auto Collect
Penjelasan fitur dan problem yang dihadapi, dan solusinya 
Pemain akan mendapatkan koin secara auto dalam beberapa detik 
### 3.2.1 Solution 1- Menambahkan script Auto Collect pada script Game Manager
### 3.2.2 Selected Implementation
Menambahkan Script untuk membuat player mendaptkan koin dalam beberapa detik sekali
##
### 3.3 Achievment
Penjelasan fitur dan problem yang di hadapi dan solusinya
Pemain akan mendapatkan achievement ketika menaikan level
### 3.3.1 Solution 1-membuat canvas achievement pop up
Membuat Canvas achievement pop up agar ketiaka achievement muncul hanya sebentar saja
### 3.3.2 Solution 2-membuat script achievement
Membuat script yang membuat achievement hanya muncul sebentar
### 3.3.3 selected Implementation
Canvas achievement pop up dan memberikan script Achievment agar achievement muncul sebentar
##
### 3.4  BackSound dan SFX
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Pemain akan Memilik sound efek dan baksound agar permainan tidak sepi
### 3.4.1 Solution 1- membuat Audio Resource
Membuat Audio Resource di prefab backsound agar dapat membuat backsound
### 3.4.2 Solution 2- menambahkan audio source pada script tap area 
Menambahkan audio source pada script tap area agar ketika player men tap  akan ada sound efek yang membuat permainan tidak sepi
### 3.4.3 Solution 3- menambahkan audio source pada script Resource Control
Menambahkan audio source pada script Resource Control ketika menaikan level akan ada sound efek 
### 3.4.4 Solution 4- Menambahkan audio source pada script Achievment
Menambahkan audio source pada script Achievment agar ketika ada achievement baru aka nada sound efek
### 3.4.5 Selected Implementation
Membuat audio source di prefab baru yaitu back sound agar pemain tidak bosan saat bermain dan menambahkan sound efek dengan menambahkan audio source pada script Tap Text dan juga pada Achievment, Resource Control
##
### 4 Technical Design
### 4.1	Class Diagram
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/DiagramClass.png)
### 4.2	Activity Diagram
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/Diagram%20Activity.png)
##
### 5 Administrative Data
### 5.1	Other
![img](https://raw.githubusercontent.com/rickyhuta15/IncremantalGame/Part2/Picture/TabelOther.png)
##
### 6 Other Notes
Project game telah selesai dan dapat menyimpan file local dan file Cloud bila bermain mengunakan file cloud akan mengambil terakhir game yang tersimpan di firebase


 



