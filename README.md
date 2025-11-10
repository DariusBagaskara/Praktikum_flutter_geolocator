# Praktikum Geolocation
Nama : Darius Bagaskara Josandro Ahar
NIM : 362458302074
Kelas : 2B TRPL

---

# Soal
**Tugas 1**: Geocoding (Alamat dari Koordinat)
Saat ini kita hanya menampilkan Lat/Lng. Buatlah agar aplikasi menampilkan alamat
(nama jalan, kota, dll) dari koordinat yang didapat.
Petunjuk:
1. Anda sudah menambahkan paket geocoding di pubspec.yaml.
2. Import paketnya: import ’package:geocoding/geocoding.dart’;
3. Buat variabel String? currentAddress; di MyHomePageState.
4. Buat fungsi baru getAddressFromLatLng(Position position).
5.  Panggil fungsi getAddressFromLatLng( currentPosition!) di dalam getLocation
dan startTracking (di dalam .listen()) setelah setState untuk currentPosition.
6. Tampilkan currentAddress di UI Anda, di bawah Lat/Lng.

---

# Hasil
### Tampilan Sebelum (Tidak menampilkan Alamat)
![alt text](Screenshot_20251110-153616.jpg)

### Tampilan Sesudah (Sudah menampilkan Alamat)
![alt text](Screenshot_20251110-153051.jpg)