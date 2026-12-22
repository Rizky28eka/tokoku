<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Tokoku: e-commerce app on Firebase

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Tokoku is a full shop app on Firebase. Customers sign up or sign in with email or Google, browse products by category and brand, keep a wishlist, review products, check out with saved addresses and follow their orders. Product data lives in Cloud Firestore and images in Firebase Storage.

**Product form:** a mobile app for Android and iOS with a Firebase back end. It is a learning project; payment is not processed.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

A shop app touches authentication, catalogue data, images, a cart and orders at once. This project organises them by feature (authentication, shop, personalisation) with GetX for state, routing and dependency injection.

## Features

**Account**
- Onboarding, sign up, login with email or Google, and password reset.
- Profile, addresses, account settings and account deletion.

**Shop**
- Home with banners and categories, store with brands and sub-categories.
- All products, brand products and product details with ratings.
- Wishlist and product reviews.

**Orders**
- Cart and checkout with a saved address.
- Order list.
- Upload screen to seed demo data into Firestore.

## Architecture

```mermaid
flowchart LR
    U["Customer"] --> S["Flutter screens<br/>by feature"]
    S --> C["GetX controllers"]
    C --> R["Repositories"]
    R --> A["Firebase Authentication<br/>email, Google"]
    R --> F[("Cloud Firestore<br/>products, brands, orders")]
    R --> ST["Firebase Storage<br/>images"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.5 <4.0.0`) |
| State management | GetX |
| Network | http |
| On-device storage | get_storage |
| Back-end services | Cloud Firestore, Firebase Authentication, Firebase Storage, Google Sign-In |
| Interface | cached_network_image, carousel_slider, intl |
| Animation | Lottie |
| Device features | image_picker |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. It needs your own Firebase project; payment is a placeholder.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.5 <4.0.0`)
- A Firebase project with Authentication (email and Google), Cloud Firestore and Storage; run `flutterfire configure` to create your own `firebase_options.dart`.

### Run

```bash
git clone https://github.com/Rizky28eka/tokoku.git
cd tokoku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
