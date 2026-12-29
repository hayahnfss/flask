---
date: 2026-12-29T09:00:00+07:00
title: "Static files"
group: ""
sorts: 9
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan file statis yang ada flask"
---

## General
File statis adalah file yang digunakan untuk mendukung tampilan dan fungsi sebuah aplikasi web, seperti CSS dan JavaScript. Di Flask, file-file ini disimpan di folder khusus bernama static. Folder tersebut bisa diletakkan di dalam paket aplikasi atau di samping modul aplikasi. Untuk memanggil file statis agar bisa digunakan di halaman web, Flask menyediakan fungsi url_for() dengan endpoint static. Contohnya, jika ingin memanggil file style.css, kita bisa menggunakan url_for('static', filename='style.css').

## Attribute
- Nama Fitur = Static Files
- Framework = Flask
- Folder Penyimpanan = static
- Jenis File = CSS dan JavaScript
- Endpoint = static
- Fungsi URL = url_for()
- Nama File = style.css
- Lokasi File = static/style.css

## Example

###  code snipet 1

###  code snipet 2

###  code snipet 3

###  code snipet 4

###  code snipet 5


## Security and Privacy



## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: HTTP Methods.
- Metode utama: GET dan POST.
- Decorator: @app.route(), @app.get(), dan @app.post().
- Input: Parameter URL dan data formulir.
- Output: Halaman web sesuai metode permintaan.

## Spesifications
- Directory = static
- Endpoint = static
- Function = url_for()
- Parameter = filename
- Example File = style.css
- File Path = static/style.css

## Compability


## Reference

list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
