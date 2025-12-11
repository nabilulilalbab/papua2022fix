# Panduan Kustomisasi Legend Map

## Tujuan
Dokumen ini menjelaskan cara menambahkan keterangan deskriptif pada legend map untuk memudahkan interpretasi data visualisasi porsi belanja makanan per kabupaten.

## Struktur File yang Dimodifikasi

### File: `layers/layers.js`

Legend map didefinisikan dalam property `title` pada layer configuration.

## Format Keterangan Legend

Setiap range nilai diberikan keterangan deskriptif sebagai berikut:

| Range (%) | Warna | Keterangan |
|-----------|-------|------------|
| 43.8 – 52.7 | Putih | Porsi belanja makanan rendah (lebih banyak pengeluaran untuk kebutuhan non-makanan) |
| 52.7 – 57.1 | Pink | Porsi belanja makanan sedang |
| 57.1 – 68.6 | Merah | Porsi belanja makanan tinggi |

## Template Implementasi

### Untuk Data Tahun 2022

```javascript
title: 'LapakGIS_Batas_Kabupaten_2024<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_0.png" /> 43.84 - 52.7 → Porsi belanja makanan rendah<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_1.png" /> 52.7 - 57.15 → Porsi belanja makanan sedang<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_2.png" /> 57.15 - 68.63 → Porsi belanja makanan tinggi<br />'
```

### Untuk Data Tahun 2023 (Template)

```javascript
title: 'LapakGIS_Batas_Kabupaten_2023<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2023_1_0.png" /> [range_min] - [range_max] → Porsi belanja makanan rendah<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2023_1_1.png" /> [range_min] - [range_max] → Porsi belanja makanan sedang<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2023_1_2.png" /> [range_min] - [range_max] → Porsi belanja makanan tinggi<br />'
```

### Untuk Data Tahun 2024 (Template)

```javascript
title: 'LapakGIS_Batas_Kabupaten_2024<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_0.png" /> [range_min] - [range_max] → Porsi belanja makanan rendah<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_1.png" /> [range_min] - [range_max] → Porsi belanja makanan sedang<br />\
<img src="styles/legend/LapakGIS_Batas_Kabupaten_2024_1_2.png" /> [range_min] - [range_max] → Porsi belanja makanan tinggi<br />'
```

## Langkah-Langkah Implementasi

### 1. Identifikasi File Layer
Temukan file layer yang sesuai dengan tahun data:
- Data 2022: `layers/layers.js` (current)
- Data 2023: `layers/layers_2023.js` (jika ada)
- Data 2024: `layers/layers_2024.js` (jika ada)

### 2. Cari Section Title
Cari baris yang mendefinisikan `title:` pada layer configuration, contoh:
```javascript
var lyr_LapakGIS_Batas_Kabupaten_2024_1 = new ol.layer.Vector({
    ...
    title: 'LapakGIS_Batas_Kabupaten_2024<br />...'
    ...
});
```

### 3. Tambahkan Keterangan
Tambahkan keterangan setelah setiap range nilai dengan format:
```
[range] → [keterangan]
```

### 4. Pastikan Konsistensi
- Gunakan simbol `→` (arrow) untuk pemisah
- Gunakan teks keterangan yang sama untuk kategori yang sama
- Perhatikan range nilai yang mungkin berbeda per tahun

## Notes
- Range nilai (min-max) dapat berbeda untuk setiap tahun tergantung data
- Kategori keterangan (rendah/sedang/tinggi) tetap konsisten
- Format HTML `<br />` untuk line break
- Backslash `\` di akhir baris untuk multi-line string di JavaScript

## Change Log

### 2024-01-XX - Initial Implementation
- Menambahkan keterangan deskriptif pada legend data tahun 2022
- Membuat template untuk tahun 2023 dan 2024
- Membuat dokumentasi panduan kustomisasi
