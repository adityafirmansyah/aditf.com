---
title: Self-Hosted Coding Agents Butuh Workflow Kecil yang Jelas
slug: self-hosted-agents-small-workflows
date: 2026-12-01
excerpt: Self-hosted coding agents bisa bantu kerja engineering yang berulang, asal alurnya punya batas akses, hasil yang bisa direview, dan ukuran keberhasilan yang nyata.
tags: ai-agents, self-hosting, software-engineering, devops
keywords: self-hosted coding agents, AI agent workflow, software factory automation, secure agent orchestration, human-in-the-loop development
---

Gue lebih pilih workflow kecil yang jelas daripada buru-buru membangun software factory sendiri.

Self-hosted coding agents memang bisa ngambil kerja berulang dari engineer, tapi setup yang kelihatan canggih belum tentu bikin perubahan lebih cepat sampai production. Ukur dulu kerja apa yang benar-benar selesai.

Tulisan Dmitry Kudryavtsev pada 29 November soal sistem agent self-hosted yang selalu aktif memantik diskusi menarik. Saat brief ini dipindai pada 1 Desember, thread Hacker News-nya mencatat 103 poin dan 42 komentar.

Angka itu memang nunjukin minat dan debatnya ramai, tapi belum menjawab apakah factory cocok buat semua tim.

## Self-hosted coding agents perlu workflow dengan batas yang jelas

Ada beberapa keputusan teknis di setup Kudryavtsev yang menurut gue layak diperhatikan.

Mesin virtual (virtual machine/VM) development dipisah dari jaringan service. Runner Continuous Integration and Continuous Delivery (CI/CD) ditempatkan di jaringan terisolasi, dan application programming interface (API) key agent lewat proxy. Credential production juga nggak ditaruh di lingkungan development.

Pemisahan ini penting karena prompt nggak bisa jadi security boundary. Kalau agent kebobolan atau salah jalan, infrastrukturnya yang seharusnya membatasi akses. Jangan cuma berharap model bakal patuh.

Alur kerjanya pun bisa diperiksa. Issue Forgejo diberi tahap research, plan, atau implement.

Job terjadwal jalan dengan privilege lebih rendah dan hasilnya diperiksa lewat verifier. Operator bisa melihat sesi agent, ikut mengarahkan, lalu menyetujui deploy ke branch utama.

Tapi, gue nggak akan menyalin semua komponennya mentah-mentah. Kudryavtsev sendiri menjelaskan banyak bagian yang harus dirawat: provisioning, aturan jaringan, service, sampai orchestration buatan sendiri.

Sistem yang ngirit waktu per task tapi bikin platform kedua buat dirawat bisa jadi cuma mindahin toil ke tempat lain.

## Pekerjaan apa yang cocok masuk AI agent workflow?

Mulai dari tugas yang definisi selesainya sudah konkret. Misalnya, menyelidiki test yang gagal, memperbarui dokumentasi, atau menangani issue kecil dengan check yang bisa diulang.

"Bikin produk lebih baik" terlalu kabur buat jadi definisi task. Itu cara cepat buat mendapati agent sudah kerja sejam, tapi nggak ada yang tahu ukuran suksesnya.

Sebelum nambah scheduler atau dashboard, tulis batas kerja dalam bahasa yang bisa dicek:

- **Input:** issue, kondisi repository, dan konteks yang boleh dipakai.
- **Output:** misalnya branch usulan atau draft pull request.
- **Validasi:** test dan policy yang harus lolos sebelum review.
- **Titik berhenti:** keputusan yang tetap harus diambil manusia.

Bikin branch usulan mungkin sudah cukup. Kalau satu template issue dan check Continuous Integration (CI) memenuhi kebutuhan, itu sistem yang bagus. Tambahan factory cuma masuk akal kalau mengatasi masalah yang nyata.

## Secure agent orchestration dimulai dari batas akses

Alasannya jelas: self-hosting saja belum bikin agent aman. Infrastruktur menentukan sejauh mana agent yang salah arah bisa menjangkau sistem kita.

VM development terpisah dari infrastruktur service. Runner CI ditempatkan di VLAN sendiri, sementara key deploy production disimpan di Semaphore. Job development nggak bisa mengakses secret Forgejo itu.

Hak untuk mengubah code beda dari hak deploy ke production. Job berkala yang menerima input luar tanpa validasi perlu akses lebih sedikit daripada issue buatan manusia.

Gue juga pakai Hermes untuk workflow multi-agent. Pengalaman itu bikin batas keamanan terasa nyata saat mengerjakan Dagango.com, monorepo Next.js dan FastAPI multi-tenant kami. Perubahan akses data perlu test isolasi tenant, dan patch dari agent tetap perlu direview.

Jangan kasih agent akses ke credential atau kewenangan deploy hanya karena implementasi awalnya terasa praktis. Approval harus jelas sebelum perubahan berpindah dari usulan ke production.

## Human-in-the-loop development perlu titik berhenti yang nyata

Istilah human-in-the-loop nggak berguna kalau engineer cuma muncul di diagram. Reviewer perlu paham perubahan yang diajukan dan punya kuasa untuk menghentikannya.

Di workflow Kudryavtsev, tugas masuk lewat issue dan pull request. Sesi agent bisa diperiksa, sementara deploy branch utama menunggu review dan approval.

Jangan pakai jumlah pull request sebagai ukuran sukses. Catat output yang diterima dan waktu yang habis buat review atau perbaikan. Seratus PR hasil agent tetap merepotkan kalau tim perlu seminggu buat memilahnya.

Satu pekerjaan berkala yang rutin menghasilkan patch kecil dan terverifikasi layak dipertahankan.

Sebelum memperbesar workflow, bandingkan hasilnya dengan cara manual:

- Seberapa sering output diterima tanpa perubahan besar?
- Berapa lama waktu engineer habis untuk review dan perbaikan?
- Seberapa besar dampak kalau agent atau verifier salah?

Kalau belum ada jawaban, ukur dulu sebelum menambah orchestration. Diskusi Hacker News bisa jadi pemicu untuk mengecek idenya, tapi bukti manfaatnya harus datang dari repository dan tim kita sendiri.

## Simpan pengetahuan project di repository

Kudryavtsev menyimpan panduan ringkas project di `AGENTS.md` dan dokumen panjang di Markdown dalam `docs/`. Dengan begitu, VM development yang dibangun ulang nggak menghapus konvensi yang agent butuhkan. Tim juga bisa review aturan itu di repository.

Panduan itu perlu berisi hal praktis, seperti command penting, batas arsitektur, dan aturan keamanan tenant. Catatan tiap sesi agent nggak perlu disalin semua; pilih informasi yang bakal kepakai lagi.

Menurut gue, jangan langsung merakit factory besar. Uji satu workflow dulu, hitung manfaatnya, lalu perluas kalau hasil dan batas keamanannya jelas.

Pilih task sempit yang aksesnya terbatas dan hasilnya bisa direview. Bandingkan output yang diterima dengan proses manual sebelum menambah automation.

## FAQ Teknis

### Apakah setiap agent self-hosted harus jalan di virtual machine sendiri?
Jawabannya belum tentu. Kudryavtsev memakai VM project yang bisa dibuang sebagai bagian dari model isolasinya. Batas yang dibutuhkan bergantung pada akses agent dan dampak kalau lingkungannya kompromi. Tentukan ancaman yang mau dihadapi dulu, baru pilih jumlah VM.

### Kalau test pull request lolos, bolehkah agent langsung deploy?
Test yang lolos belum otomatis memberi agent hak deploy. Simpan credential production secara terpisah dan tentukan siapa yang menyetujui deploy. Test membantu mengurangi risiko, tetapi keputusan akhirnya tetap punya pemilik.

### Apa yang perlu diukur sebelum menambah automation?
Bandingkan output yang diterima, pekerjaan ulang, dan waktu review manusia dengan baseline manual. Catat juga kegagalan yang melewati batas workflow. Jumlah pull request yang dihasilkan saja belum menggambarkan nilai delivery.