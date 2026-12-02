---
title: "Linux cgroup TCP throttling: saat download nginx melambat sendiri"
slug: linux-cgroup-tcp-throttling
date: 2026-12-02
excerpt: Linux cgroup TCP throttling bisa bikin satu service melambat meski counter host terlihat normal. Gue bahas cara melacak gejalanya dari nginx sampai reclaim kernel dan metrik per-cgroup.
tags: linux, performance, networking, observability, self-hosting
keywords: Linux cgroup TCP throttling, nginx slow downloads debugging, bpftrace TCP diagnostics, memory.events sock_throttled, systemd cgroup performance
---

RAM server masih longgar, counter network global bersih, tapi download dari satu jalur nginx bisa seret berjam-jam.

Kombinasi ini bukan alasan buat langsung nuduh konfigurasi nginx atau provider jaringan.

Linux control group (cgroup) bisa bikin TCP (Transmission Control Protocol) satu service kena throttle walau kondisi host terlihat sehat. Jadi, Linux cgroup TCP throttling pas dipakai sebagai kerangka untuk menelusuri kenapa download nginx melambat.

Tulisan engineering CDN77 tanggal 25 November membedah kasus seperti ini.

Yang layak ditiru bukan sekadar hafalan soal perilaku kernel.

Cara investigasinya yang berguna: bandingkan jalur request, intip state TCP, ikuti call path kernel sampai memory reclaim, lalu cari metrik di level tempat tekanannya muncul.

## Cari batas prosesnya sebelum menyalahkan jaringan

Masalah yang dilaporkan muncul sesekali pada koneksi nginx saat cache miss.

Tes `curl` langsung di server berjalan normal, lalu reboot bikin kondisi itu hilang sementara.

Belum tentu semua kemungkinan lain langsung gugur, tetapi perbandingan tadi membantu mempersempit lokasi masalah ke konteks service.

Nah, request cache hit dan cache miss bisa melewati jalur kerja yang berbeda walaupun masuk lewat nginx yang sama.

Tes transfer dari shell juga belum tentu memakai control group (cgroup), accounting memori, atau kondisi socket milik proses nginx.

Hasil tes yang kelihatan sehat bisa saja cuma menguji proses yang berbeda.

Biar perbandingannya adil, gue akan mulai dari matriks kecil:

- request nginx yang kena cache dan yang miss,
- transfer lewat nginx dibanding `curl` langsung,
- service yang bermasalah dibanding proses lain di host,
- kondisi sebelum dan selama slowdown.

Samakan dulu detail tesnya:

- client,
- file,
- rute jaringan.

Yang kita ubah cuma boundary eksekusi.

Variabel lain dijaga tetap.

## Kenapa Linux cgroup TCP throttling lolos dari counter global?

Tim CDN77 mengintip `tcp_rcv_established` pakai `bpftrace`, tool tracing untuk eBPF (extended Berkeley Packet Filter).

Nilai `rcv_ssthresh` mentok di empat kali advertised maximum segment size (MSS).

Arah debug-nya berubah: telusuri receive TCP dulu.

Sesudah itu mereka membaca call path kernel sampai `tcp_under_memory_pressure()` dan tekanan socket pada cgroup.

Di sini letak jebakannya: status tekanan bisa muncul di satu cgroup, sementara counter host `TcpExtTCPMemoryPressures` tetap nol.

Angka nol itu merujuk ke tekanan global, bukan state spesifik service.

Counter global yang nol belum menjawab apakah service ini ikut kena tekanan di cgroup-nya.

Mereka menemukan reclaim shortfall pada 512 halaman.

Kalau page berukuran 4 KiB, ukurannya setara 2 MiB.

Pada versi kernel yang mereka investigasi, rasionya menggambarkan efisiensi reclaim, bukan jumlah RAM kosong yang tersisa di mesin.

Flag tekanan socket cgroup bisa bertahan setidaknya satu detik.

Jangan anggap angka dan alur ini berlaku rata di semua kernel sekarang.

Detailnya bergantung versi.

Cek kernel yang benar-benar dipakai service dan telusuri call path-nya sebelum memakai penjelasan ini untuk insiden lain.

## Jalankan tracing di boundary yang sama dengan service

Urutan diagnosisnya tetap berguna walau mekanisme kernel persisnya berbeda:

- Pastikan gejala terbatas ke service, jalur request, atau seluruh host.
- Cocokkan hasil per-service dengan counter host dan protokol global.
- Amati state runtime saat slowdown benar-benar muncul.
- Baca source kernel untuk versi yang terpasang.
- Ulangi tes dalam unit systemd atau container yang sama.

Poin terakhir sering kelupaan.

Perintah dari shell interaktif belum tentu mendapat kebijakan resource yang sama dengan service.

Cek keanggotaan cgroup proses dan konfigurasi memori yang aktif.

Buat investigasi systemd cgroup performance, batas unit itu bagian dari eksperimen, nggak bisa dianggap detail deployment yang boleh dilewatkan.

Workaround langsung di laporan CDN77 memindahkan nginx ke root cgroup.

Pada jalur yang mereka teliti, `vmpressure()` langsung kembali dari sana.

Itu membantu setup mereka, tapi bukan berarti cgroup sebaiknya dimatikan.

Cgroup tetap berguna buat mengatur resource dan mengisolasi service.

Menghindarinya bisa memindahkan masalah ke tempat lain tanpa membuat perilaku resource lebih mudah ditebak.

Jalankan workaround itu hanya setelah bukti di mesin lo cocok dengan versi kernel dan call path yang sama.

Kalau sinyalnya beda, kemungkinan diagnosisnya juga beda.

## Metrik harus mengikuti tempat tekanannya muncul

Menurut tulisan CDN77, investigasi itu ikut menghasilkan counter `sock_throttled` di `memory.events` pada Linux 6.19.

Buat gue, pelajaran operasionalnya jelas: metrik harus tersedia pada boundary yang mengalami gangguan.

Counter host dan protokol global tetap berguna, tapi belum cukup saat kondisinya khusus satu cgroup.

Di service Linux yang berjalan lewat systemd atau container runtime, pantau perubahan memory events cgroup bersamaan dengan throughput dan latency service.

Labeli datanya dengan unit atau cgroup supaya angka agregat nggak menenggelamkan satu service.

Catat juga versi kernel saat insiden; nama counter dan implementasi bisa berubah di release lain.

Checklist waktu incident:

- Simpan pembacaan cgroup dan memory events unit yang terdampak saat slowdown.
- Bandingkan dengan counter memori dan TCP global di host.
- Catat release kernel serta limit cgroup service.
- Ulangi request lewat boundary service yang sama sambil tracing.
- Validasi workaround pada kernel itu sebelum rollout lebih luas.

Checklist ini bukan resep untuk semua kasus throughput turun.

Setidaknya, kita nggak berhenti di kalimat “host-nya sehat” saat satu cgroup menunjukkan cerita lain.

## FAQ Teknis

### Apa counter `TcpExtTCPMemoryPressures` nol berarti tekanan memori TCP mustahil terjadi?
Nggak. Laporan CDN77 menunjukkan tekanan socket pada cgroup tetap muncul saat counter global itu nol. Periksa state per-cgroup juga, jangan cuma dashboard host.

### Apakah service lambat sebaiknya dipindah ke root cgroup?
Jangan dijadikan langkah default. Lakukan hanya kalau tracing di kernel yang dipakai menunjukkan perilaku `vmpressure()` yang sama seperti di laporan itu.

### Apakah jendela reclaim 512 halaman selalu berlaku di semua kernel Linux?
Anggap angka itu sebagai mekanisme pada versi kernel yang diteliti dalam laporan. Periksa page size dan code path versi deployment sebelum memakai angka 2 MiB untuk menjelaskan insiden lain.
