---
date: 2026-12-29T09:00:00+07:00
title: "Unique URLs"
group: ""
sorts: 6
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan Unique URLs yang ada flask"
---

## General
Unique URLs atau URL Unik pada Flask digunakan untuk mengatur penggunaan garis miring (/) pada akhir URL. Jika URL yang ditentukan menggunakan garis miring di akhir, Flask akan secara otomatis mengarahkan pengguna ke URL yang benar ketika garis miring tersebut tidak dituliskan. Namun, jika URL tidak menggunakan garis miring di akhir dan pengguna menambahkannya, Flask akan menampilkan halaman kesalahan 404. Hal ini bertujuan untuk menjaga keunikan URL dan menghindari pengindeksan halaman yang sama secara berulang oleh mesin pencari.

## Attribute
- @app.route() : Digunakan untuk menentukan URL pada aplikasi Flask.
- / : Digunakan sebagai garis miring untuk menentukan struktur URL.
- redirect : Digunakan untuk mengarahkan pengguna ke URL lain.
- url_for() : Digunakan untuk menghasilkan URL berdasarkan nama fungsi.
- strict_slashes : Digunakan untuk mengatur apakah penggunaan garis miring pada URL harus sesuai dengan aturan yang ditentukan.
- 404 Not Found : Kesalahan yang muncul ketika halaman yang diminta tidak ditemukan.

## Example

###  code snipet 1

from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>Website Perpustakaan</h1>
    <p>Selamat datang di perpustakaan digital.</p>
    <a href="/koleksi/">Lihat Koleksi</a>
    """

@app.route("/koleksi/")
def koleksi():
    return """
    <h1>Daftar Koleksi Buku</h1>
    <p>1. Buku Sejarah Indonesia</p>
    <p>2. Buku Ilmu Perpustakaan</p>
    <p>3. Buku Teknologi Informasi</p>
    <a href="/">Kembali ke Beranda</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 2

from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>Website Perpustakaan</h1>
    <a href="/profil">Profil Perpustakaan</a>
    """

@app.route("/profil")
def profil():
    return """
    <h1>Profil Perpustakaan</h1>
    <p>Perpustakaan menyediakan berbagai
    sumber informasi untuk mendukung
    kegiatan belajar dan pendidikan.</p>
    <a href="/">Kembali ke Beranda</a>
    """

if __name__ == "__main__":
    app.run()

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

@app.route("/")
def home():
    return """
    <h1>Sistem Informasi Perpustakaan</h1>
    <a href="/anggota">Data Anggota</a>
    """

@app.route("/anggota", strict_slashes=False)
def anggota():
    return """
    <h1>Data Anggota Perpustakaan</h1>
    <p>Nama: Andi</p>
    <p>Status: Anggota Aktif</p>
    <p>Jumlah Peminjaman: 3 Buku</p>
    <a href="/">Kembali ke Beranda</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 4

from flask import Flask, redirect, url_for

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>Website Perpustakaan</h1>
    <p>Silakan pilih halaman.</p>
    <a href="/buku">Daftar Buku</a>
    """

@app.route("/buku")
def buku():
    return redirect(url_for("daftar_buku"))

@app.route("/daftar-buku/")
def daftar_buku():
    return """
    <h1>Daftar Buku Perpustakaan</h1>
    <p>Judul: Pengantar Ilmu Perpustakaan</p>
    <p>Penulis: Ahmad</p>
    <p>Status: Tersedia</p>
    <a href="/">Kembali ke Beranda</a>
    """

if __name__ == "__main__":
    app.run()

###  code snipet 5

from flask import Flask, render_template_string

app = Flask(__name__)

@app.route("/")
def home():
    return """
    <h1>Perpustakaan Digital</h1>
    <p>Selamat datang di website kami.</p>
    <a href="/layanan">Layanan Perpustakaan</a>
    """

@app.route("/layanan")
def layanan():
    return """
    <h1>Layanan Perpustakaan</h1>
    <p>1. Peminjaman Buku</p>
    <p>2. Pengembalian Buku</p>
    <p>3. Pendaftaran Anggota</p>
    <a href="/">Kembali ke Beranda</a>
    """

@app.errorhandler(404)
def halaman_tidak_ditemukan(error):
    return render_template_string("""
    <h1>404 - Halaman Tidak Ditemukan</h1>
    <p>URL yang Anda masukkan tidak tersedia.</p>
    <a href="/">Kembali ke Beranda</a>
    """), 404

if __name__ == "__main__":
    app.run()

## Security and Privacy
Pengaturan URL yang sesuai dapat membantu menjaga konsistensi alamat halaman pada aplikasi Flask. Namun, pengaturan garis miring pada URL tidak secara langsung memberikan perlindungan terhadap data pengguna. Oleh karena itu, halaman yang berisi informasi pribadi tetap memerlukan pembatasan akses

## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: Unique URLs / Redirection Behavior.
- Decorator: @app.route().
- Fungsi pengalihan: redirect() dan url_for().
- Pengaturan URL: strict_slashes.
- Kode kesalahan: 404 Not Found.
- Fungsi utama: Mengatur keunikan URL dan perilaku pengalihan halaman.

## Spesifications

## Compability

Unique URLs / Redirection Behavior dapat digunakan pada aplikasi Flask yang menggunakan sistem routing. Fitur ini dapat diterapkan pada berbagai aplikasi web berbasis Python dan diakses melalui browser.

## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
