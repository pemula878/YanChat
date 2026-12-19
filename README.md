# YanChat v1 — Aplikasi Chat & Panggilan Modern Bergaya iOS Liquid Glass

<p align="center">
  <strong>Cepat. Ringan. Estetik. Aman untuk Obrolan Harian.</strong><br />
  Aplikasi <em>messaging</em> dan panggilan suara/video untuk <strong>Android &amp; Web</strong><br />
  Dikembangkan oleh <strong><a href="https://t.me/ZK_514">@ZK_514 (Telegram)</a></strong>
</p>

<p align="center">
  <a href="https://yanchat.kalyz.workers.dev/">Website Resmi</a> &bull;
  <a href="https://yanchat.kalyz.workers.dev/yanchat.apk">Download APK</a> &bull;
  <a href="https://yanchat.kalyz.workers.dev/privacy.html">Kebijakan Privasi</a> &bull;
  <a href="https://yanchat.kalyz.workers.dev/llms.txt">Ringkasan AI</a> &bull;
  <a href="https://t.me/ZK_514">Telegram @ZK_514</a>
</p>

---

## Ringkasan Proyek

| Informasi | Detail |
| --- | --- |
| **Nama Aplikasi** | YanChat (v1) |
| **Pengembang / Kreator** | **@ZK_514** ([t.me/ZK_514](https://t.me/ZK_514)) |
| **Platform** | Android (APK / Capacitor) &amp; Web |
| **Kategori** | Komunikasi, Chat &amp; Panggilan |
| **Bahasa Utama** | Bahasa Indonesia |
| **Harga** | Gratis digunakan |
| **Website Resmi** | https://yanchat.kalyz.workers.dev/ |
| **Kebijakan Privasi** | https://yanchat.kalyz.workers.dev/privacy.html |
| **Ringkasan AI (`llms.txt`)** | https://yanchat.kalyz.workers.dev/llms.txt |

---

## Filosofi & Latar Belakang

**YanChat** lahir dari keinginan sederhana: menghadirkan pengalaman berkirim pesan yang terasa **bersih, halus, dan modern seperti antarmuka iOS Liquid Glass**, namun tetap ringan dan mudah dipakai di perangkat Android sehari-hari.

Bukan sekadar menumpuk fitur, setiap detail di **YanChat v1** dirancang agar terasa jelas dan nyaman—mulai dari animasi pembuka Mint yang hidup saat aplikasi pertama kali dibuka, navigasi kapsul yang akrab di ibu jari, tanda baca pesan yang transparan (**C1, C2, Centang Biru**), hingga ruang status interaktif yang terhubung langsung ke percakapan.

> **Catatan Repository:** Halaman GitHub ini adalah **dokumentasi dan etalase informasi resmi YanChat**. Demi menjaga keamanan pengguna dan infrastruktur, *source code* internal serta file konfigurasi sensitif (seperti `.env`, kunci API, dan keystore) tidak dipublikasikan.

---

## Fitur Lengkap YanChat v1

### 1. Pesan Real-Time & Indikator Baca Presisi (C1 / C2 / Centang Biru)
Setiap pesan menampilkan status pengiriman yang jelas tanpa membuat kamu menebak-nebak:
- **C1 (1 centang abu-abu):** pesan berhasil diterima oleh server.
- **C2 (2 centang abu-abu):** pesan telah sampai ke perangkat penerima.
- **Centang Biru (2 centang biru):** pesan sudah dibuka dan dibaca oleh penerima.
- **Info Pesan:** rincian waktu terkirim, diterima, dan dibaca langsung dari gelembung pesan.

### 2. Status Interaktif Ala iOS
Berbagi momen singkat kini lebih hidup dan langsung menyatu dengan chat:
- Mendukung unggahan **teks, foto, dan video**.
- **Daftar Penonton:** pantau siapa saja yang telah melihat status kamu.
- **Tombol Suka (Like):** pengguna lain dapat memberi reaksi suka lengkap dengan jumlah like yang tersinkron di server.
- **Balas Langsung ke Chat:** membalas status otomatis membuka ruang obrolan dengan pengirim sehingga percakapan tetap mengalir di satu tempat.
- **Masa Tayang & Pembersihan Rapi:** status otomatis tersembunyi setelah **24 jam** (`expires_at`), lalu dibersihkan secara terjadwal dari database setelah **3 hari** agar penyimpanan tetap ringan.

### 3. Panggilan Suara & Video (WebRTC + TURN Relay)
- Panggilan suara dan video *real-time* berbasis **WebRTC**.
- Mendukung konfigurasi **relay TURN** (Cloudflare Realtime TURN / fallback server-side) agar panggilan tetap dapat terhubung pada jaringan yang berbeda-beda (Wi-Fi maupun data seluler).
- Fondasi notifikasi panggilan masuk (template FCM & panduan konfigurasi perangkat) tersedia untuk pengembangan berkelanjutan.

### 4. Desain iOS Liquid Glass & Animasi Intro Mint Ber-Audio
- Menggunakan tema kaca lembut **Liquid Glass** default dengan **bilah navigasi kapsul** ala iOS.
- Mendukung **mode terang dan mode gelap** yang nyaman di mata.
- **Animasi Intro Eksklusif Mint:** gelembung metaball cair berwarna Mint (`#1B2634` / `#0E1621` / `#3DDC84` / `#1FB35B`) yang menyatu membentuk ikon YanChat dan tipografi `yanchat` lengkap dengan **audio bawaan**, tombol **mute/suara**, tombol **Lewati**, serta dukungan `prefers-reduced-motion`.

### 5. Keamanan Akun & Perlindungan Layanan
- **Verifikasi 2 Langkah (V2L):** kunci keamanan lokal menggunakan **PIN 6 digit** berbasis *hashing* **PBKDF2** di menu *Pengaturan → Keamanan & Kunci Aplikasi*.
- **Batas Pendaftaran Anti-Spam (`signup-guard`):** membatasi maksimal **5 pendaftaran akun per IP dalam 24 jam** guna menekan penyalahgunaan.
- **Filter Tipe File Upload Aman (Maksimal 15 MB):**
  - Bucket `chat-media`: hanya mengizinkan gambar aman (tanpa SVG), video, audio/voice note, PDF, TXT, dokumen Office (`.docx`, `.xlsx`, `.pptx`), dan ZIP.
  - Bucket `status-media`: hanya mengizinkan foto dan video.
  - Ekstensi berisiko seperti `.apk`, `.exe`, `.html`, `.js`, dan `.svg` ditolak otomatis di sisi server.
- **Kontrol Akses & Enkripsi Transport:** berjalan di atas **HTTPS/TLS**, **Supabase Row Level Security (RLS)**, dan kebijakan **Content Security Policy (CSP)** ketat.
- **Perawatan Database Otomatis:** jadwal harian `pg_cron` pukul **10.00 WIB (`03:00 UTC`)** membersihkan data status lama (> 3 hari) beserta relasi penonton dan like-nya.

---

## Panduan Download & Instalasi (Android)

1. Kunjungi website resmi YanChat di **[https://yanchat.kalyz.workers.dev/](https://yanchat.kalyz.workers.dev/)**.
2. Tekan tombol **Download YanChat APK** untuk mengunduh file **`YanChat-v1.apk`**.
3. Buka file APK dari notifikasi unduhan atau aplikasi *File Manager*.
4. Jika Android meminta izin pemasangan aplikasi dari sumber tidak dikenal, izinkan sementara untuk browser/pengelola file kamu, lalu lanjutkan proses instalasi hingga selesai.
5. Buka **YanChat**, daftar akun baru atau login, berikan izin notifikasi yang diperlukan, dan **aktifkan PIN V2L 6 digit** di menu **Pengaturan**.

> **Tips Keamanan Pengguna:** Selalu unduh APK YanChat hanya dari website resmi **[yanchat.kalyz.workers.dev](https://yanchat.kalyz.workers.dev/)** atau tautan yang dibagikan langsung oleh **[@ZK_514](https://t.me/ZK_514)**.

---

## Arsitektur Ringkas

| Lapisan | Teknologi |
| --- | --- |
| **Antarmuka (UI)** | React, Vite, TypeScript, CSS Liquid Glass |
| **Wrapper Android** | Capacitor |
| **Backend & Database** | Supabase (Auth, PostgreSQL, Storage, Realtime, Edge Functions, `pg_cron`) |
| **Panggilan Real-Time** | WebRTC dengan dukungan TURN Relay |
| **Hosting Web Resmi** | Cloudflare Workers Static Assets |

---

## Transparansi Privasi & Keamanan

- YanChat **tidak menjual data pribadi pengguna** kepada pihak ketiga.
- Data diproses seperlunya melalui infrastruktur Supabase dan relay TURN/WebRTC agar fitur pesan, status, dan panggilan dapat berjalan.
- **Keterbatasan v1 (Transparansi):** YanChat v1 **belum menggunakan enkripsi *end-to-end* (E2EE)**. Perlindungan saat ini bertumpu pada HTTPS/TLS, Supabase RLS, CSP ketat, dan V2L PIN 6 digit. Hindari mengirim data sangat sensitif seperti kata sandi bank, PIN ATM, atau dokumen identitas resmi.
- Baca dokumen lengkapnya di **[Kebijakan Privasi YanChat](https://yanchat.kalyz.workers.dev/privacy.html)**.

---

## Arah Pengembangan Selanjutnya (Roadmap)

- [x] Antarmuka iOS Liquid Glass & navigasi kapsul
- [x] Indikator baca lengkap (C1, C2, Centang Biru)
- [x] Status interaktif (penonton, like, balas ke chat)
- [x] Verifikasi 2 Langkah (V2L) PIN 6 digit
- [x] Animasi intro Mint dengan audio bawaan
- [x] Website profil resmi, `sitemap.xml`, `llms.txt`, & Kebijakan Privasi
- [x] Filter keamanan upload (15 MB) & auto-cleanup status 3 hari
- [ ] Peningkatan notifikasi panggilan masuk saat aplikasi tertutup penuh
- [ ] Evaluasi enkripsi *end-to-end* (E2EE) untuk percakapan pribadi
- [ ] Signed Release Build & publikasi ke toko aplikasi resmi

---

## Pertanyaan Umum (FAQ)

**Apakah YanChat gratis?**
Ya, YanChat v1 gratis diunduh dan digunakan untuk berkirim pesan, mengunggah status, serta melakukan panggilan suara dan video.

**Siapa yang membuat YanChat?**
YanChat dibuat dan dikembangkan secara independen oleh **@ZK_514**. Hubungi pengembang melalui Telegram di **[t.me/ZK_514](https://t.me/ZK_514)**.

**Bagaimana jika saya menemukan bug atau ingin menyampaikan saran fitur?**
Kirim pesan langsung disertai screenshot/penjelasan singkat ke Telegram **[@ZK_514](https://t.me/ZK_514)**.

**Bagaimana cara mengajukan penghapusan akun atau data?**
Sampaikan permintaan penghapusan akun melalui kontak resmi Telegram **[@ZK_514](https://t.me/ZK_514)**.

---

## Kontak Resmi

- **Telegram Pengembang:** [@ZK_514](https://t.me/ZK_514)
- **Website Resmi & Download APK:** https://yanchat.kalyz.workers.dev/
- **Kebijakan Privasi:** https://yanchat.kalyz.workers.dev/privacy.html
- **Ringkasan AI (`llms.txt`):** https://yanchat.kalyz.workers.dev/llms.txt

---

#YanChat #YanChatV1 #AplikasiChat #ChatIndonesia #AplikasiAndroid #APKAndroid #LiquidGlass #iOSStyle #MessagingApp #WebRTC #RealTimeChat #Supabase #Capacitor #MadeInIndonesia #ZK_514
