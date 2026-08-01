---

id: PROD-001
title: Product Charter
status: Draft
version: 1.0.0
owner: Product Team
approved_by: Founder
last_updated: 2026-08-01
depends_on:

* ADR-0001
* ADR-0002
* ADR-0003

---

# Football Career Lite — Product Charter

## 1. Executive Summary

Football Career Lite adalah game simulasi karier sepak bola berbasis keputusan (Decision-Based Football Career Simulation) yang berfokus pada perjalanan seorang pemain dari akademi hingga menjadi legenda dunia.

Permainan dibangun menggunakan **Probability Influence Engine (PIE)**, yaitu sistem simulasi yang menghitung hasil pertandingan berdasarkan kemampuan pemain, kondisi dunia, dan faktor ketidakpastian yang direpresentasikan melalui Visible Dice.

Tujuan utama permainan bukan memenangkan setiap pertandingan, tetapi membangun perjalanan karier yang unik dan bermakna.

---

# 2. Product Vision

Menciptakan game simulasi karier sepak bola yang ringan, cepat dimainkan, memiliki replayability tinggi, dan membuat setiap pemain merasakan bahwa tidak ada dua perjalanan karier yang benar-benar sama.

---

# 3. Product Mission

* Menghadirkan simulasi karier yang adil dan konsisten.
* Membuat setiap keputusan pemain memiliki konsekuensi nyata.
* Memberikan pengalaman bermain yang singkat namun memuaskan.
* Menjadi fondasi bagi pengembangan engine Simulation Universe di masa depan.

---

# 4. Core Philosophy

Football Career Lite dibangun di atas tiga prinsip utama.

1. **Player Makes Decisions**
2. **Engine Determines Consequences**
3. **Narrative Explains Results**

Visible Dice berfungsi sebagai sumber ketidakpastian, bukan penentu utama hasil.

---

# 5. Design Pillars

## 5.1 Meaningful Decisions

Seluruh keputusan pemain harus memberikan dampak yang dapat dirasakan.

---

## 5.2 Fair Simulation

Keberhasilan lebih banyak dipengaruhi oleh persiapan daripada keberuntungan.

---

## 5.3 Dynamic Career

Karier pemain selalu berkembang.

NPC, liga, dan dunia juga berkembang tanpa bergantung pada pemain.

---

## 5.4 High Replayability

Setiap karier memiliki kemungkinan cerita yang berbeda.

---

## 5.5 Simplicity First

Permainan harus mudah dipahami tetapi sulit dikuasai.

---

# 6. Target Audience

Target utama:

* Pecinta sepak bola.
* Penggemar game simulasi.
* Pemain yang menyukai pilihan dan konsekuensi.
* Pengguna perangkat desktop maupun mobile.

---

# 7. Scope (MVP)

Versi pertama permainan mencakup:

* Pembuatan karakter.
* Akademi sepak bola.
* Sistem latihan.
* Persiapan pertandingan.
* Visible Dice.
* Probability Influence Engine.
* Simulasi pertandingan.
* Statistik pemain.
* Perkembangan atribut.
* Liga.
* Cedera.
* Reputasi.
* Save & Load Career.

---

# 8. Out of Scope (MVP)

Fitur berikut tidak termasuk dalam MVP:

* Multiplayer.
* Manajemen klub.
* Microtransaction.
* Open World.
* 3D Match.
* Voice Acting.
* Online Economy.
* Mod Support.

Fitur-fitur tersebut dapat dipertimbangkan setelah MVP stabil.

---

# 9. Core Gameplay Loop

Career

↓

Preparation

↓

Choose up to 2 Activities

↓

Match

↓

Visible Dice

↓

Probability Influence Engine

↓

Result

↓

Career Progression

↓

Repeat

---

# 10. Success Metrics

MVP dianggap berhasil apabila:

* Pemain memahami gameplay dalam kurang dari 5 menit.
* Satu musim dapat dimainkan dalam 15–30 menit.
* Setiap karier menghasilkan pengalaman yang berbeda.
* Pemain terdorong untuk memulai karier baru setelah menyelesaikan satu perjalanan.

---

# 11. Development Principles

* Engine First.
* Documentation Before Implementation.
* Simplicity Over Complexity.
* Fairness Over Randomness.
* Every Feature Must Support Core Player Fantasy.
* No Feature Without Clear Purpose.

---

# 12. Definition of Success

Football Career Lite dinyatakan berhasil apabila mampu membuat pemain berkata:

> "Aku ingin memulai satu karier lagi dan melihat bagaimana hasilnya jika kali ini aku mengambil keputusan yang berbeda."

Dokumen ini menjadi referensi utama seluruh proses desain dan pengembangan Football Career Lite.
