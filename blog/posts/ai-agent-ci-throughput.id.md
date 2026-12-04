---
title: AI Coding Agent CI: Atur Jumlah Agent dari Kapasitas Verifikasi
slug: ai-agent-ci-throughput
date: 2026-12-04
excerpt: AI coding agent CI bisa jadi batas throughput tim. Ukur antrean dan waktu verifikasi, lalu sesuaikan jumlah agent dengan kapasitas pipeline yang benar-benar ada.
tags: ai-agents, ci, software-engineering, developer-productivity
keywords: AI coding agent CI, CI pipeline optimization, agent concurrency control, fast continuous integration, developer feedback loop
---

# AI Coding Agent CI: Atur Jumlah Agent dari Kapasitas Verifikasi

Gue sering lihat orang fokus ke berapa banyak agent yang bisa jalan barengan. Buat tim kita, pertanyaan yang lebih berguna: pipeline sanggup memeriksa hasilnya secepat apa? Kalau jawabannya lambat, tambahan agent cuma bikin antrean panjang dan reviewer kebagian lebih banyak kerjaan tertunda.

Kapasitas continuous integration (CI) jadi pembatas throughput. Jadi, sebelum menaikkan jumlah agent, gue bakal lihat dulu apakah loop verifikasi kita kuat menampung laju perubahan yang masuk.

Moab punya contoh yang menarik. Mereka melaporkan codebase jutaan baris dan percobaan awal CI dengan pytest-xdist yang timeout setelah tiga jam. pytest-xdist merupakan plugin untuk menjalankan test pytest di beberapa proses.

Sesudah jalur kritisnya dibenahi, median waktu CI mereka turun ke bawah satu menit. Angka ini milik Moab, bukan janji buat semua tim kecil. Pelajarannya buat gue: kalau proses verifikasi makan waktu, code yang cepat dibuat belum tentu cepat sampai ke pengguna.

## Apa yang perlu diukur AI coding agent CI sebelum menambah agent?

Gue akan pisahkan waktu antre dari waktu eksekusi. Check hijau dalam 50 detik terasa cepat, tapi beda ceritanya kalau commit sudah menunggu 20 menit sebelum runner mulai.

Catat beberapa metrik ini:

- Waktu antre dari commit siap diproses sampai runner mulai jalan.
- Durasi jalur kritis, yaitu check yang harus selesai sebelum merge.
- Cache hit dan miss, termasuk setup yang terulang saat cache miss.
- Test flaky yang bikin engineer mengulang job atau ragu pada hasilnya.

Metrik tadi membantu kita melihat sumber macet. Kalau antrean terus naik, kapasitas runner atau batas concurrency bisa jadi biang masalah. Jalur kritis yang lama sering menunjuk ke test lambat, dependency serial, atau setup mahal.

Test flaky juga bikin rugi. Kita menghabiskan kapasitas untuk retry, tapi hasil CI malah makin susah dipercaya.

## Hasil Moab datang dari beberapa tuas, bukan runner yang lebih besar

Moab menangani masalahnya lewat parallelism, caching, hardware lebih cepat, dan menghapus kerja yang nggak perlu. Semua pendekatan itu punya peran masing-masing.

Beli runner yang lebih besar mungkin mempercepat satu job. Tapi itu belum tentu menghilangkan langkah mubazir atau memperbaiki pembagian test yang timpang.

Mereka membagi test memakai data durasi dari eksekusi sebelumnya. Longest-processing-time scheduling di runner membantu menyebar job berdasarkan lamanya proses, bukan cuma jumlah test.

Kalau satu worker kebagian test-test yang lambat sementara worker lain selesai duluan, pembagian yang kelihatan rata di atas kertas ternyata bikin waktu tunggu baru.

Parallel job efektif kalau check-nya independen. Jalur kritis tetap mengikuti job yang harus selesai berurutan sebelum keputusan merge.

Moab juga menyebut persistent storage untuk runner, local Git mirror, Docker image cache, dan snapshot development database di Amazon Simple Storage Service (S3). Semua itu memangkas setup atau download berulang.

Tapi state yang tersimpan di runner perlu dijaga. Tim harus jelas soal akses dan pemeliharaannya. Speed tambahan tetap punya beban operasional.

## Feedback yang cepat ikut menentukan batas jumlah agent

Tulisan Moab menghubungkan CI yang cepat dengan iteration loop agent yang lebih singkat. Gue setuju dengan arah pikirnya: jumlah agent aktif bukan ukuran throughput kalau hasilnya hanya menambah antrean yang belum selesai diperiksa.

Di Hacker News, ada praktisi yang mengusulkan estimasi backlog CI sebagai dasar mengatur berapa agent yang boleh diluncurkan. Diskusinya juga mengangkat dua risiko praktis:

- Cache bersama bisa diracuni kalau code untrusted boleh memulai CI dan mengubah isinya.
- Tagihan hosted runner bisa mengurangi manfaat job singkat, tergantung model biayanya.

Kalau antrean membesar sementara jalur kritis stabil, gue akan mengurangi laju launch atau menambah kapasitas runner. Kalau antrean pendek tapi jalur kritis lama, fokusnya pindah ke test selection, parallelism, dan setup.

Menambah agent nggak menyembuhkan test suite yang lambat. Kita cuma memperbanyak perubahan yang menunggu.

Dagango.com juga berjalan dengan batasan tim kecil dan deployment yang dikelola sendiri. Bukan berarti kita memakai setup runner Moab.

Buat gue, langkah yang masuk akal: ukur pipeline, pasang batas concurrency konservatif, dan pertahankan final check tepercaya sebelum merge atau deploy. Nanti batasnya dinaikkan dari data antrean, bukan dari angka fleet yang terlihat keren.

## Cara mulai menerapkan kontrol ini di tim kecil

Gue akan mulai dengan beberapa langkah praktis:

- Catat waktu antre dan durasi jalur kritis untuk workflow yang relevan.
- Pisahkan check wajib dari check yang mahal atau kurang memberi sinyal.
- Tentukan check mana yang harus jalan setiap ada perubahan.
- Kurangi setup berulang dengan cache atau mirror yang disengaja.
- Dokumentasikan pemilik cache dan aturan invalidasinya.
- Tetapkan jumlah maksimum agent aktif, lalu turunkan batas saat antrean verifikasi terlalu lama.
- Pertahankan final verification terisolasi dan tepercaya sebelum merge atau deploy.

Tujuannya CI pipeline optimization yang memperpendek developer feedback loop tanpa mengorbankan kepercayaan. Median di bawah satu menit nggak berguna kalau check-nya kurang lengkap, flaky, atau gampang dikelabui.

Check hijau yang salah tetap bisa mengirim bug ke production. Cepat saja bukan berarti aman.

## FAQ Teknis

### Perlukah concurrency agent diubah setiap kali satu run CI lambat?
Nggak. Satu run lambat belum cukup buat mengubah batas. Gue bakal cek tren antrean dan durasi jalur kritis dulu.

Kalau backlog terus tumbuh, baru turunkan concurrency. Satu kejadian anomali belum alasan buat bikin fleet berubah-ubah.

### Apakah caching bisa bikin CI nggak aman saat agent mengirim code?
Bisa. Cache bersama rawan kalau code untrusted bisa menulis ke sana. Job tepercaya yang membaca hasil itu ikut menanggung risikonya.

Batasi izin tulis cache. Untuk final verification, pakai jalur tepercaya. Cache hit bicara soal speed, bukan soal aman atau tidaknya isi cache.

### Apakah median CI di bawah satu menit berarti kapasitasnya sudah beres?
Belum. Median cuma angka tengah. Antrean panjang atau retry karena test flaky tetap bisa bikin pengalaman tim lambat.

Gue juga bakal pantau tail latency dan cek apakah test-nya mencakup risiko yang mau kita cegah. Kalau dua hal itu sudah kebaca, baru masuk akal menaikkan batas agent.
