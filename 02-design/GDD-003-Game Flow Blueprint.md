---

id: GDD-003
title: Game Flow Blueprint
status: Draft
version: 0.1.0
owner: Product Team
approved_by: Founder
last_updated: 2026-08-01
depends_on:

* GDD-000
* GDD-001
* GDD-002
* PROD-001
* PROD-002

---

# GDD-003 — Game Flow Blueprint

## Purpose

Dokumen ini mendefinisikan alur navigasi utama Football Career Lite.

Blueprint ini menjadi acuan bagi Game Designer, UI/UX Designer, Frontend Developer, Backend Developer, dan AI Agent sebelum implementasi dimulai.

Dokumen ini tidak membahas tampilan visual maupun implementasi teknis.

---

# Design Principles

Game Flow mengikuti prinsip berikut:

* Setiap screen memiliki satu tujuan utama.
* Tidak ada screen yang menjadi "jalan buntu".
* Pemain selalu mengetahui langkah berikutnya.
* Navigasi harus dapat dipahami dalam waktu kurang dari lima menit.

---

# High-Level Game Flow

```text
Splash Screen
      │
      ▼
Main Menu
      │
 ┌────┴───────────┐
 ▼                ▼
New Career   Continue Career
      │
      ▼
Career Creation
      │
      ▼
Career Dashboard (Weekly Hub)
      │
 ┌────┼────────────────────────────┐
 ▼    ▼            ▼               ▼
Profile Season Goal Club Info  Settings
      │
      └──────────────┐
                     ▼
               Start Week
                     │
                     ▼
              Weekly Focus
                     │
                     ▼
              World Events
                     │
                     ▼
              Match Preview
                     │
                     ▼
              Roll Visible Dice
                     │
                     ▼
          Probability Influence Engine
                     │
                     ▼
              Match Result
                     │
                     ▼
              Weekly Report
                     │
                     ▼
              Career Dashboard
```

---

# Primary Screens

## 1. Splash Screen

Tujuan:

* Menampilkan logo.
* Memuat data permainan.

Output:

* Main Menu.

---

## 2. Main Menu

Menu utama permainan.

Fitur:

* New Career
* Continue
* Settings
* Exit

---

## 3. Career Creation

Pemain membuat karakter.

Mencakup:

* Nama
* Posisi
* Kaki dominan
* Negara
* Akademi awal

Output:

* Career Dashboard.

---

## 4. Career Dashboard (Weekly Hub)

Merupakan pusat aktivitas permainan.

Dashboard menampilkan:

* Informasi pemain
* Target musim
* Informasi minggu berjalan
* Kondisi pemain
* Jadwal pertandingan berikutnya
* Tombol **Start Week**

Dashboard menjadi screen yang paling sering dikunjungi.

---

## 5. Weekly Focus

Pemain memilih maksimal dua Activity.

Contoh:

* Recovery
* Finihing Practice
* Tactical Analysis
* Team Chemistry
* Mental Coaching
* Personal Branding

Output:

* World Events.

---

## 6. World Events

Engine menjalankan simulasi dunia.

Contoh:

* Cedera pemain lain.
* Transfer.
* Pergantian pelatih.
* Berita media.
* Pemanggilan tim nasional.

Jumlah Event acak:

**0–2 Event per Week**

---

## 7. Match Preview

Menampilkan informasi pertandingan.

Contoh:

* Lawan
* Lokasi
* Form tim
* Kondisi pemain
* Target pertandingan

Output:

* Roll Dice.

---

## 8. Roll Visible Dice

Pemain:

1. Menekan START.
2. Melihat angka berputar.
3. Menekan STOP.

Nilai Dice diteruskan ke Probability Influence Engine.

---

## 9. Match Result

Menampilkan hasil simulasi.

Informasi:

* Skor
* Rating
* Statistik
* Gol
* Assist
* Cedera
* Penghargaan

---

## 10. Weekly Report

Ringkasan perubahan minggu tersebut.

Contoh:

* Attribute berubah.
* Morale berubah.
* Fitness berubah.
* Reputation berubah.
* Target musim diperbarui.

Output:

* Career Dashboard.

---

# Navigation Rules

Seluruh navigasi mengikuti aturan berikut.

* Career Dashboard selalu menjadi pusat navigasi.
* Setelah Weekly Report pemain selalu kembali ke Dashboard.
* Tidak ada screen yang membutuhkan lebih dari tiga klik untuk kembali ke Dashboard.
* Tidak ada pop-up yang memutus Core Career Loop.

---

# User Journey

Perjalanan pemain dalam satu minggu:

Career Dashboard

↓

Start Week

↓

Weekly Focus

↓

World Events

↓

Match Preview

↓

Visible Dice

↓

Match Result

↓

Weekly Report

↓

Career Dashboard

---

# UX Principles

* Satu screen = satu tujuan utama.
* Tombol utama selalu berada pada posisi yang konsisten.
* Informasi penting berada di bagian atas.
* Keputusan pemain tidak lebih dari dua klik sebelum Match.

---

# Validation Checklist

Blueprint dianggap berhasil apabila:

* Seluruh Career Loop dapat diselesaikan tanpa kebingungan.
* Tidak ada screen yang redundan.
* Navigasi tetap sederhana meskipun fitur bertambah.
* Dashboard tetap menjadi pusat aktivitas permainan.

---

# Exit Criteria

Dokumen ini selesai apabila seluruh screen MVP telah terdefinisi dan dapat dijadikan dasar pembuatan wireframe serta implementasi frontend.
