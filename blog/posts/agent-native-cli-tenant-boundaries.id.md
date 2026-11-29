---
title: Keamanan Agent-Native CLI Dimulai dari Batas Tenant
slug: agent-native-cli-tenant-boundaries
date: 2026-11-29
excerpt: Keamanan agent-native CLI bergantung pada scope tenant yang dicek server, permission yang dibatasi, dan hasil yang bisa diaudit. Ini checklist desain praktis buat tim SaaS.
tags: ai-agents, cli, multi-tenancy, application-security, software-engineering
keywords: agent-native CLI security, AI agent tenant isolation, multi-tenant authorization, agent tool permissions, audit logging for AI agents
---

Antarmuka baris perintah (CLI) bikin agent berbasis kecerdasan buatan (AI) lebih bisa diandalkan saat menjalankan operasi. Tapi kalau perintah yang salah kepanggil, CLI juga mempercepat dampaknya. Buat gue, keamanan agent-native CLI dimulai dari pertanyaan yang lebih penting daripada format command: aksi ini menyentuh data tenant siapa, dan apa bukti yang tersimpan setelahnya?

Di platform commerce seperti Dagango.com, garis batas itu nggak boleh samar. Gue pernah membangun sistem multi-tenant, termasuk monorepo Next.js dan FastAPI. Kriteria di artikel ini cocok buat konteks tersebut. Ini desain yang gue sarankan, tanpa mengklaim CLI-Anything sudah menerapkannya.

## Keamanan agent-native CLI bukan model otorisasi

Agent yang mengoperasikan antarmuka grafis (GUI) bisa salah membaca tombol, kehilangan konteks halaman, atau gagal saat layout berubah. Paper CLI-Anything menawarkan pendekatan berbeda: command yang terstruktur, state yang eksplisit, dan feedback yang deterministik. Itu target reliability yang berguna.

Otorisasi menjawab apakah pemanggil boleh menjalankan operasi pada resource itu.

Listing GitHub Trending yang dicatat di brief menunjukkan CLI-Anything mendapat 666 star hari itu dan totalnya 67.107. Angka ini menandakan developer tertarik. Tapi angka itu nggak membuktikan proyeknya siap production atau sudah lolos review security.

Perdebatan soal trust juga muncul di issue 64 repository Convex backend skill. Sejumlah pengguna keberatan karena ide aplikasi dikirim ke endpoint remote. Maintainer menjelaskan upload prompt dipakai untuk quickstart dan dibuang setelah keputusan environment dibuat.

Diskusi Hacker News soal issue itu meraih 267 poin. Banyak komentar menyorot kurangnya pemberitahuan yang jelas. Tujuan fitur dan persetujuan pengguna punya fungsi berbeda. Fitur bisa punya tujuan yang wajar, tetapi pengguna tetap perlu tahu apa yang dikirim.

## Bagaimana agent tool menjaga isolasi tenant?

Kalau agent mengirim `tenant_id=acme`, server jangan langsung menganggap agent berhak mengakses tenant itu. ID dari pemanggil cuma input. Kalau diterima mentah-mentah, command yang rapi tetap bisa jadi jalur akses lintas tenant.

Ambil scope tenant dari konteks autentikasi di server, lalu cek bahwa resource yang diminta memang milik tenant itu. Server juga menentukan operasi apa yang boleh dijalankan pemanggil. Isolasi tenant untuk AI agent ditegakkan lewat pemeriksaan di server, bukan instruksi prompt atau validasi argumen CLI.

Setiap tool response dan audit record sebaiknya menunjukkan scope efektif yang dipakai. Operator perlu bisa melihat siapa yang memulai request, tenant mana yang tersentuh, aksi apa yang dicoba, dan bagaimana hasilnya. Jangan masukkan secret atau seluruh payload customer hanya demi membuat log terasa lengkap.

Untuk platform commerce, gue akan pisahkan kemampuan tool berdasarkan dampaknya:

- **Read** mengambil data dalam scope tenant yang sudah diotorisasi.
- **Draft** menyiapkan perubahan tanpa membuatnya terlihat oleh pihak luar.
- **Commit** benar-benar menerapkan perubahan dan bisa mensyaratkan approval.

Model ini bikin permission agent lebih gampang diperiksa. Agent boleh menyiapkan perubahan produk, refund, atau pengaturan tenant. Sebelum commit, tampilkan preview yang menyebut target dan konsekuensinya, lalu minta orang yang berwenang menyetujui.

Approval harus melekat ke perubahan yang spesifik. Kalau jumlah refund berubah setelah disetujui, itu request baru dan perlu keputusan baru. Flag seperti “user sudah approve selama sesi ini” terlalu luas untuk jadi batas persetujuan.

## Apa yang perlu dibuktikan oleh test sebelum deploy?

Happy path bukan bukti bahwa batas tenant aman. Test harus sengaja mencoba menembus batas itu, bukan cuma memastikan command normal menghasilkan output yang benar.

Cakup skenario seperti ini:

- Membaca atau mengubah resource milik tenant lain.
- Menghilangkan, merusak, atau mengganti scope tenant.
- Mengulang request setelah timeout atau respons yang statusnya belum pasti.
- Mengirim perubahan di luar daftar aksi yang diizinkan.

Retry perlu perhatian khusus untuk refund dan operasi lain yang tidak idempotent. Idempotency key membantu request berulang mengembalikan hasil pertama, bukan menerapkan efek yang sama dua kali. Pastikan key itu dibatasi per tenant supaya request dari tenant berbeda nggak saling bentrok.

Test audit trail juga. Percobaan lintas tenant yang ditolak harus tercatat cukup jelas untuk investigasi, tanpa menyimpan konten sensitif. Aksi yang berhasil perlu terhubung dengan pemrakarsa, scope, approval, dan hasilnya. Kalau proses gagal di tengah jalan, log jangan memberi kesan seolah commit sukses.

Di monorepo Next.js dan FastAPI, taruh pemeriksaan izin di service yang memiliki operasi tersebut. CLI boleh memeriksa argumen supaya enak dipakai, tetapi policy check di server tetap harus berjalan untuk setiap request. Tanpa itu, client lain bisa melewati CLI dan memanggil endpoint langsung.

## FAQ Teknis

### Kalau agent sudah terautentikasi, apakah tenant ID dari tool call bisa dipercaya?
Nggak. Autentikasi menunjukkan principal yang mengirim request, bukan haknya terhadap semua tenant ID yang dia tulis. Server tetap harus menentukan atau memverifikasi scope untuk setiap akses resource.

### Apakah semua aksi agent harus menunggu approval manusia?
Nggak perlu. Aksi read-only dengan dampak rendah bisa berjalan memakai permission yang sempit. Approval lebih tepat diwajibkan untuk tindakan yang merusak data, berdampak ke uang, atau terlihat oleh pelanggan, dan persetujuannya harus terkait dengan perubahan tertentu.

### Apa yang perlu dicatat ketika request ditolak?
Simpan principal, scope tenant efektif, operasi yang dicoba, keputusan, dan correlation ID. Hindari menyalin secret atau payload customer penuh ke log.

Langkah praktisnya, pilih satu endpoint yang akan dipakai agent dan petakan batas aksesnya. Sebelum akses dibuka, tulis checklist ini:

- principal peminta,
- scope tenant,
- aksi yang diizinkan,
- kondisi approval,
- field audit.

Lalu test request yang sengaja menyebut tenant lain. Kalau server nggak bisa menjelaskan kenapa request itu ditolak, akses operasional agent belum siap.

Checklist ini bisa jadi acuan saat endpoint atau permission-nya berubah.