---
date: 2026-12-24T09:00:00+07:00
title: "debug mode"
group: ""
sorts: 2
terms: "programing"
owner: Najwa Hayah Nufus
description: "menjelaskan mode debug yang ada flask"
---

## General

Mode Debug pada Flask digunakan untuk membantu pengembang dalam menemukan kesalahan pada aplikasi. Ketika mode ini diaktifkan,
server akan otomatis memuat ulang ketika terjadi perubahan kode dan menampilkan informasi kesalahan melalui debugger interaktif di browser.

## Attribute
- --debug : Digunakan untuk mengaktifkan mode debug pada Flask.
- flask run : Digunakan untuk menjalankan server pengembangan Flask.
- --app : Digunakan untuk menentukan aplikasi Flask yang akan dijalankan.
- Debugger PIN : Digunakan sebagai perlindungan akses pada debugger interaktif.

## Example

###  code snipet 1

###  code snipet 2

###  code snipet 3


###  code snipet 4


###  code snipet 5

## Security and Privacy

Mode debug memiliki risiko keamanan karena debugger memungkinkan eksekusi kode Python melalui browser.
Meskipun dilindungi dengan PIN, mode debug tidak disarankan untuk digunakan pada lingkungan produksi karena dapat membahayakan keamanan aplikasi.

## Technical Summary

- Bahasa pemrograman: Python.
- Framework: Flask.
- Fitur: Debug Mode.
- Perintah: flask --app hello run --debug.
- Fungsi: Membantu mendeteksi kesalahan aplikasi.
- Fitur tambahan: Auto reload dan debugger interaktif.
- Alamat default: http://127.0.0.1:5000.

## Spesifications

## Compability

Mode debug dapat digunakan pada aplikasi Flask yang dijalankan melalui terminal dan menampilkan informasi kesalahan melalui browser.
## Reference
list of reference for documentation compilation, Use APA Style of citation

Pallets. (n.d.). Welcome to Flask. https://flask.palletsprojects.com/en/stable/
