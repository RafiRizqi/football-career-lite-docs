---

id: PROD-002
title: Glossary
status: Draft
version: 0.1.0
owner: Product Team
approved_by: Founder
last_updated: 2026-08-01
depends_on:

* PROD-001
* GDD-000

---

# Football Career Lite — Glossary

## Purpose

Dokumen ini mendefinisikan istilah resmi yang digunakan dalam seluruh dokumentasi Football Career Lite.

Setiap istilah hanya memiliki **satu definisi resmi** dan harus digunakan secara konsisten pada seluruh dokumen desain, teknis, serta implementasi.

---

# Core Terms

## Career

Perjalanan lengkap seorang pemain sejak memulai di akademi hingga pensiun.

---

## Season

Satu periode kompetisi yang terdiri dari beberapa Week.

Satu Season memiliki tujuan, klasemen, statistik, dan pencapaian tersendiri.

---

## Week

Unit waktu utama dalam permainan.

Setiap Week selalu berakhir dengan satu Match.

---

## Match

Puncak gameplay pada setiap Week.

Match disimulasikan menggunakan Probability Influence Engine (PIE).

Pemain tidak mengontrol pertandingan secara real-time.

---

## Activity

Fokus persiapan yang dipilih pemain sebelum Match.

Pemain dapat memilih maksimal dua Activity setiap Week.

Contoh:

* Recovery
* Tactical Analysis
* Finishing Practice
* Team Chemistry

---

## Decision

Pilihan yang diambil pemain dan memiliki konsekuensi terhadap perjalanan karier.

Tidak semua Decision terjadi melalui Activity.

Contohnya:

* Menerima tawaran transfer.
* Memilih agen.
* Memilih fokus latihan.
* Menolak wawancara media.

---

## Event

Kejadian yang memengaruhi pemain, klub, atau dunia permainan.

Event dapat bersifat positif, negatif, atau netral.

Contoh:

* Cedera.
* Pemanggilan tim nasional.
* Pergantian pelatih.
* Krisis finansial klub.

---

## Probability Influence Engine (PIE)

Engine utama yang menghitung hasil simulasi berdasarkan atribut, kondisi pemain, kondisi dunia, dan faktor ketidakpastian.

PIE merupakan sumber resmi seluruh hasil simulasi.

---

## Visible Dice

Representasi visual dari faktor ketidakpastian.

Visible Dice memberikan modifier terhadap hasil simulasi, tetapi tidak pernah menjadi penentu utama.

---

## Narrative

Penjelasan tekstual mengenai hasil simulasi yang telah dihitung oleh PIE.

Narrative tidak boleh mengubah hasil Engine.

---

# Player Terms

## Attribute

Nilai numerik yang menggambarkan kemampuan pemain.

Contoh:

* Finishing
* Pace
* Passing
* Vision
* Mental
* Physical

---

## Trait

Karakteristik khusus yang memberikan perilaku unik kepada pemain.

Trait tidak selalu meningkatkan Attribute, tetapi dapat memengaruhi simulasi.

Contoh:

* Big Match Player
* Clinical Finisher
* Injury Prone
* Team Leader

---

## Potential

Batas maksimum perkembangan seorang pemain berdasarkan desain permainan.

Potential bukan jaminan bahwa pemain akan mencapai level tersebut.

---

## Overall (OVR)

Ringkasan umum kemampuan pemain.

OVR digunakan sebagai indikator, bukan satu-satunya ukuran kualitas pemain.

---

## Form

Performa pemain dalam beberapa pertandingan terakhir.

Form berubah relatif cepat.

---

## Fitness

Kondisi fisik pemain saat ini.

Fitness dipengaruhi oleh jadwal pertandingan, Activity, dan Event.

---

## Morale

Kondisi mental pemain.

Morale dipengaruhi oleh hasil pertandingan, hubungan dengan pelatih, menit bermain, dan Event.

---

## Reputation

Tingkat pengakuan pemain dalam dunia sepak bola.

Reputation memengaruhi peluang transfer, kontrak, dan perhatian media.

---

# World Terms

## Academy

Tahap awal karier pemain.

---

## Club

Organisasi tempat pemain berkarier.

---

## League

Kompetisi resmi yang berlangsung selama satu Season.

---

## Tournament

Kompetisi sistem gugur atau kompetisi khusus di luar League.

---

# Gameplay Terms

## Preparation

Seluruh aktivitas yang dilakukan sebelum Match.

Preparation mencakup Activity dan Decision.

---

## Progression

Perkembangan pemain, klub, maupun dunia permainan dari waktu ke waktu.

---

## Career Timeline

Riwayat perjalanan karier pemain dalam bentuk kronologis.

---

# Documentation Rule

Setiap istilah baru yang digunakan dalam dokumentasi wajib ditambahkan ke Glossary sebelum digunakan pada dokumen lain.

Perubahan definisi istilah harus dilakukan melalui proses review dokumentasi agar seluruh proyek tetap menggunakan bahasa yang konsisten.
