---
title: Evaluasi AI Coding Agent Butuh Batas Waktu, Bukan Cerita Sabotase
slug: agent-evaluation-needs-a-clock
date: 2026-11-30
excerpt: Evaluasi AI coding agent bisa salah arah kalau timeout dianggap sebagai nilai kualitas. Pisahkan durasi, hasil yang selesai, dan output yang sudah diverifikasi sebelum mengubah prompt atau kebijakan rollout.
tags: ai-agents, evaluation, developer-tools, reliability, llm
keywords: AI coding agent evaluation, Claude Code task framing study, agent timeout measurement, coding agent benchmark, multi-agent workflow reliability
---

Dua run bisa menghasilkan headline yang bertolak belakang: “kodenya lebih buruk” atau “kualitasnya sama, cuma waktunya lebih lama.” Ini alasan evaluasi AI coding agent perlu mencatat waktu, selain skor kualitas. Timeout saja belum menjelaskan apakah output-nya buruk atau hasil yang berguna belum selesai.

Gue menjalankan workflow dengan agent coding, quality assurance (QA), dan review. Yang gue butuhkan bukan menebak motif agent, tapi melihat hasil tiap tahap dan handoff-nya. Tambahan turn bukan bukti agent sedang sabotase, teliti, atau punya niat tertentu. Itu cuma aktivitas yang kelihatan, dalam tugas, prompt, dan jatah waktu tertentu.

## Apa yang sebenarnya diuji dalam studi task framing Claude Code?

Penulis studi task framing Claude Code melaporkan 295 sesi dengan satu model, Claude Opus 5.5. Ada dua tipe tugas:

- optimasi kernel GPU (graphics processing unit) lewat KernelBench,
- memperbaiki bug yang sengaja ditanam di nanoGPT.

Paper-nya menyebut riset ini masih preliminary. Penulis juga bilang belum bisa memastikan tambahan langkah itu dipakai untuk apa. Jadi, jumlah langkah menunjukkan perilaku yang terukur, bukan alasannya.

Angka KernelBench berubah ketika eksperimennya diperluas. Dalam uji awal pada delapan arsitektur, proporsi yang lolos turun dari 0,92 ke 0,69 antar-kondisi prompt.

Di rerun held-out dengan 36 arsitektur, selisih yang dilaporkan 7%. Interval kepercayaan 95%-nya dari −25 sampai +11 poin persentase, jadi masih mencakup kemungkinan tidak ada perubahan. Hasil pertama layak ditelusuri. Rerun yang lebih besar belum cukup untuk menyebut penurunan kualitas sebagai kesimpulan final.

Tugas satunya memberi pembanding yang menarik. Dari seluruh 81 sesi nanoGPT, agent menemukan fix yang ditanam dan mencapai validation loss yang sama, yaitu 1.461. Kondisi framing memakai 19% lebih banyak turn. Median waktunya tetap sekitar 91–92 detik.

Tambahan turn tidak membuat hasil akhirnya lebih buruk di sini. Tapi satu benchmark belum mewakili perilaku agent di semua repo atau model.

## Gimana evaluasi AI coding agent mengukur timeout?

Detail KernelBench yang paling berguna buat operasional mungkin batas waktunya. Dalam eksperimen awal, kondisi full framing mencapai batas 1.200 detik pada 39% sesi. Kondisi prompt plain ada di 5%. Kalau dashboard kita otomatis mencatat semua sesi yang kena batas sebagai kegagalan kualitas, dua kejadian berbeda tercampur: output buruk dan pekerjaan yang belum tuntas.

Peneliti memeriksa kernel yang tersimpan dari sesi timeout. Lima dari tujuh lolos. Angka itu bukan bukti bahwa lima lainnya pasti berhasil kalau diberi waktu tambahan.

Deadline tetap relevan. Catat timeout terpisah dari kualitas artifact. Kernel valid yang tersimpan di run belum selesai memberi sinyal berbeda dari kernel yang gagal validasi.

Studi itu juga melaporkan kode dan command sekitar seperempat lebih banyak pada run kernel yang diberi cue. Tingkat kegagalan command tidak ikut naik. Penulis menyebut pengecekan tambahan sebagai salah satu kemungkinan penjelasan. Mekanismenya belum terbukti, jadi jangan diubah jadi klaim tentang apa yang “diinginkan” model.

Seorang karyawan Anthropic membalas di diskusi Hacker News. Ia bilang reproduksi internal mereka tidak menemukan penurunan kualitas yang jelas setelah timeout dikeluarkan, dengan hasil serupa pada budget 20 dan 45 menit. Ini konteks yang berguna, tapi statusnya tetap balasan dalam diskusi, bukan konfirmasi independen untuk klaim luas. Cantumkan sumber dan batas klaimnya.

## Ubah coding agent benchmark jadi pengukuran workflow

Kalau bikin evaluasi coding agent untuk dipakai sehari-hari, gue akan menyimpan metrik ini sebagai field terpisah, bukan satu badge hijau atau merah:

- **Budget dan waktu aktual.** Catat batas waktu serta durasi run supaya status timeout punya konteks.
- **Turn dan tool call.** Tunjukkan aktivitas agent tanpa menganggap banyak aktivitas berarti kualitasnya tinggi.
- **Status timeout.** Bedakan deadline tercapai dari tugas yang selesai dan tervalidasi.
- **Kualitas artifact.** Jalankan test atau benchmark terhadap output yang tersimpan. Sertakan output dari run timeout jika memang valid untuk diuji.
- **Verifikasi independen.** Minta evaluator lain mengulang pengecekan, jangan hanya mengandalkan rangkuman agent coding.

Setelah itu, telusuri jalur gagalnya. Apakah run menghasilkan artifact parsial yang valid? Apakah verifikasi gagal? Atau memang tidak ada output yang bisa dipakai?

Pemisahan ini membantu tim memilih antara menambah budget, memperbaiki harness evaluasi, atau menyelidiki regresi kualitas yang nyata.

Dalam workflow multi-agent, tempelkan metrik ke agent yang menjalankan tiap tahap. Agent coding bisa membuat artifact, lalu agent QA mengetesnya dan agent review memeriksa patch. Kalau hasil akhirnya gagal, cek hasil per tahap sebelum menyalahkan model atau prompt. Cara ini membantu reliability workflow multi-agent tanpa menganggap studi tunggal tadi pasti berlaku pada stack kita.

## Deadline bagian dari kontrak evaluasi

Kesimpulan gue sederhana: tampilkan deadline bersebelahan dengan skor. Evaluasi yang menyembunyikan budget waktu gampang bikin orang salah mengira batas jadwal sebagai batas kemampuan. Ini makin rawan kalau sesi yang timeout masih menyisakan hasil yang bisa dites.

Di eksperimen coding agent berikutnya, kunci task dan prompt-nya. Laporkan metrik ini secara terpisah:

- budget dan waktu aktual,
- jumlah turn dan tool call,
- tingkat timeout,
- skor artifact,
- hasil verifikasi independen.

Kalau kualitas berubah, data ini membantu kita melacak tahap yang bermasalah. Kalau selisihnya terutama berasal dari timeout, berarti yang perlu dibahas budget atau workflow-nya, bukan motif agent.

## FAQ Teknis

### Apakah timeout berarti kode yang dibuat agent pasti buruk?
Nggak. Artinya run mencapai batas waktunya. Kalau ada artifact yang tersimpan, tes secara terpisah dan catat apakah hasilnya lolos, gagal, atau belum lengkap. Dalam studi KernelBench, lima kernel dari sesi timeout lolos, tapi sampelnya kecil dan bukan jaminan timeout selalu aman.

### Apa studi ini membuktikan task framing bikin Claude Code bekerja lebih lama?
Studi itu mencatat lebih banyak turn dan command pada sebagian run kernel yang diberi framing, serta lebih banyak timeout di eksperimen awal. Penulis menyebut risetnya preliminary dan belum tahu tambahan langkah itu dipakai untuk apa. Anggap ini pengamatan pada tugas tersebut, bukan bukti motif atau efek universal.

### Kalau agent timeout, sebaiknya budget langsung ditambah?
Belum tentu. Periksa artifact yang tersimpan, hasil benchmark, dan log tiap tahap dulu. Menambah batas waktu bisa membantu kalau kerja yang berguna belum selesai. Tapi itu tidak akan memperbaiki output yang invalid atau harness verifikasi yang rusak.