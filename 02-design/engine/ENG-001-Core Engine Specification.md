---

id: ENG-001
title: Core Engine Specification
status: Draft
version: 0.1.0
owner: Architecture Team
approved_by: Founder
last_updated: 2026-08-01
depends_on:

* ADR-0001
* ADR-0002
* ADR-0003
* PROD-001
* PROD-002
* GDD-000
* GDD-001
* GDD-002
* GDD-003
* GDD-004

---

# ENG-001 — Core Engine Specification

# Purpose

Core Engine merupakan pusat orkestrasi Football Career Lite.

Core Engine **tidak menghitung pertandingan** dan **tidak menjalankan formula gameplay**.

Core Engine hanya bertugas:

* mengatur urutan eksekusi,
* mengelola perpindahan Game State,
* mengoordinasikan seluruh Domain Engine.

Core Engine adalah "conductor", bukan "musician".

---

# Architecture Principles

## 1. Engine First

Seluruh gameplay berasal dari Engine.

UI hanya menampilkan hasil.

---

## 2. Single Responsibility

Setiap Domain Engine memiliki satu tanggung jawab utama.

Tidak boleh ada dua engine yang mengerjakan pekerjaan yang sama.

---

## 3. Stateless Execution

Setiap Domain Engine menerima input dan menghasilkan output.

Engine tidak menyimpan state permanen.

Seluruh state disimpan pada Game State dan Database.

---

## 4. Deterministic Pipeline

Urutan eksekusi engine selalu tetap.

Tidak boleh berubah karena UI.

---

## 5. UI Independence

Core Engine tidak mengetahui:

* React
* HTML
* CSS
* Android
* API
* Database Framework

Core Engine hanya mengetahui model permainan.

---

# Engine Overview

Football Career Lite terdiri atas delapan Domain Engine.

```text
Core Engine
│
├── Career Engine
├── Weekly Engine
├── Decision Engine
├── World Engine
├── Match Engine
├── Probability Influence Engine (PIE)
├── Narrative Engine
└── Progression Engine
```

---

# Domain Responsibilities

## Core Engine

Mengatur urutan eksekusi.

Tidak menghitung gameplay.

---

## Career Engine

Mengelola perjalanan pemain.

Contoh:

* Debut
* Promosi
* Transfer
* Retirement

---

## Weekly Engine

Mengatur siklus mingguan.

Contoh:

* Start Week
* Weekly Hub
* Weekly Report

---

## Decision Engine

Memproses seluruh keputusan pemain.

Contoh:

* Weekly Focus
* Event Choice
* Transfer Choice

---

## World Engine

Menggerakkan dunia permainan.

Contoh:

* Transfer NPC
* Cedera NPC
* Perubahan klasemen
* Pergantian pelatih

---

## Match Engine

Menjalankan simulasi pertandingan.

Bertanggung jawab menyiapkan seluruh data pertandingan.

---

## Probability Influence Engine (PIE)

Menghitung probabilitas hasil.

PIE menerima:

* kondisi pemain,
* kondisi lawan,
* konteks pertandingan,
* modifier dari Visible Dice.

PIE menghasilkan:

* Final Match Score
* Match Performance
* Outcome Data

---

## Narrative Engine

Mengubah hasil simulasi menjadi narasi.

Narrative Engine tidak boleh mengubah hasil simulasi.

---

## Progression Engine

Menghitung perkembangan setelah pertandingan.

Contoh:

* Attribute Growth
* Reputation
* Morale
* Fitness
* Awards

---

# Execution Flow

Seluruh minggu mengikuti urutan berikut.

```text
Start Week

↓

Weekly Engine

↓

Decision Engine

↓

World Engine

↓

Match Engine

↓

Probability Influence Engine

↓

Narrative Engine

↓

Progression Engine

↓

Career Engine

↓

Weekly Report

↓

End Week
```

Urutan ini bersifat tetap.

---

# Game State Ownership

| State       | Owner              |
| ----------- | ------------------ |
| Career      | Career Engine      |
| Week        | Weekly Engine      |
| Match       | Match Engine       |
| Decision    | Decision Engine    |
| World       | World Engine       |
| Narrative   | Narrative Engine   |
| Progression | Progression Engine |

Setiap state hanya memiliki satu pemilik.

Engine lain hanya boleh membaca atau menerima data yang diperlukan.

---

# Communication Rules

Seluruh komunikasi menggunakan prinsip berikut.

* Engine tidak boleh memanggil UI.
* Engine tidak boleh mengakses database secara langsung.
* Engine hanya menerima input dan menghasilkan output.
* Core Engine menjadi satu-satunya koordinator.

---

# Engine Pipeline

```text
Input

↓

Core Engine

↓

Domain Engine

↓

Updated Game State

↓

Core Engine

↓

Next Domain Engine

↓

Output
```

Setiap Domain Engine bekerja secara berurutan.

---

# Error Handling Principles

Jika salah satu Domain Engine gagal:

* proses minggu dihentikan,
* Game State terakhir tetap dipertahankan,
* tidak boleh terjadi perubahan sebagian (partial update),
* pemain harus dapat melanjutkan tanpa kehilangan Career.

---

# Validation Rules

Core Engine dianggap benar apabila:

* Tidak ada circular dependency.
* Setiap Domain Engine memiliki satu tanggung jawab.
* Seluruh Domain Engine mengikuti urutan eksekusi resmi.
* Tidak ada Engine yang bergantung pada UI.

---

# Non-Goals

Core Engine tidak bertanggung jawab terhadap:

* Perhitungan rumus pertandingan.
* Formula perkembangan atribut.
* Penyimpanan data.
* Tampilan antarmuka.
* Audio.
* Visual.

---

# Exit Criteria

ENG-001 dinyatakan selesai apabila:

* Seluruh Domain Engine telah teridentifikasi.
* Tanggung jawab setiap Domain Engine jelas.
* Pipeline eksekusi terdokumentasi.
* Menjadi acuan resmi seluruh seri ENG-002 hingga ENG-008.
