---
date: 2026-12-29T09:00:00+07:00
title: "Variabel rules"
group: ""
sorts: 5
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Variabel rules yang ada flask"
---

## General
Standard Variables pada Flask digunakan untuk membuat URL yang bersifat dinamis. Dengan menggunakan variabel pada URL, pengguna dapat memasukkan data yang nantinya akan diterima oleh fungsi. Flask juga menyediakan beberapa jenis konverter untuk menentukan tipe data yang digunakan pada URL.

## Attribute

- string : Digunakan untuk menerima data berupa teks tanpa garis miring.
- int : Digunakan untuk menerima bilangan bulat positif.
- float : Digunakan untuk menerima bilangan desimal positif.
- path : Digunakan untuk menerima teks yang mengandung garis miring.
- uuid : Digunakan untuk menerima data dengan format UUID.

## Example

###  code snipet 1

from flask import Flask
from markupsafe import escape

app = Flask(__name__)

@app.route("/mahasiswa/<nama>")
def mahasiswa(nama):
    return f"Selamat datang, {escape(nama)}!"

if __name__ == "__main__":
    app.run()

###  code snipet 2

from flask import Flask

app = Flask(__name__)

@app.route("/buku/<int:jumlah>")
def buku(jumlah):
    total = jumlah + 10
    return f"Jumlah buku setelah ditambah: {total}"

if __name__ == "__main__":
    app.run()

###  code snipet 3

from flask import Flask

app = Flask(__name__)

@app.route("/harga/<float:diskon>")
def harga(diskon):
    harga_awal = 100000
    total = harga_awal - (harga_awal * diskon / 100)
    return f"Harga setelah diskon: Rp{total:,.0f}"

if __name__ == "__main__":
    app.run()

###  code snipet 4

from flask import Flask
from markupsafe import escape

app = Flask(__name__)

@app.route("/koleksi/<path:lokasi>")
def koleksi(lokasi):
    return f"Lokasi koleksi buku: {escape(lokasi)}"

if __name__ == "__main__":
    app.run()

###  code snipet 5

from flask import Flask

app = Flask(__name__)

@app.route("/anggota/<uuid:id_anggota>")
def anggota(id_anggota):
    return f"ID anggota perpustakaan: {id_anggota}"

if __name__ == "__main__":
    app.run()

## Security and Privacy

## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: Standard Variables.
- Decorator: @app.route().
- Jenis konverter: string, int, float, path, dan uuid.
- Fungsi: Membuat URL dinamis berdasarkan tipe data.

## Spesifications

## Compability

Standard Variables dapat digunakan pada aplikasi Flask berbasis Python dan diakses melalui browser. Fitur ini dapat diterapkan pada berbagai aplikasi web yang membutuhkan URL dinamis.

## Reference
list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
