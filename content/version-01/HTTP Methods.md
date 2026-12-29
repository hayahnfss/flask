---
date: 2026-12-24T09:00:00+07:00
title: "HTTP Methods"
group: ""
sorts: 8
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan HTTP Methods yang ada flask"
---

## General
Metode HTTP pada Flask digunakan untuk menentukan bagaimana aplikasi merespons permintaan pengguna. Secara default, @app.route() menerima permintaan GET. Jika halaman juga perlu menerima data dari formulir, kita bisa menambahkan metode POST melalui parameter methods. Flask juga menyediakan decorator seperti @app.get() dan @app.post() untuk menangani setiap metode dalam fungsi yang berbeda.

## Attribute
- methods : Menentukan metode HTTP yang diterima oleh suatu URL.
- GET : Digunakan untuk mengambil atau menampilkan informasi.
- POST : Digunakan untuk mengirim data ke server, misalnya dari formulir.
- request.method : Digunakan untuk mengetahui metode HTTP yang sedang digunakan.
- request.form : Digunakan untuk mengambil data dari formulir.
- @app.get() : Decorator untuk menangani permintaan GET.
- @app.post() : Decorator untuk menangani permintaan POST.
- HEAD dan OPTIONS : Metode yang dukungannya ditambahkan secara otomatis oleh Flask pada rute GET.

## Example

###  code snipet 1

from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)

@app.route("/peminjaman", methods=["GET", "POST"])
def peminjaman():
    if request.method == "POST":
        judul = request.form.get("judul", "").strip()
        if not judul:
            return "Judul buku harus diisi.", 400

        return f"""
        <h1>Formulir Diterima</h1>
        <p>Buku yang ingin dipinjam: {escape(judul)}</p>
        <a href="/peminjaman">Kembali</a>
        """

    return """
    <h1>Formulir Peminjaman Buku</h1>
    <form method="POST">
        <label>Judul buku:</label>
        <input type="text" name="judul" required>
        <button type="submit">Kirim</button>
    </form>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 2

from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)

@app.get("/pendaftaran")
def tampilkan_formulir():
    return """
    <h1>Pendaftaran Anggota</h1>
    <form method="POST">
        <label>Nama anggota:</label>
        <input type="text" name="nama" required>
        <button type="submit">Daftar</button>
    </form>
    """

@app.post("/pendaftaran")
def terima_pendaftaran():
    nama = request.form.get("nama", "").strip()
    if not nama:
        return "Nama anggota harus diisi.", 400

    return f"""
    <h1>Data Pendaftaran Diterima</h1>
    <p>Nama anggota: {escape(nama)}</p>
    <a href="/pendaftaran">Kembali ke Formulir</a>
    """

if __name__ == "__main__":
    app.run()


###  code snipet 3

from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)

daftar_buku = [
    "Sejarah Indonesia",
    "Pengantar Ilmu Perpustakaan",
    "Teknologi Informasi"
]

@app.get("/cari")
def cari_buku():
    kata = request.args.get("judul", "").strip()

    hasil = [
        buku for buku in daftar_buku
        if kata.lower() in buku.lower()
    ]

    daftar = "".join(f"<li>{buku}</li>" for buku in hasil)

    return f"""
    <h1>Pencarian Buku</h1>
    <form method="GET">
        <input type="text" name="judul" placeholder="Judul buku">
        <button type="submit">Cari</button>
    </form>
    <p>Kata pencarian: {escape(kata)}</p>
    <ul>{daftar or "<li>Buku tidak ditemukan</li>"}</ul>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 4

from flask import Flask, request
from markupsafe import escape

app = Flask(__name__)

daftar_koleksi = ["Buku Sejarah"]

@app.get("/koleksi")
def tampilkan_koleksi():
    daftar = "".join(
        f"<li>{escape(buku)}</li>" for buku in daftar_koleksi
    )
    return f"""
    <h1>Daftar Koleksi</h1>
    <ul>{daftar}</ul>
    <form action="/koleksi" method="POST">
        <input type="text" name="judul" required>
        <button type="submit">Tambah Buku</button>
    </form>
    """

@app.post("/koleksi")
def tambah_koleksi():
    judul = request.form.get("judul", "").strip()
    if not judul:
        return "Judul buku harus diisi.", 400

    daftar_koleksi.append(judul)
    return tampilkan_koleksi()

if __name__ == "__main__":
    app.run()

###  code snipet 5

from flask import Flask, request

app = Flask(__name__)

status = {"buka": True}

@app.route("/status", methods=["GET", "POST"])
def status_perpustakaan():
    if request.method == "POST":
        status["buka"] = not status["buka"]

    keterangan = "Buka" if status["buka"] else "Tutup"

    return f"""
    <h1>Status Perpustakaan</h1>
    <p>Perpustakaan saat ini: {keterangan}</p>
    <form method="POST">
        <button type="submit">Ubah Status</button>
    </form>
    """

if __name__ == "__main__":
    app.run()

## Security and Privacy
Penggunaan metode HTTP perlu disesuaikan dengan jenis data yang diproses. Data yang dikirim melalui GET dapat terlihat pada URL, sehingga informasi pribadi seperti kata sandi tidak sebaiknya dikirim melalui metode ini. Untuk formulir yang mengirim data, gunakan POST. Namun, penggunaan POST saja tidak menjamin keamanan data. Pada aplikasi nyata, tetap diperlukan HTTPS dan perlindungan tambahan.

## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: HTTP Methods.
- Metode utama: GET dan POST.
- Decorator: @app.route(), @app.get(), dan @app.post().
- Input: Parameter URL dan data formulir.
- Output: Halaman web sesuai metode permintaan.

## Spesifications

## Compability

Metode HTTP pada Flask dapat digunakan bersama formulir HTML, template Jinja, dan aplikasi web yang mengirim permintaan HTTP. Decorator @app.get() dan @app.post() tersedia mulai Flask versi 2.0.

## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
