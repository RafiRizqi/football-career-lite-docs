---

id: GDD-004
title: Gameplay Systems
status: Draft
version: 0.1.0
owner: Product Team
approved_by: Founder
last_updated: 2026-08-01
depends_on:

* GDD-000
* GDD-001
* GDD-002
* GDD-003
* PROD-001
* PROD-002

---

# GDD-004 — Gameplay Systems

## Purpose

Dokumen ini mendefinisikan lima sistem gameplay utama yang membentuk Football Career Lite.

Setiap sistem memiliki tanggung jawab yang jelas, saling berinteraksi, dan bersama-sama membentuk Core Career Loop.

Dokumen ini belum menjelaskan algoritma maupun formula. Seluruh perhitungan akan dijelaskan pada seri **Engine Specification (ENG)**.

---

# System Overview

Football Career Lite dibangun di atas lima sistem utama.

```text
Career System
        │
        ▼
Weekly System
        │
        ▼
Decision System
        │
        ▼
Match System
        │
        ▼
Progression System
        │
        └──────────────┐
                       ▼
                 Career System
```

Kelima sistem membentuk satu siklus yang terus berulang selama Career berlangsung.

---

# 1. Career System

## Purpose

Mengelola perjalanan pemain dari awal karier hingga pensiun.

Career System merupakan sistem tingkat tertinggi yang menghubungkan seluruh sistem lainnya.

---

## Responsibilities

* Membuat Career baru.
* Menentukan fase karier.
* Menyimpan riwayat perjalanan pemain.
* Mengelola perpindahan Season.
* Mengakhiri Career.

---

## Inputs

* Match Result
* Progression
* Reputation
* Awards
* Injury
* Age

---

## Process

Career System mengevaluasi perkembangan pemain dan menentukan perubahan status.

Contoh:

* Promosi.
* Transfer.
* Debut.
* Pensiun.

---

## Outputs

* Career Timeline.
* Career Status.
* Season Target berikutnya.

---

## KPI

Pemain selalu merasa kariernya berkembang.

---

# 2. Weekly System

## Purpose

Mengatur ritme permainan setiap minggu.

Weekly System merupakan sistem yang paling sering digunakan pemain.

---

## Responsibilities

* Memulai Week baru.
* Menampilkan Weekly Hub.
* Menjalankan Weekly Focus.
* Menjalankan World Events.
* Menghasilkan Weekly Report.

---

## Inputs

* Kondisi pemain.
* Jadwal pertandingan.
* Target Season.
* Event aktif.

---

## Process

1. Weekly Hub.
2. Pilih maksimal dua Weekly Focus.
3. Jalankan World Events.
4. Masuk Match.

---

## Outputs

* Match Preview.
* Updated Player State.

---

## KPI

Satu Week selesai dalam kurang dari dua menit.

---

# 3. Match System

## Purpose

Menyimulasikan pertandingan berdasarkan kondisi pemain, lawan, dan dunia.

---

## Responsibilities

* Menampilkan Match Preview.
* Menjalankan Visible Dice.
* Mengirim data ke Probability Influence Engine.
* Menampilkan Match Result.

---

## Inputs

* Player State.
* Opponent State.
* Weekly Focus.
* World Context.
* Visible Dice.

---

## Process

1. Match Preview.
2. Roll Visible Dice.
3. Probability Influence Engine.
4. Generate Result.
5. Generate Narrative.

---

## Outputs

* Match Result.
* Player Rating.
* Match Statistics.
* Injury.
* Cards.
* Awards.

---

## KPI

Hasil pertandingan terasa adil, konsisten, dan masuk akal.

---

# 4. Decision System

## Purpose

Mengelola seluruh keputusan yang diambil pemain.

---

## Responsibilities

* Weekly Focus.
* Event Choice.
* Transfer Decision.
* Contract Decision.
* National Team Decision.
* Career Decision.

---

## Inputs

* Player Choice.
* Current Context.
* World State.

---

## Process

Setiap keputusan dievaluasi berdasarkan kondisi dunia saat itu.

Keputusan tidak selalu menghasilkan dampak langsung.

Sebagian keputusan memberikan konsekuensi jangka panjang.

---

## Outputs

* Updated World State.
* Updated Player State.
* Future Events.

---

## KPI

Tidak ada keputusan yang terasa sia-sia.

---

# 5. Progression System

## Purpose

Mengelola perkembangan seluruh elemen permainan.

---

## Responsibilities

* Attribute Growth.
* Reputation.
* Form.
* Fitness.
* Morale.
* Trait Development.
* Awards.

---

## Inputs

* Match Result.
* Weekly Focus.
* Event.
* Career Stage.

---

## Process

Progression dihitung setelah Match selesai.

Perubahan dapat bersifat kecil maupun besar tergantung performa dan konteks.

---

## Outputs

* Updated Attributes.
* Updated Reputation.
* Updated Form.
* Updated Fitness.
* Updated Morale.

---

## KPI

Pemain selalu merasakan perkembangan setelah beberapa Week.

---

# System Interaction

Hubungan antar sistem mengikuti urutan berikut.

```text
Career System

↓

Weekly System

↓

Decision System

↓

Match System

↓

Progression System

↓

Career System
```

Tidak ada sistem yang bekerja secara terisolasi.

Perubahan pada satu sistem harus dapat memengaruhi sistem lainnya melalui alur yang telah ditentukan.

---

# Design Rules

## Rule 1

Setiap sistem memiliki satu tanggung jawab utama (Single Responsibility).

---

## Rule 2

Sistem tidak boleh melewati urutan Career Loop.

---

## Rule 3

Seluruh hasil pertandingan harus berasal dari Probability Influence Engine.

---

## Rule 4

Narasi tidak boleh mengubah hasil simulasi.

---

## Rule 5

Semua sistem harus memperkuat minimal satu Primary Experience Pillar:

* Sense of Growth
* Sense of Achievement
* Sense of Identity

---

# Validation Checklist

Sebelum implementasi dimulai, pastikan:

* Setiap sistem memiliki input dan output yang jelas.
* Tidak ada tanggung jawab yang tumpang tindih.
* Semua sistem mengikuti Core Career Loop.
* Semua sistem mendukung Product Charter.
* Semua sistem dapat diimplementasikan tanpa interpretasi tambahan.

---

# Exit Criteria

Dokumen ini dianggap selesai apabila:

* Lima Gameplay Systems telah terdefinisi.
* Hubungan antar sistem telah jelas.
* Seluruh sistem siap diturunkan menjadi Engine Specification.
* Programmer dapat memahami struktur gameplay tanpa membaca kode.
