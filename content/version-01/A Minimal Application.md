---
date: 2026-12-29T09:00:00+07:00
title: "A Minimal Application"
group: ""
sorts: 1
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan A Minimal Application dari flask"
---

## General
Flask merupakan framework Python yang dapat digunakan untuk membuat aplikasi web. 
Untuk membuat aplikasi Flask yang paling sederhana, kita perlu mengimpor kelas Flask, membuat instance aplikasi, dan menentukan URL menggunakan route().
 Aplikasi ini akan menampilkan pesan “Hello, World!” pada browser ketika dijalankan.
## Attribute
- Flask : Kelas yang digunakan untuk membuat aplikasi Flask.
- app : Variabel yang menyimpan instance aplikasi Flask.
- __name__ : Digunakan untuk mengetahui lokasi modul atau paket aplikasi.
- route() : Digunakan untuk menentukan URL yang akan memanggil fungsi.
- hello_world() : Fungsi yang menampilkan pesan pada browser.
- --app : Digunakan untuk menentukan nama aplikasi yang akan dijalankan.
- --host : Digunakan untuk menentukan alamat jaringan server.
## Example

###  code snipet 1

from flask import Flask

###  code snipet 2

app = Flask(__name__)

###  code snipet 3

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"

###  code snipet 4

flask --app hello run

###  code snipet 5

flask run --host=0.0.0.0

## Security and Privacy

Pada pengaturan awal, server Flask hanya dapat diakses melalui komputer sendiri. Hal ini bertujuan untuk menjaga keamanan aplikasi, terutama ketika mode debugging digunakan. 
Penggunaan server secara eksternal perlu memperhatikan keamanan dan privasi karena aplikasi dapat diakses oleh perangkat lain dalam jaringan.

## Technical Summary

## Spesifications


## Compability


## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
