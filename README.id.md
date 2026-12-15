# Babelii Commerce

[English](README.md) · **Bahasa Indonesia**

Hubungkan Hermes Agent Anda ke **Babelii** (Diofis Enterprise, PT Data Infra Ekselen), sebuah **platform perdagangan** Indonesia: pulsa, voucher data, paket data, token PLN, pembayaran tagihan, isi saldo dompet digital (DANA, GoPay, OVO, ShopeePay), voucher gim, serta barang fisik, makanan, voucher hotspot dan jasa dari vendor lain. Semua itu tercakup dalam paket ini.

Paket ini merupakan **bundel Agent Plugins v1 portabel**: satu konektor MCP jarak jauh dan dua skill (alur pembelian serta skill untuk akun yang sudah masuk). Tidak ada kode agen lokal maupun biner yang disertakan.

## Instalasi

```
hermes plugins install diofis-enterprise/babelii-hermes --enable
```

Paket portabel dipasang dalam keadaan **nonaktif**; opsi `--enable` mengaktifkannya (atau jalankan `hermes plugins enable babelii-diofis` setelahnya). Untuk mengunci versi tertentu, gunakan SHA commit lengkap 40 karakter dengan `--ref <sha>`.

Kunci plugin: `babelii-diofis`. Terdaftar di Hermes Plugin Catalog (tingkat komunitas): [Babelii Commerce di Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/babelii-diofis). Pada versi Hermes yang sudah memuatnya dalam katalog, instal berdasarkan nama dengan `hermes plugins install babelii-diofis --enable`; jika Hermes menyatakan nama tersebut tidak ada dalam katalog, perbarui Hermes atau gunakan bentuk instalasi melalui repository di atas.

Panduan di situs Babelii: [babelii.diofis.net/en/ai/hermes](https://babelii.diofis.net/en/ai/hermes).

## Cara kerja

- `mcp.json` mengarah ke MCP perdagangan publik Babelii, `https://babelii.diofis.net/mcp/commerce/` (Streamable HTTP, tanpa masuk akun). Kunci server adalah `babelii-diofis`, sehingga Hermes menamai alatnya `mcp__babelii_diofis__<tool>`.
- Skill `babelii-commerce` yang disertakan memandu agen untuk mencari produk, menanyakan hanya informasi yang belum tersedia, menjalankan `prepare_purchase`, menampilkan satu ringkasan, menunggu konfirmasi pembeli, menjalankan `execute_purchase`, lalu memberikan tautan pembayaran. Skill ini juga mencakup Marketplace (`search_marketplace`: cara membaca `order_via` setiap listing, kapan menggunakan `search_products` dan kapan hanya menggunakan `buy_url` listing, serta bahwa `buy_requests` adalah permintaan barang yang dicari pembeli, bukan barang yang dijual), cara membaca `needs_inquiry` / `open_denom` / `sold_out`, serta kebijakan transaksi (masa berlaku penawaran, pembaruan, batas transaksi, dan bahwa penolakan karena batas bersifat final) yang juga dinyatakan dalam blok `policy` setiap hasil `prepare_purchase`.
- Hingga v0.3.1, skill ini bernama `babelii-ppob`; sekarang namanya `babelii-commerce` karena satu skill mencakup semua yang dijual Babelii. Tidak ada fungsi yang dihapus.
- **Metode pembayaran.** Metode bawaan (tautan pembayaran, dengan QRIS sebagai pilihan pertama) berlaku kecuali pembeli meminta metode lain. `prepare_purchase` mengembalikan metode bawaan dan pilihannya; apabila pembeli sudah menentukan cara pembayaran, agen menggunakannya, jika belum, ringkasan memberi tahu bahwa metode tersebut dapat diubah.
- Pesanan tanpa masuk akun dibayar oleh pembeli melalui tautan pembayaran yang dikembalikan; pemenuhan pesanan dimulai setelah pembayaran selesai. Data kartu maupun kata sandi tidak pernah melewati agen.
- Pembeli dengan akun Babelii dapat mengarahkan server yang sama ke `https://babelii.diofis.net/mcp/account/` (masuk dengan OAuth sekali): lihat **Dengan akun Babelii** di bawah. Paket itu sendiri tidak memasukkan siapa pun ke akun dan pada awalnya memakai endpoint tanpa masuk akun. Ini keterbatasan format plugin portabel, bukan pilihan: entri `mcp.json` portabel hanya dapat memuat `type`, `url`, dan `headers`, URL dipakai apa adanya (tanpa placeholder atau parameter), dan OAuth hanya diaktifkan oleh `auth: oauth` di `config.yaml` milik Anda. Karena itu, alamat akun tidak dapat disertakan atau dipilih dari dalam paket; perintah satu baris di bawah merupakan seluruh langkah yang diperlukan.

## Dengan akun Babelii

Endpoint akun menyediakan alat yang sama di balik proses masuk akun, sehingga menggunakan **kunci server yang sama** (`babelii-diofis`) dengan alamat berbeda: tidak ada hal lain yang berubah, dan hanya ada satu server Babelii di Hermes Anda. Setelah masuk akun, pesanan memakai harga akun tersebut dan saldo sebagai metode pembayaran pertama (tautan pembayaran dipakai ketika saldo tidak mencukupi atau pembeli memintanya), dalam batas yang pelanggan tetapkan di halaman persetujuan; alat akun juga menjadi tersedia.

```
hermes mcp add babelii-diofis --url https://babelii.diofis.net/mcp/account/ --auth oauth
```

Hermes membuka proses masuk Babelii sekali dan menyimpan tokennya sendiri; paket ini tidak menyimpan kredensial. Entri dengan nama sama dalam `config.yaml` menggantikan entri paket, jadi tambahkan `trust: untrusted` jika ingin Hermes tetap meminta persetujuan sebelum menjalankan alat yang dapat melakukan perubahan:

```yaml
mcp_servers:
  babelii-diofis:
    url: https://babelii.diofis.net/mcp/account/
    auth: oauth
    trust: untrusted
```

- **Bayar dari saldo atau dengan metode lain.** Saldo digunakan terlebih dahulu dan ringkasan sebelum konfirmasi menyatakan cara pembayaran pesanan tersebut, sehingga satu konfirmasi cukup: jika saldo tidak mencukupi, ringkasan menyatakan bahwa tautan pembayaran akan digunakan. Jika pembeli meminta cara lain (QRIS atau tautan pembayaran), agen meneruskan `pay_with=gateway`. Pesanan melalui tautan menunggu pembayaran dan tidak dipenuhi sebelum tautan dibayar.
- **Alat akun** (hanya baca): `account_overview`, `account_balance_history`, `account_topups`, `account_schedules`, `account_schedule_runs`, dan `account_notifications`. Alat ini hanya ditampilkan apabila akses akun diberikan saat masuk (`account:read`, yang ditampilkan pada halaman persetujuan, atau pilihan *Account data* pada token pribadi); koneksi yang dibuat sebelum cakupan izin tersebut tersedia perlu masuk ulang. `purchase_history` dan `search_knowledge` juga tersedia di endpoint akun.

### Pada server tanpa browser (VPS, home lab)

Pilih salah satu dari dua cara berikut:

**A. OAuth, dengan waktu tunggu lebih panjang.** Secara bawaan, `hermes mcp add` hanya menunggu 30 detik untuk proses masuk, tidak cukup untuk membuka tautan, masuk dan menyetujui. Tetapkan waktu tunggu lebih panjang pada entri server, lalu masuk secara terpisah:

```yaml
mcp_servers:
  babelii-diofis:
    url: https://babelii.diofis.net/mcp/account/
    auth: oauth
    trust: untrusted
    connect_timeout: 300
```

```
hermes mcp login babelii-diofis
```

Buka alamat yang ditampilkan di browser mana pun (tidak harus di server), masuk dan berikan persetujuan. Browser kemudian gagal membuka `http://127.0.0.1:<port>/callback?...` karena alamat tersebut mengarah ke komputer Anda sendiri: salin seluruh alamat dari bilah alamat browser dan tempelkan pada prompt Hermes ("Or paste the redirect URL here"). Setelah itu, `hermes mcp test babelii-diofis` seharusnya menampilkan alat akun.

**B. Token pribadi, tanpa alur masuk akun.** Di akun Babelii, buka **AI agent tokens**, buat token, pilih apa yang diizinkan (pesanan menggunakan saldo serta, pada *Account data*, apakah token dapat membaca saldo dan riwayat), lalu tetapkan batasnya. Token hanya ditampilkan sekali. Simpan di `.env` Hermes dan rujuk dari entri server:

```
BABELII_TOKEN=<the token>
```

```yaml
mcp_servers:
  babelii-diofis:
    url: https://babelii.diofis.net/mcp/account/
    headers:
      Authorization: Bearer ${BABELII_TOKEN}
    trust: untrusted
```

Alat yang ditampilkan mengikuti izin token: token tanpa *Account data* tidak menampilkan alat `account_*`. Cabut token kapan saja dari halaman yang sama.

- **Isi saldo.** Dengan endpoint akun, agen juga dapat melakukan isi saldo: `execute_topup` membuat tautan pembayaran untuk jumlah yang disetujui pembeli (minimum Rp10.000, maksimum Rp1.000.000 per permintaan, hingga 3 permintaan belum dibayar pada saat yang sama). Tidak ada saldo yang didebit, dan saldo bertambah hanya setelah tautan dibayar. Diperlukan izin melakukan pesanan, serta `confirmed=true` setelah pembeli menyetujui jumlahnya. Babelii tidak memberi tahu agen ketika tautan dibayar (tidak ada cara untuk memanggil Hermes yang tidak mempunyai alamat publik), jadi mintalah agen memeriksa (`account_topups`), atau terima tawarannya untuk menjalankan pemeriksaan terjadwal hanya baca yang berhenti pada status `paid`, `expired`, atau `cancelled`.
- **Pelanggan Anda.** Jika akun menyimpan daftar pelanggan (pemilik nomor yang Anda layani), agen dapat mencari atau menghitungnya (`account_customers`, nomor telepon disamarkan) dan mencatat pesanan untuk pelanggan yang Anda sebutkan. Pencarian membutuhkan izin *Account data*; memilih pelanggan untuk pesanan juga membutuhkan izin melakukan pesanan.
- **Pembelian berulang.** Babelii sendiri menjalankan pembelian terjadwal (harga dihitung ulang setiap eksekusi, batas harga opsional, dan berhenti otomatis setelah kegagalan berulang). Pelanggan membuat jadwal di akun mereka melalui `/scheduled-purchases/create`; agen dapat membacanya (`account_schedules`, `account_schedule_runs`) tetapi tidak membuatnya, serta tidak menirunya menggunakan penjadwal Hermes.
- Izin melakukan pesanan dan membaca akun diberikan secara terpisah: halaman persetujuan juga mengatur batas per pesanan, per hari, dan per jam. Pelanggan dapat mencabut koneksi kapan saja dari halaman AI agent tokens pada akun mereka.

## Kepercayaan

`plugin.json` menyatakan server sebagai **`trust: untrusted`**. Di Hermes, ini berarti setiap panggilan alat yang dapat melakukan perubahan (alat tanpa anotasi `readOnlyHint: true`: `prepare_purchase`, `inquire_purchase`, `execute_purchase`, `renew_purchase`) meminta persetujuan sebelum dijalankan, dan panggilan semacam itu ditolak dalam eksekusi tanpa pengawasan (cron). Entri server dengan nama sama dalam `config.yaml` Anda menggantikan deklarasi ini, sehingga Anda dapat memilih tingkat kepercayaan berbeda secara sadar.

## Pengungkapan informasi (yang perlu diketahui pengguna)

- **Jaringan:** setiap panggilan alat, pada kedua endpoint, dikirim ke `babelii.diofis.net` dan tidak ke tempat lain (proses masuk OAuth juga dilayani dari sana). Nomor tujuan atau pengenal akun serta nama pembeli yang Anda berikan dikirim ke sana untuk melakukan pesanan. Dengan koneksi akun, nama pelanggan dan nomor telepon yang disamarkan dari akun Anda dapat dikembalikan kepada agen. Tautan pembayaran yang diterima pembeli dibuka di browser pembeli sendiri; plugin tidak pernah menghubungi penyedia pembayaran.
- **Pergerakan dana:** `prepare_purchase` tidak membuat pesanan; `execute_purchase` membuat pesanan nyata. Tanpa masuk akun, pesanan dapat dibayar melalui tautan; setelah masuk akun, pesanan dibayar dari saldo jika mencukupi, dan jika tidak (atau jika pembeli meminta), dapat dibayar melalui tautan. Ringkasan sebelum konfirmasi menyebutkan metode yang dipakai. Harga berasal dari katalog langsung. Pesanan agen dibatasi (saat ini Rp25.000 per pesanan dan 3 per jam per identitas; `discover_babelii` mengembalikan batas terkini).
- **Dampak lokal:** plugin tidak menjalankan perintah shell, tidak memulai proses latar belakang, tidak membaca file di luar foldernya sendiri, tidak menyimpan kredensial, dan tidak mengirim telemetri. (Pada proses masuk akun opsional, token OAuth disimpan oleh Hermes, bukan paket ini.)
- **Alat jarak jauh:** alat MCP dilayani server jarak jauh saat dijalankan, sehingga **tidak** tercakup dalam commit paket yang dikunci. Paket hanya mengunci konfigurasi dan skill.
- **Data:** lihat [kebijakan privasi](https://babelii.diofis.net/en/privacy-policy) dan [ketentuan layanan](https://babelii.diofis.net/en/terms-of-service).
- **Dukungan:** agen dapat membuka dan mengikuti tiket dukungan dari koneksi yang sama (`contact_support`, `ticket_status`; tanpa konektor kedua). Artikel bantuan dan pencarian pesanan melalui tautan pelacakan tersedia pada MCP dukungan Babelii yang terpisah (`https://babelii.diofis.net/mcp/support/`); pengguna juga dapat memakai [halaman kontak](https://babelii.diofis.net/contact).

## Legal

Pembuat dan pengelola plugin: **Data Infra Ekselen**, merek **Diofis Enterprise**, unit produk **Babelii**. Berlisensi MIT (lihat `LICENSE`).
