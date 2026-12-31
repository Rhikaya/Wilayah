# Referensi Wilayah Indonesia

Dataset nama wilayah administratif Indonesia dalam format **JSON (UTF-8)**. Snapshot ini memuat **83.746 entri di 38 provinsi**, dari tingkat provinsi hingga kelurahan/desa. Cocok untuk referensi dropdown alamat, pencarian, atau pengelompokan wilayah.

## Unduh Data

Buka [wilayah.json (Raw)](https://raw.githubusercontent.com/Rhikaya/Wilayah/main/wilayah.json) dan simpan sebagai `wilayah.json`. Untuk aplikasi, simpan salinannya secara lokal agar pemilihan alamat tidak bergantung pada koneksi GitHub.

## Format JSON

Contoh di bawah hanya menampilkan satu baris. Berkas lengkap mengikuti struktur yang sama.

```json
{
  "version": 1,
  "columns": ["provinsi", "kota_kabupaten", "kecamatan", "kelurahan_desa"],
  "rows": [
    ["Aceh", "Kabupaten Aceh Barat", "Arongan Lambalek", "Alue Bagok"]
  ]
}
```

`version` adalah versi format berkas, bukan tahun data. Setiap baris dalam `rows` berisi empat string dengan urutan berikut:

| Indeks | Kolom | Contoh |
| --- | --- | --- |
| 0 | `provinsi` | Aceh |
| 1 | `kota_kabupaten` | Kabupaten Aceh Barat |
| 2 | `kecamatan` | Arongan Lambalek |
| 3 | `kelurahan_desa` | Alue Bagok |

Data ini tidak memuat kode wilayah. Nama kecamatan atau desa bisa sama di wilayah lain, jadi gunakan kombinasi provinsi, kota/kabupaten, kecamatan, dan kelurahan/desa saat mencocokkan satu entri.

## Contoh Penggunaan

Contoh JavaScript berikut membaca salinan lokal yang disajikan oleh aplikasi, lalu mengambil daftar kota/kabupaten di Aceh:

```js
const response = await fetch("./wilayah.json");
if (!response.ok) throw new Error("Data wilayah tidak dapat dimuat.");
const { rows } = await response.json();

const kotaKabupaten = [...new Set(
  rows.filter(([provinsi]) => provinsi === "Aceh")
      .map(([, kota]) => kota)
)].sort((a, b) => a.localeCompare(b, "id"));

console.log(kotaKabupaten);
```

Untuk dropdown bertingkat, saring kota/kabupaten berdasarkan provinsi, kecamatan berdasarkan provinsi **dan** kota/kabupaten, serta kelurahan/desa berdasarkan ketiga pilihan sebelumnya.

## Batasan Data

Dataset ini adalah referensi nama, bukan sumber resmi penetapan wilayah administratif. Nama atau pembagian wilayah mungkin sudah berubah. Untuk kebutuhan resmi atau pencocokan menggunakan kode wilayah, verifikasi dengan sumber pemerintah yang relevan.
