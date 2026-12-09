# **Soal Ujian Praktik Pemrograman Berorientasi Objek (OOP)**

**Mata Pelajaran:** Pemrograman Dasar / Dasar-Dasar Pengembangan Perangkat Lunak dan Gim\
**Kelas:** X SMK\
**Bahasa Pemrograman:** Java\
**Materi:** Class, Object, Attribute/Property, Constructor, Method, dan Encapsulation\
**Bentuk Ujian:** Praktik individu

## **A. Contoh Program OOP Java**

Perhatikan contoh implementasi OOP berikut.

**Studi kasus: Data Kendaraan**

Program berikut digunakan untuk menyimpan dan menampilkan informasi kendaraan.

```

class Kendaraan {
    // Atribut / Property
    String merk;
    String warna;
    int tahun;
    int kecepatan;

    // Constructor
    Kendaraan(String merk, String warna, int tahun) {
        this.merk = merk;
        this.warna = warna;
        this.tahun = tahun;
        this.kecepatan = 0;
    }

    // Method untuk menampilkan informasi
    void tampilkanInfo() {
        System.out.println("Merk: " + merk);
        System.out.println("Warna: " + warna);
        System.out.println("Tahun: " + tahun);
        System.out.println("Kecepatan: " + kecepatan + " km/jam");
    }

    // Method untuk menambah kecepatan
    void tambahKecepatan(int nilai) {
        kecepatan += nilai;
        System.out.println("Kecepatan bertambah!");
    }

    // Method untuk mengurangi kecepatan
    void kurangiKecepatan(int nilai) {
        kecepatan -= nilai;
        System.out.println("Kecepatan berkurang!");
    }
}

public class Main {
    public static void main(String[] args) {

        // Membuat Object
        Kendaraan motor = new Kendaraan(
            "Honda",
            "Merah",
            2024
        );

        // Memanggil Method
        motor.tampilkanInfo();

        motor.tambahKecepatan(40);
        motor.tampilkanInfo();

        motor.kurangiKecepatan(10);
        motor.tampilkanInfo();
    }
}

```

**Contoh hasil output:**

```
Merk: Honda
Warna: Merah
Tahun: 2024
Kecepatan: 0 km/jam
Kecepatan bertambah!
Merk: Honda
Warna: Merah
Tahun: 2024
Kecepatan: 40 km/jam
Kecepatan berkurang!
Merk: Honda
Warna: Merah
Tahun: 2024
Kecepatan: 30 km/jam
```

## **B. Soal Ujian Praktik**

**Petunjuk pengerjaan:**

- Gunakan program contoh di atas sebagai dasar pengerjaan.
- Siswa diperbolehkan mengubah kode sesuai instruksi soal.
- Setiap perubahan harus tetap menghasilkan program yang dapat dijalankan.

### **Soal 1 – Mengganti Nama Class dan Object**

Lakukan perubahan berikut:

1. Ganti nama class `Kendaraan` menjadi `Smartphone`.
2. Ganti nama object `motor` menjadi `hpSaya`.
3. Pastikan seluruh bagian program yang berkaitan dengan nama class sudah diubah.
4. Jalankan program dan pastikan tidak terjadi error.

### **Soal 2 – Mengganti Atribut / Property**

Ubah atribut pada class menjadi seperti berikut:

| Atribut Lama | Atribut Baru     | Tipe Data |
| ------------ | ---------------- | --------- |
| merk         | merekHP          | String    |
| warna        | warnaHP          | String    |
| tahun        | tahunRilis       | int       |
| kecepatan    | kapasitasBaterai | int       |

Sesuaikan seluruh bagian program yang menggunakan atribut tersebut, termasuk constructor dan method.

### **Soal 3 – Mengganti Nilai Object**

Ubah data object menjadi:

| Properti         | Nilai   |
| ---------------- | ------- |
| merekHP          | Samsung |
| warnaHP          | Hitam   |
| tahunRilis       | 2025    |
| kapasitasBaterai | 5000    |

Pastikan informasi yang ditampilkan sesuai dengan data tersebut.

### **Soal 4 – Mengganti Nama Method**

Lakukan perubahan nama method berikut:

| Nama Method Lama   | Nama Method Baru |
| ------------------ | ---------------- |
| tampilkanInfo()    | tampilkanData()  |
| tambahKecepatan()  | isiBaterai()     |
| kurangiKecepatan() | gunakanBaterai() |

Ubah juga seluruh pemanggilan method di dalam `main()`.

### **Soal 5 – Mengubah Fungsi Method**

Sesuaikan fungsi method agar:

1. `isiBaterai()` digunakan untuk menambahkan kapasitas baterai.
2. `gunakanBaterai()` digunakan untuk mengurangi kapasitas baterai.
3. Method `tampilkanData()` menampilkan seluruh informasi smartphone.

Contoh:

- Kapasitas baterai awal: 5000
- Isi baterai: 500
- Gunakan baterai: 1000
- Kapasitas baterai akhir: 4500

### **Soal 6 – Membuat Object Baru**

Buat satu object smartphone tambahan dengan nama `hpTeman`.

Gunakan data berikut:

| Properti         | Nilai  |
| ---------------- | ------ |
| merekHP          | Xiaomi |
| warnaHP          | Biru   |
| tahunRilis       | 2024   |
| kapasitasBaterai | 4500   |

Tampilkan informasi kedua object tersebut.

### **Soal 7 – Menambahkan Method Baru**

Buat method baru dengan nama `cekBaterai()`.

Ketentuan:

- Jika baterai lebih dari 75%, tampilkan `Baterai penuh`.
- Jika baterai lebih dari 25% sampai 75%, tampilkan `Baterai cukup`.
- Jika baterai 25% atau kurang, tampilkan `Baterai lemah`.

Untuk soal ini, gunakan kapasitas baterai dalam bentuk persentase (0–100).

### **Soal 8 – Modifikasi Mandiri**

Lakukan pengembangan program berdasarkan kreativitas masing-masing siswa.

Ketentuan:

1. Tambahkan minimal satu atribut baru.
2. Tambahkan minimal satu method baru.
3. Buat minimal dua object.
4. Pastikan semua object dapat menampilkan informasi masing-masing.

Contoh pengembangan:

- Menambahkan atribut harga smartphone.
- Menambahkan atribut sistem operasi.
- Membuat method untuk mengganti warna smartphone.
- Membuat method untuk menampilkan harga smartphone.
