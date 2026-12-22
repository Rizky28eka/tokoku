<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Tokoku: aplikasi e-commerce dengan Firebase

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Tokoku adalah aplikasi toko lengkap dengan Firebase. Pelanggan daftar atau masuk dengan email atau Google, menjelajah produk per kategori dan merek, menyimpan wishlist, mengulas produk, checkout dengan alamat tersimpan, dan memantau pesanan. Data produk ada di Cloud Firestore dan gambar di Firebase Storage.

**Bentuk produk:** aplikasi seluler Android dan iOS dengan back end Firebase. Ini proyek belajar; pembayaran tidak diproses.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi toko menyentuh autentikasi, data katalog, gambar, keranjang, dan pesanan sekaligus. Proyek ini menatanya per fitur (autentikasi, toko, personalisasi) dengan GetX untuk state, routing, dan dependency injection.

## Fitur

**Akun**
- Pengenalan, daftar, masuk dengan email atau Google, dan reset kata sandi.
- Profil, alamat, pengaturan akun, dan hapus akun.

**Toko**
- Beranda dengan banner dan kategori, toko dengan merek dan subkategori.
- Semua produk, produk per merek, dan detail produk dengan rating.
- Wishlist dan ulasan produk.

**Pesanan**
- Keranjang dan checkout dengan alamat tersimpan.
- Daftar pesanan.
- Layar unggah untuk mengisi data demo ke Firestore.

## Arsitektur

```mermaid
flowchart LR
    U["Pelanggan"] --> S["Layar Flutter<br/>per fitur"]
    S --> C["Controller GetX"]
    C --> R["Repository"]
    R --> A["Firebase Authentication<br/>email, Google"]
    R --> F[("Cloud Firestore<br/>produk, merek, pesanan")]
    R --> ST["Firebase Storage<br/>gambar"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.5 <4.0.0`) |
| Manajemen state | GetX |
| Jaringan | http |
| Penyimpanan di perangkat | get_storage |
| Layanan back end | Cloud Firestore, Firebase Authentication, Firebase Storage, Google Sign-In |
| Antarmuka | cached_network_image, carousel_slider, intl |
| Animasi | Lottie |
| Fitur perangkat | image_picker |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Butuh proyek Firebase sendiri; pembayaran masih tiruan.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.5 <4.0.0`)
- Proyek Firebase dengan Authentication (email dan Google), Cloud Firestore, dan Storage; jalankan `flutterfire configure` untuk membuat `firebase_options.dart` sendiri.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/tokoku.git
cd tokoku
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
