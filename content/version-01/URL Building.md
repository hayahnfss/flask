---
date: 2026-12-29T09:00:00+07:00
title: "URL Building"
group: "Phython"
sorts: 7
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan pembuatan URL yang ada flask"
---

## General
URL Building pada Flask digunakan untuk membuat URL berdasarkan nama fungsi dengan menggunakan url_for(). Dengan fitur ini, kita tidak perlu menuliskan alamat URL secara manual pada setiap bagian program. Jika terjadi perubahan URL, Flask akan menyesuaikan alamat yang dihasilkan. Selain itu, url_for() juga dapat digunakan untuk memasukkan variabel dan parameter ke dalam URL.

## Attribute
- url_for() : Digunakan untuk menghasilkan URL berdasarkan nama fungsi.
- endpoint : Nama fungsi yang digunakan sebagai tujuan pembuatan URL.
- @app.route() : Digunakan untuk menentukan alamat URL pada aplikasi.
- test_request_context() : Digunakan untuk mencoba pembuatan URL tanpa harus menjalankan server.
- **values : Digunakan untuk memasukkan nilai variabel ke dalam URL.
- redirect() : Digunakan untuk mengarahkan pengguna menuju URL lain.

## Example

###  code snipet 1

from flask import Flask, url_for

app = Flask(__name__)

@app.route("/")
def beranda():
    return "Selamat datang di website perpustakaan"

@app.route("/koleksi")
def koleksi():
    return "Halaman daftar koleksi buku"

@app.route("/layanan")
def layanan():
    return "Halaman layanan perpustakaan"

with app.test_request_context():
    print("URL Beranda :", url_for("beranda"))
    print("URL Koleksi :", url_for("koleksi"))
    print("URL Layanan :", url_for("layanan"))

if __name__ == "__main__":
    app.run()

###  code snipet 2

from flask import Flask, url_for

app = Flask(__name__)

@app.route("/")
def beranda():
    return "Halaman utama perpustakaan"

@app.route("/anggota/<nama>")
def profil_anggota(nama):
    return f"Profil anggota perpustakaan: {nama}"

@app.route("/buat-url")
def buat_url():
    url = url_for("profil_anggota", nama="Andi")

    return f"""
    <h1>Data Anggota</h1>
    <p>Nama anggota: Andi</p>
    <p>URL profil: {url}</p>
    <a href="{url}">Lihat Profil Anggota</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 3
from flask import Flask, url_for

app = Flask(__name__)

daftar_buku = {
    1: "Sejarah Indonesia",
    2: "Pengantar Ilmu Perpustakaan",
    3: "Teknologi Informasi"
}

@app.route("/")
def beranda():
    hasil = "<h1>Daftar Buku</h1>"

    for id_buku, judul in daftar_buku.items():
        url = url_for("detail_buku", id_buku=id_buku)
        hasil += f'<p><a href="{url}">{judul}</a></p>'

    return hasil

@app.route("/buku/<int:id_buku>")
def detail_buku(id_buku):
    judul = daftar_buku.get(id_buku, "Buku tidak ditemukan")

    return f"""
    <h1>Detail Buku</h1>
    <p>ID Buku: {id_buku}</p>
    <p>Judul Buku: {judul}</p>
    <a href="{url_for('beranda')}">Kembali</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 4

from flask import Flask, url_for, request

app = Flask(__name__)

@app.route("/")
def beranda():
    url = url_for(
        "pencarian",
        judul="Sejarah Indonesia",
        kategori="Sejarah"
    )

    return f"""
    <h1>Pencarian Buku</h1>
    <p>URL pencarian: {url}</p>
    <a href="{url}">Cari Buku</a>
    """

@app.route("/pencarian")
def pencarian():
    judul = request.args.get("judul", "Semua Buku")
    kategori = request.args.get("kategori", "Umum")

    return f"""
    <h1>Hasil Pencarian</h1>
    <p>Judul: {judul}</p>
    <p>Kategori: {kategori}</p>
    <a href="{url_for('beranda')}">Kembali</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 5
from flask import Flask, url_for, redirect

app = Flask(__name__)

@app.route("/")
def beranda():
    return """
    <h1>Website Perpustakaan</h1>
    <p>Selamat datang di perpustakaan digital.</p>
    <a href="/masuk">Masuk ke Halaman Anggota</a>
    """

@app.route("/masuk")
def masuk():
    return redirect(url_for("halaman_anggota", nama="Andi"))

@app.route("/anggota/<nama>")
def halaman_anggota(nama):
    url_kembali = url_for("beranda")

    return f"""
    <h1>Halaman Anggota</h1>
    <p>Selamat datang, {nama}!</p>
    <p>Anda telah masuk ke halaman anggota.</p>
    <a href="{url_kembali}">Kembali ke Beranda</a>
    """

if __name__ == "__main__":
    app.run()

## Security and Privacy


## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: URL Building.
- Fungsi utama: url_for().
- Fungsi pendukung: redirect() dan test_request_context().
- Input: Nama fungsi dan parameter URL.
- Output: Alamat URL yang dihasilkan secara otomatis.

## Spesifications

## Compability

URL Building dapat digunakan pada aplikasi Flask yang menggunakan sistem routing. Fitur ini juga dapat digunakan bersama template Jinja untuk membuat tautan halaman web secara dinamis.
## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
