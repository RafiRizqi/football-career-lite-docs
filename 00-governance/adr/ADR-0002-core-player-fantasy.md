---

id: ADR-0002
title: Core Player Fantasy
status: Locked
version: 1.0.0
owner: Product Team
approved_by: Founder
last_updated: 2026-08-01
category: Product
depends_on:

* ADR-0001

---

# ADR-0002 — Core Player Fantasy

## Status

**LOCKED**

---

# Context

Setelah genre resmi Football Career Lite ditetapkan sebagai **Decision-Based Football Career Simulation**, proyek memerlukan definisi mengenai pengalaman utama (Core Player Fantasy) yang ingin dirasakan pemain.

Core Player Fantasy menjadi acuan seluruh desain gameplay dan berfungsi sebagai "North Star" dalam setiap keputusan pengembangan.

Tanpa definisi ini, fitur-fitur baru berisiko berkembang tanpa arah yang jelas.

---

# Decision

Core Player Fantasy Football Career Lite ditetapkan sebagai:

> **"Membangun karier sepak bola yang unik, dari pemain akademi hingga legenda dunia, melalui keputusan-keputusan yang bermakna."**

Setiap pemain harus merasa bahwa perjalanan kariernya berbeda dengan pemain lain.

Tidak ada dua karier yang identik.

---

# Design Goals

Game harus mampu memberikan pengalaman berikut.

* Pemain memulai dari level yang rendah.
* Setiap musim membawa tantangan baru.
* Setiap keputusan memiliki konsekuensi jangka pendek maupun jangka panjang.
* Pemain dapat gagal, bangkit, berkembang, atau pensiun dengan cerita yang berbeda.
* Dunia tetap berkembang walaupun pemain tidak melakukan interaksi tertentu.

---

# Design Implications

Seluruh fitur harus mendukung perjalanan karier.

Contohnya:

## Wajib Ada

* Akademi
* Latihan
* Pertandingan
* Cedera
* Transfer
* Tim Nasional
* Penghargaan
* Reputasi
* Hubungan dengan pelatih
* Perkembangan atribut

---

## Tidak Menjadi Prioritas MVP

* Mini game kosmetik
* Kustomisasi stadion
* Sistem manajemen klub
* Mode multiplayer
* Marketplace
* Fitur sosial yang tidak memengaruhi karier

---

# Player Motivation

Football Career Lite dirancang agar pemain terus kembali bermain karena ingin mengetahui:

* Bagaimana kariernya berkembang.
* Apakah keputusan yang diambil terbukti benar.
* Apakah mampu mencapai level yang lebih tinggi.
* Apakah mampu menjadi legenda.
* Bagaimana cerita kariernya berakhir.

Dice bukan alasan utama pemain kembali bermain.

Dice hanyalah alat untuk menciptakan ketidakpastian yang realistis.

---

# Success Criteria

Core Player Fantasy dianggap berhasil apabila pemain:

* Merasa setiap karier memiliki cerita yang berbeda.
* Merasa keputusan yang diambil benar-benar memengaruhi perjalanan karier.
* Merasa memiliki identitas pemain yang berkembang dari waktu ke waktu.
* Ingin memulai karier baru untuk mencoba pendekatan yang berbeda.

---

# Alternatives Considered

## Fokus pada pertandingan

Ditolak.

Pertandingan hanyalah salah satu bagian dari perjalanan karier.

---

## Fokus pada Dice

Ditolak.

Dice merupakan mekanisme pendukung, bukan tujuan utama permainan.

---

## Fokus pada Narasi

Ditolak.

Narasi hanya menjelaskan hasil simulasi yang dihitung oleh engine.

---

# Consequences

Setiap fitur baru wajib menjawab pertanyaan berikut:

> **Apakah fitur ini membantu pemain membangun karier yang unik?**

Jika jawabannya **tidak**, maka fitur tersebut tidak boleh menjadi bagian dari MVP.

---

# References

* ADR-0001 — Official Game Genre
* ADR-0003 — Dice Philosophy
