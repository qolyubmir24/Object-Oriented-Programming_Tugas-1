# Berkendar — Sistem Manajemen Sekolah Mengemudi (Java OOP)

Aplikasi konsol berbasis **Java** untuk tugas praktikum Pemrograman Berorientasi Objek yang memodelkan manajemen siswa, instruktur, jenis kendaraan, dan pelaksanaan ujian mengemudi.

## Struktur Paket (`src/berkendara`)
- `berkendara.main` — `Main.java` sebagai titik masuk program
- `berkendara.model` — `Student.java`, `Instructor.java`
- `berkendara.vehicles` — `Vehicles.java`, `Motorcycle.java`, `Car.java`, `Bus.java`
- `berkendara.exam` — `Exam.java`, `MotorcycleExam.java`, `CarExam.java`, `BusExam.java`

## Konsep OOP yang Diterapkan
- Enkapsulasi data siswa dan instruktur
- Pewarisan dan polimorfisme pada hierarki kendaraan (`Vehicles`) dan jenis ujian (`Exam`)

## Cara Menjalankan
1. Buka proyek menggunakan **Apache NetBeans**, atau
2. Kompilasi manual via terminal:
```bash
javac -d out $(find src -name "*.java")
java -cp out berkendara.main.Main
```
