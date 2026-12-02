# Sistem Pakar Diagnosis Kerusakan Komputer (Forward Chaining)
Aplikasi web untuk mendiagnosis kerusakan komputer dengan metode Forward Chaining. 

Pengguna memilih gejala, sistem mencocokkannya dengan basis aturan IF-THEN dari pakar, lalu menampilkan jenis kerusakan beserta solusi perbaikan. Hasil dapat dicetak atau disimpan sebagai PDF.

Proyek ini adalah kelanjutan Tugas RPL sebelumnya (Use Case, Activity, Sequence, State Machine, Class/Object, Deployment Diagram, dan UI/UX). Dokumennya ada di docs/Dokumen_Perancangan_UML.pdf.

Anggota Tim
1. Azira Ragilia P (1944) 
2. Shavira Destia N (1995)
3. Novita Ramadhani (1965) 

Fitur
Pengguna (tanpa login): beranda, pilih gejala, proses forward chaining, hasil diagnosis (gejala, aturan yang diaktifkan, kerusakan, solusi), cetak hasil / simpan PDF.
Administrator (Pakar): kelola data gejala, kerusakan, basis aturan, dan solusi; lihat serta saring riwayat diagnosis berdasarkan tanggal atau jenis kerusakan.
