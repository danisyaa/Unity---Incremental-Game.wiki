Welcome to the Unity---Incremental-Game wiki!

Word Document : 
https://drive.google.com/drive/folders/1MX9C5BlM0FmcLnvItLTHA4J_BsUli-2f?usp=sharing

# **Technical Design Document**

![](RackMultipart20211008-4-99ybky_html_16f89748a8082b37.png)

# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **09 – 09 - 2021** | 0.0 | Rizqi Danisya Krisna | Initial Document |
| **30 – 09 - 2021** | 0.1 | Rizqi Danisya Krisna | Penambahan fitur : Save/Load Local &amp; Cloud. Menggunakan FireBase Cloud Save |
|
 |
 |
 |
 |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental Game merupakan sebuah Idle Casual Game di mana player hanya melakukan tap untuk menambah coin serta meng upgrade tingkat pendapatan coin dengan coin yang sudah dikumpulkan dari tap .

  1. _ **Purpose &amp; Objective** _

Incremental ditargetkan untuk pemain casual, terutama pemain game yang hanya bermain ketika bosan atau jenuh dan dapat dimainkan di sela-sela aktifitas para pemain.

Target utama dalam game ini adalah mengumpulkan coin sebanyak-banyaknya dan membuka tingkatan pendapatan coin agar mendapat penghasilan coin per tap yang lebih besar. Pemain akan melakukan tap dan mendapat coin. Coin ini dapat digunakan untuk membuka tingkat pendapatan per tap yang lebih besar.

  1. _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut :

- Penambahan gold ketika coin di tap.
- Tingkat penghasilan yang dapat dibuka ketika coin sudah mencapai angka yang cukup
- Tingkat penghasilan yang ketika dibuka akan meningkatkan jumlah coin per tap nya.

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Android 4.4W &#39;KitKat&#39; Api Level 20

**RAM** : 1024

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | jdk\_v1.8.0 and jre\_v1.8.0 |
| **Prog** | Unity | **Ver 2018.3.3f1** |

  2. _ **Engines &amp; Middleware** _

Game ini akan dibuat dengan menggunakan Unity Game Engine.

  1. _ **File Format** _

| **Assets** | .png | Image used in game |
| --- | --- | --- |
| **Code Script** | .cs | Game script |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform** | Android Mobile |
| **Programming language** | C# |

1. **Technical Feature**
  1. _ **Upgraded Coin Revenue Level** _

_Penjelasan fitur dan problem yang dihadapi, dan solusinya_

Fitur Upgrade jumlah pendapatan coin.

    1. **Solution 1**

Menggunakan if statement. Jadi jika kita meng-tap gambar coin, maka coin akan bertambah sesuai current coin/ coin sekarag yang tercatat saat itu.

    1. **Solution 2**

**-**

    1. **Selected Implementation**

_Solusi yang dipilih dan alasannya_

Kita akan mendeklarasikan coin sekarang/current coin. Dan sistem tap dan method add gold nya akan mengambil nilai dari variable current coin yang ada. Jadi nilai current coin ini akan terus meningkat sesuai tingkatan game yang sudah dibuka atau dicapai.

  1. _ **Audio** _

_Penjelasan fitur dan problem yang dihadapi, dan solusinya_

Game akan menggunakan Audio agar gameplay t

    1. **Solution 1**

_Audio Source_ akan digunakan dalam mengatur audio. Audio Source ini akan diatur melalui Script.

    1. **Solution 2**

**-**

    1. **Selected Implementation**

_Solusi yang dipilih dan alasannya_

_Audio Source_ akan digunakan dalam mengatur audio. Audio Source ini akan diatur melalui Script. Dengan menggunakan audio source, proses mengatur audio dan moment kapan harus keluar akan lebih mudah dan efisien waktu serta codingan.

1. **Technical Design**
  1. _ **Class Diagram** _

![](RackMultipart20211008-4-99ybky_html_ca0941ccf74e121e.png)

  1. _ **Activity Diagram** _

![](RackMultipart20211008-4-99ybky_html_4066a3945a0e6a1.png)

1. **Administrative Data**
  1. _ **Server** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain name |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

  2. _ **Database** _

| Item | Value | Note |
| --- | --- | --- |
| Host IP |
 |
 |
| Domain name |
 |
 |
| Server username |
 |
 |
| Sserver password |
 |
 |
| DB username |
 |
 |
| DB password |
 |
 |

  3. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google store account |
 |
 |
| Apple developer id |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

1. **Reusable Codes**

_Dokumentasikan seluruh reusable code dalam project bila ada._

  1. _ **Modul A** _
    1. **Description**

Modul ini digunakan untuk mengimplementasikan dsb

Modul ini terdiri dari class bernama

    1. **How to Use**

1. **Other Notes**

_Notes lain yang perlu dicatat dalam project yang ada._