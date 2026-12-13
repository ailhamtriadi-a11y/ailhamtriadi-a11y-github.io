---
title: "Bab 2 - Fungsi Real"
date: 2026-12-13 18:55:59 +0800
categories: [Matematika]
tags: [fungsi real, kalkulus, matematika]
author: Ailham Triadi
description: "Ringkasan materi Bab 2 Fungsi Real beserta file PDF lengkap."
---

## Pengertian Fungsi Real

Suatu fungsi dapat dipandang sebagai mesin hitung. Fungsi menerima suatu nilai masukan dan menghasilkan tepat satu nilai keluaran. Beberapa nilai masukan yang berbeda dapat menghasilkan nilai keluaran yang sama.

Jika \(A\) dan \(B\) merupakan himpunan bagian dari bilangan real, fungsi:

\[
f:A\rightarrow B
\]

memasangkan setiap \(x\in A\) dengan tepat satu nilai \(y=f(x)\in B\).

- Himpunan \(A\) disebut **domain** atau daerah asal.
- Himpunan \(B\) disebut **kodomain**.
- Himpunan seluruh nilai \(f(x)\) yang diperoleh disebut **range** atau daerah hasil.
- \(x\) disebut peubah bebas.
- \(y=f(x)\) disebut peubah terikat.

## Domain Alami dan Range

Jika domain suatu fungsi tidak ditentukan secara khusus, maka domainnya adalah domain alami. Domain alami terdiri atas semua bilangan real yang membuat aturan fungsi bernilai real.

\[
D_f=\{x\in\mathbb R:f(x)\in\mathbb R\}
\]

\[
R_f=\{f(x):x\in D_f\}
\]

### Contoh

Untuk:

\[
f(x)=\sqrt{2-x-x^2}
\]

nilai di dalam akar harus tidak negatif:

\[
2-x-x^2\geq0
\]

Sehingga:

\[
D_f=[-2,1]
\]

Karena bentuk akar selalu bernilai tidak negatif dan nilai maksimumnya adalah \(3/2\), maka:

\[
R_f=\left[0,\frac{3}{2}\right]
\]

## Grafik Fungsi

Grafik fungsi \(y=f(x)\) merupakan himpunan titik-titik \((x,f(x))\) pada bidang koordinat. Untuk menggambarnya, tentukan domain terlebih dahulu, hitung beberapa nilai fungsi, lalu hubungkan titik-titik tersebut sesuai karakteristik fungsi.

## Fungsi Genap dan Fungsi Ganjil

### Fungsi genap

Fungsi \(f\) disebut genap jika:

\[
f(-x)=f(x)
\]

untuk setiap \(x\) pada domainnya. Grafik fungsi genap simetri terhadap sumbu \(y\).

### Fungsi ganjil

Fungsi \(f\) disebut ganjil jika:

\[
f(-x)=-f(x)
\]

untuk setiap \(x\) pada domainnya. Grafik fungsi ganjil simetri terhadap titik asal \((0,0)\).

Contoh fungsi genap adalah \(f(x)=x^2+3\). Contoh fungsi ganjil adalah \(f(x)=2x^3+4x\). Suatu fungsi dapat pula bukan genap maupun ganjil.

## Operasi pada Fungsi

Misalkan \(f\) dan \(g\) mempunyai domain yang sama, maka:

\[
(f+g)(x)=f(x)+g(x)
\]

\[
(f-g)(x)=f(x)-g(x)
\]

\[
(fg)(x)=f(x)\cdot g(x)
\]

\[
\left(\frac fg\right)(x)=\frac{f(x)}{g(x)},\qquad g(x)\neq0
\]

Domain operasi fungsi adalah irisan dari domain fungsi asal. Untuk pembagian, nilai \(x\) yang membuat penyebut bernilai nol harus dikeluarkan.

## Fungsi Komposisi

Fungsi komposisi \(g\circ f\) didefinisikan sebagai:

\[
(g\circ f)(x)=g(f(x))
\]

Artinya, nilai \(x\) diproses terlebih dahulu oleh fungsi \(f\), kemudian hasilnya diproses oleh fungsi \(g\).

Domain fungsi komposisi \(g\circ f\) memenuhi dua syarat:

1. \(x\) berada pada domain \(f\).
2. \(f(x)\) berada pada domain \(g\).

Secara singkat:

\[
D_{g\circ f}=\{x\in D_f:f(x)\in D_g\}
\]

Urutan komposisi umumnya penting. Secara umum:

\[
f\circ g\neq g\circ f
\]

### Contoh

Diketahui:

\[
f(x)=x+5
\]

dan

\[
g(x)=\frac{1}{x-4}
\]

Fungsi komposisinya adalah:

\[
(g\circ f)(x)=g(f(x))=\frac{1}{(x+5)-4}=\frac1{x+1}
\]

Fungsi ini terdefinisi untuk \(x\neq-1\).

## Lampiran Materi Lengkap

Materi lengkap beserta contoh dan soal latihan dapat diunduh melalui:

- [Unduh PDF Fungsi Real]({{ '/assets/files/Fungsi-Real.pdf' | relative_url }})

> Disusun oleh **Ailham Triadi**
