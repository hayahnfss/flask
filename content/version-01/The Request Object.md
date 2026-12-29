---
date: 2026-12-29T09:00:00+07:00
title: "The Request Object"
group: ""
sorts: 10
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan The Request Object yang ada flask"
---

## General

## **1. General**

Request Object adalah fitur di Flask yang digunakan untuk menerima dan mengambil data yang dikirim oleh pengguna ke server melalui browser. Misalnya, saat pengguna mengisi formulir login, mengirim username dan password, atau memasukkan informasi melalui URL. Untuk menggunakannya, kita perlu mengimpor `request` dari modul Flask. Di dalam Request Object terdapat beberapa atribut, seperti `method` untuk mengetahui jenis permintaan yang digunakan, `form` untuk mengambil data dari formulir, dan `args` untuk mengambil parameter yang dikirim melalui URL. Dengan fitur ini, aplikasi Flask bisa menerima dan mengolah data dari pengguna sesuai kebutuhan aplikasi.

## Attribute
- Request = Objek yang digunakan untuk mengakses data permintaan dari pengguna.
- Method = Digunakan untuk mengetahui metode HTTP yang sedang digunakan, seperti GET dan POST.
- Form = Digunakan untuk mengambil data yang dikirim melalui formulir, seperti username dan password.- Args = Digunakan untuk mengambil parameter yang dikirim melalui URL dengan format ?key=value.
- Get = Digunakan untuk mengambil nilai parameter dari URL dan bisa memberikan nilai default jika parameter tidak ditemukan.
- KeyError = Kesalahan yang muncul ketika mencoba mengakses data formulir dengan nama kunci yang tidak tersedia.

## Example

###  code snipet 1
from flask import Flask, request

app = Flask(__name__)

@app.route('/')
def home():
    return "Selamat datang di aplikasi Flask!"

@app.route('/data')
def get_data():
    username = request.args.get('username', 'Guest')

    return f"Halo, {username}!"

if __name__ == '__main__':
    app.run(debug=True)

  
###  code snipet 2
from flask import Flask, request

app = Flask(__name__)

@app.route('/login', methods=['GET', 'POST'])
def login():

    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']

        if username == 'admin' and password == '12345':
            return "Login berhasil!"

        else:
            return "Username atau password salah!"

    return '''
        <h2>Halaman Login</h2>

        <form method="POST">
            <input type="text"
                   name="username"
                   placeholder="Masukkan username">

            <input type="password"
                   name="password"
                   placeholder="Masukkan password">

            <button type="submit">Login</button>
        </form>
    '''

if __name__ == '__main__':
    app.run(debug=True)


###  code snipet 3

from flask import Flask, request

app = Flask(__name__)

@app.route('/register', methods=['GET', 'POST'])
def register():

    if request.method == 'POST':

        nama = request.form.get('nama', '')
        email = request.form.get('email', '')
        alamat = request.form.get('alamat', '')

        return f'''
            <h2>Data Berhasil Diterima</h2>

            <p>Nama: {nama}</p>
            <p>Email: {email}</p>
            <p>Alamat: {alamat}</p>
        '''

    return '''
        <h2>Formulir Pendaftaran</h2>

        <form method="POST">

            <input type="text"
                   name="nama"
                   placeholder="Nama lengkap">

            <br><br>

            <input type="email"
                   name="email"
                   placeholder="Alamat email">

            <br><br>

            <textarea name="alamat"
                      placeholder="Alamat"></textarea>

            <br><br>

            <button type="submit">
                Daftar
            </button>

        </form>
    '''

if __name__ == '__main__':
    app.run(debug=True)


###  code snipet 4
from flask import Flask, request

app = Flask(__name__)

@app.route('/register', methods=['GET', 'POST'])
def register():

    if request.method == 'POST':

        nama = request.form.get('nama', '')
        email = request.form.get('email', '')
        alamat = request.form.get('alamat', '')

        return f'''
            <h2>Data Berhasil Diterima</h2>

            <p>Nama: {nama}</p>
            <p>Email: {email}</p>
            <p>Alamat: {alamat}</p>
        '''

    return '''
        <h2>Formulir Pendaftaran</h2>

        <form method="POST">

            <input type="text"
                   name="nama"
                   placeholder="Nama lengkap">

            <br><br>

            <input type="email"
                   name="email"
                   placeholder="Alamat email">

            <br><br>

            <textarea name="alamat"
                      placeholder="Alamat"></textarea>

            <br><br>

            <button type="submit">
                Daftar
            </button>

        </form>
    '''

if __name__ == '__main__':
    app.run(debug=True)

###  code snipet 5
from flask import Flask, request

app = Flask(__name__)

@app.route('/login', methods=['GET', 'POST'])
def login():

    error = None

    if request.method == 'POST':

        username = request.form.get('username')
        password = request.form.get('password')

        if not username or not password:
            error = "Username dan password harus diisi!"

        elif username == 'admin' and password == '12345':
            return "Login berhasil!"

        else:
            error = "Username atau password salah!"

    return f'''
        <h2>Halaman Login</h2>

        <form method="POST">

            <input type="text"
                   name="username"
                   placeholder="Username">

            <br><br>

            <input type="password"
                   name="password"
                   placeholder="Password">

            <br><br>

            <button type="submit">
                Login
            </button>

        </form>

        <p>{error or ''}</p>
    '''

if __name__ == '__main__':
    app.run(debug=True)

## Security and Privacy



## Technical Summary
Request Object merupakan fitur Flask yang digunakan untuk menerima dan mengakses data dari permintaan HTTP. Atribut method digunakan untuk mengetahui metode permintaan, form digunakan untuk mengambil data formulir, sedangkan args digunakan untuk mengambil parameter dari URL. Fitur ini membantu aplikasi memproses data yang dikirim pengguna.

## Spesifications

## Compability


## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
