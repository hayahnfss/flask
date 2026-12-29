---
date: 2026-12-29T09:00:00+07:00
title: "Routing"
group: ""
sorts: 4
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Perutean (Routing) yang ada flask"
---

## General

Perutean (Routing) pada Flask digunakan untuk menghubungkan URL dengan fungsi tertentu dalam aplikasi web. Dengan adanya routing, pengguna dapat mengakses halaman berdasarkan alamat URL yang telah ditentukan. 
Flask menggunakan decorator @app.route() untuk menentukan alamat URL dan fungsi yang akan dijalankan ketika halaman tersebut dibuka.

## Attribute

- app.route() : Digunakan untuk menghubungkan URL dengan fungsi.
- / : Menunjukkan halaman utama aplikasi.
- def : Digunakan untuk mendefinisikan fungsi Python.
- return : Digunakan untuk mengembalikan hasil atau tampilan halaman.
- index() : Fungsi untuk menampilkan halaman utama.
- hello() : Fungsi untuk menampilkan halaman sapaan.

## Example

###  code snipet 1

from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "Selamat Datang di Website Saya!"

@app.route("/profil")
def profil():
    return "Ini adalah halaman profil."

@app.route("/kontak")
def kontak():
    return "Silakan hubungi kami melalui halaman kontak."

if __name__ == "__main__":
    app.run(debug=True)

###  code snipet 2


###  code snipet 3


###  code snipet 4


###  code snipet 5

## Security and Privacy
Routing perlu diperhatikan dari sisi keamanan karena setiap URL dapat memberikan akses ke fungsi tertentu dalam aplikasi. Oleh karena itu, halaman yang berisi informasi pribadi atau fitur khusus perlu diberikan pembatasan akses agar tidak dapat dibuka oleh pengguna yang tidak berwenang.

## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: URL Routing.
- Decorator: @app.route().
- Fungsi: Menghubungkan URL dengan fungsi aplikasi.
- Output: Halaman web berdasarkan URL.

## Spesifications

## Compability

Routing Flask dapat digunakan bersama HTML, CSS, JavaScript, dan template Jinja untuk membangun halaman web yang lebih interaktif.

## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
