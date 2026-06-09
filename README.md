# PEREKODAN PBD - Dashboard Analisis Guna CSV

Versi ini telah diubah supaya **Tab Dashboard Analisis membaca rekod terus daripada CSV Google Sheet**, bukan lagi melalui `Apps Script ?action=list`.

## Fail utama

- `index.html` - struktur sistem
- `styles.css` - gaya paparan
- `app.js` - logik sistem dan sambungan CSV
- `apps-script/Code.gs` - Apps Script untuk simpan rekod ke Google Sheet
- `PEREKODAN_PBD_FULL.html` - versi satu fail lengkap

## Perubahan penting dalam app.js

Bahagian ini telah ditambah:

```js
const RECORDS_CSV_URL = "PASTE_URL_CSV_REKOD_PBD_DI_SINI";
```

Tampal URL CSV bagi sheet `REKOD_PBD` pada bahagian tersebut.

## Cara dapatkan URL CSV REKOD_PBD

1. Buka Google Sheet tapak simpanan data.
2. Pastikan sheet `REKOD_PBD` sudah wujud dan ada data.
3. Pergi ke `File` > `Share` > `Publish to web`.
4. Pilih sheet `REKOD_PBD`.
5. Pilih format `Comma-separated values (.csv)`.
6. Salin pautan CSV dan tampal pada `RECORDS_CSV_URL` dalam `app.js`.

## Nota penting

- Apps Script masih digunakan untuk **simpan rekod**.
- Dashboard Analisis akan baca data daripada CSV `REKOD_PBD`.
- Jika URL CSV belum dimasukkan, dashboard akan gunakan salinan setempat `localStorage`.
- Paparan CSV Google Sheet kadang-kadang mengambil sedikit masa untuk dikemaskini selepas rekod baharu disimpan.


## Dashboard Analisis melalui CSV

URL CSV rekod telah dimasukkan dalam `app.js` dan `PEREKODAN_PBD_FULL.html`:

```js
const RECORDS_CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vRdf1qwjctJqC-DKZGLUcgI256rn3FqeE4ZOnbdwgEr2APCBaenlEJQUX00r6KtcGXbMAxgwoEjiTiF/pub?gid=1046552407&single=true&output=csv";
```

Susunan kolum CSV yang digunakan oleh Dashboard Analisis ialah:

`id, timestamp, date, student, subject, theme, contentCode, contentTitle, contentRaw, learningCode, learningTitle, learningRaw, skill, className, tp`

Apps Script masih digunakan untuk menyimpan rekod, manakala Dashboard Analisis membaca semula rekod melalui CSV Google Sheet.
