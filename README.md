# pyspark-clickstream-benchmark
Evaluasi Efisiensi Memori dan Waktu Eksekusi Pada Pyspark (Dataset Wikipedia Clickstream)
# Evaluasi Efisiensi Memori dan Waktu Eksekusi pada PySpark Menggunakan Teknik Caching dan Partitioning untuk Analisis Data Publik Skala Besar (Dataset Wikipedia Clickstream)

Proyek Akhir Mata Kuliah **Big Data** — Program Studi Ilmu Komputer.

## Anggota Kelompok
1. **Abdul Aziz** (241011105) — IK24C *(Ketua)*
2. **Firqah Najiyah Al Maryam** (241011047) — IK24A
3. **Susi Arnita** (241011021) — IK24C
4. **Azali Azidin** (241011037) — IK24A
5. **Raninur Indah Sari** (241011034) — IK24C

## Deskripsi Proyek
Proyek ini mengevaluasi performa pemrosesan data terdistribusi pada **Apache Spark (PySpark)** menggunakan dataset publik **English Wikipedia Clickstream** ($\ge 5.000\text{ MB}$) melalui empat skenario pengujian:
1. **Baseline** (tanpa optimasi caching maupun repartitioning)
2. **Caching Saja** (`StorageLevel.MEMORY_AND_DISK`)
3. **Partitioning Saja** (`repartition` berdasarkan kolom kunci)
4. **Kombinasi Partitioning + Caching**

## Sumber Dataset
- **Wikimedia Dumps – Wikipedia Clickstream:** `https://dumps.wikimedia.org/other/clickstream/`
