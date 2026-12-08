# HR progress log

Log berjalan untuk modul HR & payroll: apa yang setiap batch ubah, cara
mengujinya di staging, dan keputusan yang masih terbuka. Terbaharu di atas.
Setiap kenyataan: `[D]` diperhatikan dalam kod atau DB, `[A]` andaian.

---

## Batch 76 — 8 Disember 2026 — pastikan pangkalan data staging tidak tidur

**Tiada migrasi.**

- `[D]` Supabase (pelan percuma) dijeda lagi selepas seminggu tanpa aktiviti; API staging gagal
  bermula. Pemilik menyambung semula projek.
- `[D]` Aliran kerja baharu `keep-staging-awake.yml`: setiap 3 hari (02:17 UTC) satu pertanyaan
  baca-sahaja (`SELECT count(*) FROM _prisma_migrations` dalam transaksi READ ONLY). Jika gagal,
  ia membuka (atau mengulas) satu isu GitHub "Staging keep-awake failed".
- `[D]` Ujian: larian pertama gagal kerana pangkalan data baru bermula (14:49:58 UTC) dan isu #3
  dibuka seperti dirancang; larian kedua lulus (172 migrasi). Isu #3 ditutup.
- `[D]` Semakan kesihatan staging: pangkalan data, peranan aplikasi, 172/172 migrasi, data masih
  ada, API /health 200 (build `8aae709`), laman web 200.
- `[A]` Supabase mengira pertanyaan pangkalan data sebagai aktiviti; sahkan selepas 7 hari pertama.

---

## Batch 75 — 5 November 2026 — lima pembaikan dari panduan Payroll A–Z; semakan lokum

**Tiada migrasi.**

- `[D]` Isu 4: wizard *Pay rules* "Approved by" kini dari peraturan sebenar (`approvedByLabel`):
  pengecualian pemilik disebut; klinik satu pelulus: "The owner alone (nobody else can approve yet)".
- `[D]` Isu 5: senarai semak Approve "EPF and income tax numbers" berkata "Missing, acknowledged: …"
  bila nombor yang tiada sudah diakui, bukan "Everyone's numbers are on file".
- `[D]` Isu 8: baris amaran "The month is over" (tidak menyekat) dan ayat dalam dialog Approve bila
  bulan belum tamat (tarikh klinik).
- `[D]` Isu 11: butang *Record the transfer* (dan *Regenerate*) hilang sebaik rekod berjaya, sebelum
  status dimuat semula.
- `[D]` Isu 12: "Loading…" (bukan "Not on the employee list", "No approved month on record",
  "No … payroll to compare with", "Rules in force: loading") semasa data dimuatkan.
- `[D]` Ujian: `approvedByLabel.test.ts`, `loadingNames.test.tsx`, tambahan dalam
  `recordLabels.test.ts` dan `paymentPanel.test.tsx`. HR web: 63 fail, 409 ujian lulus.
- `[D]` Lokum: dua laluan wujud. (A) "Locum hours" (`LOCUM_FEE`) dalam gaji untuk doktor PEKERJA,
  jam melebihi minggu biasa dari roster/kehadiran (`weekly-pay.ts`); ujian integrasi
  `weekly-pay` dan `roster-publish-locums` lulus (6/6). (B) *Locum sessions* untuk KONTRAKTOR,
  dibayar oleh Finance, tidak boleh masuk gaji (kekangan DB) — tetapi tiada API atau skrin untuk
  menetapkan `engagement = CONTRACTOR`, jadi (B) belum boleh dicapai.
- `[D]` `LOCUM_FEE` dalam katalog: PCB ya; KWSP, PERKESO, SIP, HRD tidak. `[A]` Untuk pekerja,
  sama ada bayaran ini "gaji" bagi KWSP/PERKESO perlu disahkan juruaudit.
- `[D]` Semakan baca-sahaja staging `hijraa-locum-start-dates`: LOCUM_FEE Jan–Sep dan senarai staf
  bermula 1 Jan 2026 (nama dalam log; log dipadam selepas dibaca).

---

## Batch 74 — 3 November 2026 — panduan "Payroll A–Z" (BM dan EN) dengan tangkapan skrin sebenar

**Tiada migrasi.**

- `[D]` Skrip jalan-lalu `e2e/payroll-a-z.uat.ts` (bukan sebahagian CI; hanya `*.uat.ts`
  melalui `playwright.uat.config.ts`): klinik demo kosong → wizard 8 langkah → 2 staf + lokum
  ikut jam (tidak disimpan) → syif dan roster November → QR clock-in dari telefon (kamera
  disimulasikan dengan gambar kod kiosk semasa), lewat, pembetulan, OT diluluskan → cuti
  tahunan dan tanpa gaji → tuntutan perbatuan dan resit → gaji Oktober dan November,
  slip gaji, senarai bayaran CSV, pemindahan direkod, pembantu caruman (KWSP, PERKESO,
  LHDN, HRD) → Borang EA. Satu tangkapan setiap langkah; langkah yang gagal direkod dan
  jalan diteruskan. Nama demo dan nombor rekaan sahaja.
- `[D]` Larian penuh tempatan (klinik "Klinik Panduan L8"): 78 daripada 78 langkah lulus.
- `[D]` **Pepijat dibaiki:** HR tidak dapat merekod clock-in untuk hari tanpa punch
  (Attendance → Fix → Record the clock-in): simpan meminta "Why" tetapi borang itu tiada kotak
  Why. Kini sebab hanya diminta bila punch sedia ada diubah. Ujian `recordPunch.test.tsx`
  (gagal sebelum pembaikan, lulus selepas).
- `[D]` **Perkataan dibaiki:** laci semakan cuti tertulis "Annual leave leave".
- `[D]` Help dalam aplikasi: panduan baharu `payroll` (`/admin/hr/help/payroll`), pautan
  "Payroll A–Z" di Help HR, dan butang **Help** pada halaman Payroll terus ke panduan itu.
  Markdown Help kini menunjukkan gambar (`![…](img/…)`) dan tajuk `###`.
- `[D]` `scripts/guide-pdf.mjs` membuat PDF panduan dengan Chromium.
- `[D]` Aliran kerja sekali guna `guide-screenshots.yml`: buat "Klinik Panduan" di staging
  (seperti konsol platform), tunggu staging pada komit ini, jalankan skrip, simpan gambar
  sebagai artifak 3 hari. Kata laluan dibuat dalam runner, tidak dicetak; kata laluan pemilik
  dikembalikan disulitkan kepada kunci awam yang diberi.
- `[D]` **Larian staging** (run 41602416705, komit `0487ae8`): "Klinik Panduan" dibuat, 76/78
  langkah lulus. Dua gambar grid gaji diambil sebelum angka sampai (pelayan perlahan); diambil
  semula dalam mod *retake* (run selepas `4bd0a25`: kata laluan pemilik baharu untuk tenant demo
  itu sahaja, tiga skrin baca-sahaja). Gambar disalin ke cabang `guide-shots` kerana stor artifak
  tidak boleh dicapai dari sesi ini.
- `[D]` Panduan akhir: `docs/guides/payroll-a-z-en.md` / `-bm.md`, 78 gambar WebP
  (`docs/guides/img/payroll-a-z/`, 4.4 MB), PDF 42 halaman setiap satu. 13 perkara dalam
  "Issues found"; dua dibaiki dalam batch ini.
- `[D]` Ditemui di staging: butang *Record the transfer* masih ditawarkan untuk tarikh yang sudah
  direkod; teks "tiada" semasa memuatkan dibaca seperti fakta (Attendance, halaman bulan pekerja).
- `[A]` PCB RM 0.00 untuk doktor RM 9,000 yang mula Oktober adalah betul mengikut kaedah
  berkomputer HASiL (P = RM 15,030 selepas pelepasan; kerja dalam `breakdown.workings.pcb`).

---

## Batch 73 — 3 November 2026 — "Standard leave" untuk staf Hijraa (arahan pemilik)

**Tiada migrasi.**

- `[D]` Semakan staging *hijraa-leave-policy* (hanya tenant yang memegang cawangan
  Hijraa): 28 orang tanpa polisi cuti, semuanya di KLINIK HIJRAA BANGI, diletakkan pada
  "Standard leave" (dibuat daripada jenis cuti tenant; tenant itu hanya ada "Standard —
  permanent staff" dengan 0 orang). Tiada perkara lain diubah.
- `[D]` Senarai untuk HR (nama, tarikh mula, tahun khidmat, cuti tahunan) diberi dalam
  sembang sahaja, tidak disimpan dalam repo. Log larian GitHub mengandungi nama.
- `[D]` 19 daripada 28 bermula 1 Jan 2026 dalam rekod, jadi 0 tahun khidmat dan 8 hari.

## Batch 72 — 3 November 2026 — semakan semula UAT #2: tutup HR

**Tiada migrasi.**

- `[D]` **Polisi cuti** (78): medan *Leave policy* dalam *Edit employment*. Profil kini
  menunjukkan angka yang sama dengan halaman Leave dan My Kuwick ("8 days a year ·
  1.5 this year · Standard leave"). Semakan staging baharu *staff-defaults* memberi
  polisi cuti dan nombor pekerja kepada staf sedia ada yang tiada (dry run dahulu;
  tenant cawangan Hijraa tidak disentuh). Dijalankan di staging 3 Nov: Klinik Demo Baru 1,
  Klinik Demo Baru 2 1 (+ nombor E001), Kuwick UAT Staging 1; Klinik Contoh (UAT) 28 dibiarkan.
- `[D]` **Cuti bersalin / paterniti** (79): bersalin untuk wanita sahaja, paterniti untuk
  lelaki sahaja (jantina tidak direkod: kedua-duanya ditunjuk).
- `[D]` **Pembundaran** (80): tetapan klinik `hr.leaveEntitlements` — setengah hari
  (lalai) atau hari penuh; cuti ihsan diberi penuh, tidak pro-rata (lalai). Sama juga
  untuk bayaran cuti semasa berhenti.
- `[D]` **Review: bandingan bulan** (81): Oktober | November | Perubahan bagi kasar,
  potongan, bersih, kos; satu baris sebab bagi setiap orang ("Joined 15 Oct, part
  month in October").
- `[D]` **Amaran no. KWSP / cukai** (82): kini amaran sebenar payroll
  (`FILING_NUMBER_MISSING`), jadi muncul dalam Review *Needs action*, panel kanan dan
  senarai semak Approve. Tidak menyekat.
- `[D]` Persekitaran ujian tempatan dibina semula (mesin baharu). Ujian pelayar
  `canvas-viewport` (kad invois 167 px berbanding had 160 px) gagal pada master tanpa
  perubahan ini juga — `[A]` fon mesin baharu, bukan HR.

## Batch 71 — 1 November 2026 — UAT klinik baharu #2 (B, C, D)

**Tiada migrasi.**

- `[D]` **Cuti ganti** (63): cuti pada hari rehat mingguan (Ahad; Jumaat di Kedah,
  Kelantan, Terengganu) membawa cuti ganti pada hari bekerja seterusnya yang bukan
  cuti, bertanda *check*. Selangor 2026: 2 Feb, 23 Mac, 2 Jun, 9 Nov (diuji).
- `[D]` **Polisi cuti lalai** (73): pekerja baharu diletakkan pada polisi aktif pertama
  klinik; jika tiada, Kuwick membuat "Standard leave" daripada jenis cuti klinik
  (tahunan 8 hari, pro-rata tahun mula, minimum Akta naik mengikut tempoh khidmat).
- `[D]` **Cuti tidak diambil semasa berhenti** (74): lalai sudah "Paid out" di pelayan;
  kad Settings tersalah tulis "Not paid out" bila klinik belum ada polisi. Dibetulkan.
- `[D]` Item standard **Rest day / public holiday pay** (59), dilayan seperti Overtime.
- `[D]` **Nombor pekerja** (70): E001, E002… dengan awalan sebagai tetapan klinik
  (Pay rules → Defaults for new staff); diisi dalam Add employee, boleh diubah.
- `[D]` Sebelum Approve (77): baris kuning bagi pekerja tanpa no. KWSP atau no. cukai.
- `[D]` C: My Kuwick pemilik tanpa rekod HR tiada cuti (53); "No login" (71);
  kategori cukai dari kategori MTD yang berkuat kuasa (72).
- `[D]` D: label HRD kadar dahulu (55); "Add default items" (61); *Optional items*
  selepas item lalai, satu baris setiap satu (58); nama item gelap, seluruh baris
  boleh diklik, ikon kunci diganti "Built in" dengan penerangan (62); lencana
  *Unchecked* dibuang (60); kod dalaman disembunyikan (66); cuti umum: Ordinary/Festive
  diterangkan, satu butang **Remove** (67); mesej "Kuwick is waking up" (56).

## Batch 70 — 1 November 2026 — UAT klinik baharu #2 (A): aliran wizard

**Tiada migrasi.**

- `[D]` My Kuwick: "Back to Kuwick admin" dan menu profil (52).
- `[D]` Halaman yang dibuka dari wizard mengekalkan 8 langkah di kiri (69).
- `[D]` "Add default items" dalam langkah 4; "Add your first employee" dalam langkah 7 (57/68).
- `[D]` "Edit the calendar" membuka Public holidays (65); negeri diingati (64).
- `[D]` Langkah 1: alamat, telefon, pegawai tandatangan EA (54).
- `[D]` "Run your first payroll →" (75); "Run <bulan> payroll →" pada amaran (76).

## Batch 69 — 31 Oktober 2026 — staging terhenti (tiada perubahan kod aplikasi)

**Tiada migrasi.**

- `[D]` Tugasan baharu *health* dalam aliran kerja *Staging checks* (baca sahaja,
  `apps/api/prisma/staging-health.ts`): pangkalan data, peranan `kuwick_app`,
  migrasi, kiraan data, log masuk Klinik Demo Baru 2, API dan laman web.
- `[D]` Larian 31 Okt 05:37 UTC: pooler Supabase menjawab `XX000 tenant/user
  postgres.<projek> not found`; API tidak menjawab `/health` (3 cubaan × 90 s);
  laman web 200.
- `[A]` Punca: projek Supabase percuma dijeda selepas tiada penggunaan (aktiviti
  terakhir kami 16 Okt). API enggan bermula tanpa pangkalan data, lalu Render
  melaporkan "Exited with status 1". Tiada kod perlu diubah; pemilik perlu
  *Restore* projek di papan pemuka Supabase.

## Batch 68 — 16 Oktober 2026 — siapa boleh mengubah tetapan klinik

**Tiada migrasi.**

- `[D]` **Kebenaran pada tetapan klinik** (`PUT /global-settings/:key`). Dahulu sesiapa
  yang log masuk ke klinik boleh menyimpan apa-apa tetapan. Sekarang setiap kunci
  memerlukan kebenaran skrinnya: *Defaults for new staff* → `hr.employee.manage`
  (pemilik, pentadbir, HR, pengurus klinik); jawapan *Opening balances* →
  `hr.payroll.run` (pemilik/pentadbir, orang yang menjalankan gaji); kunci lain →
  `settings.manage` (pemilik). Setiap perubahan mencatat baris audit
  `globalSetting.changed` (sebelum/selepas). Membaca tetapan tidak berubah.
- `[D]` **Pepijat ditemui oleh ujian baharu**: medan `value` tiada penghias pengesah,
  jadi paip *whitelist* membuangnya dan setiap simpanan gagal (500). Ini menjejaskan
  butang *Save* pada *Defaults for new staff* dan jawapan *Opening balances* dalam
  wizard sejak Batch 65–66. Dibetulkan (`@IsDefined()`); simpanan tanpa nilai kini 400.
- `[D]` Ujian `apps/api/test/global-setting-permission.e2e-spec.ts`: log masuk staf
  biasa (kaunter) ditolak 403 dan tiada apa-apa ditulis; HR boleh ubah lalai staf
  baharu sahaja; pemilik boleh semua, dengan 3 baris audit; nilai disimpan seperti dihantar.
- `[D]` Halaman tempahan staging dibiarkan; pemilik akan menghidupkan servis sendiri.

## Batch 67 — 15 Oktober 2026 — keputusan pemilik pusingan 2

**Tiada migrasi.**

- `[D]` **Poskod → bandar dan negeri** daripada set data terbuka `malaysia-postcodes`
  3.0.0 (lesen ISC, github.com/AsyrafHussin/malaysia-postcodes, 2,929 poskod);
  dimuat hanya bila poskod ditaip. Sumber dicatat di HR_HANDOVER §11.
- `[D]` Backlog: senarai cuti umum rasmi persekutuan + negeri diselenggara Kuwick
  setiap tahun — **mesti siap sebelum klinik kedua digunakan**.
- `[D]` Borang EA: teks pengepala tidak lagi bertindih kotak tahun; garisan tegak
  di "No. Kakitangan/No. Gaji" dibuang; bar hitam satu baris; angka "2." Bahagian E
  saiz sama; borang dipusatkan pada A4 (jidar 23 pt atas, 24 pt bawah pada 100%;
  dahulu 6 pt dari tepi atas). Setiap baris gaji masuk satu kotak sahaja.
- `[D]` **Kalendar temujanji**: dalam jalur masa yang sibuk, temujanji yang dibatalkan
  tidak lagi menolak temujanji aktif ke dalam "N more". Inilah punca ujian tempahan
  awam gagal setiap kali (hari ujian mengumpul banyak tempahan dibatalkan); tempahan
  dalam talian sendiri berfungsi.
- `[D]` Staging (aliran kerja *Staging checks*):
  - Klinik Demo Baru: Bonus versi 2 dari 1 Nov 2026 tanpa SOCSO/EIS (Oktober diluluskan,
    kekal seperti dibayar).
  - Hijraa (cawangan dalam tenant "Klinik Contoh (UAT)"): Bonus SOCSO/EIS **ON**; 164
    slip diluluskan Jan–Sep 2026, **tiada** bonus — tiada caj SOCSO/EIS atas bonus.
    Data Hijraa tidak diubah.
  - Tempahan awam di staging: satu-satunya halaman (`/book/hijraabangi`) tiada servis
    "bookable online", jadi pesakit tidak nampak apa-apa untuk ditempah (tetapan).
- `[D]` Tenant baharu **Klinik Demo Baru 2** (cawangan + log masuk pemilik sahaja).

**Ujian:** API unit 2951, web 2032, Playwright 104/104 (termasuk tempahan awam). Integrasi
751/752: senarai pekerja tamat masa transaksi pada panggilan pertama, lulus 46/46 bila
diulang `[D]` (dicatat di backlog).

---

## Batch 66 — 15 Oktober 2026 — UAT klinik baharu (E, C, B, D)

**Migrasi:** `20261016120000_ea_signing_officer` (nama dan jawatan pegawai EA bagi
setiap majikan), dijalankan di staging dengan *Migrate only* sebelum master — run #32.

**E. Borang EA**
- `[D]` Peraturan sifar (sampel juruaudit 2024): B1(a)–(f), B2, B3–B6, C1–C2, D1–D3
  dan F mencetak **0.00** bila kosong. D4(a)/(b), E dan D5 kekal kosong bila tiada.
- `[D]` Tetapan majikan baharu: *EA signing officer name* dan *position* (Settings →
  Company & statutory), dicetak di Nama Pegawai / Jawatan; amaran CHECK jika kosong.
- `[D]` Tarikh = tarikh keluaran, lalai 31 Disember tahun cukai, boleh diubah di
  Reports → Year-end forms → *Date on the forms*.
- `[D]` D5 tidak diisi sementara menunggu juruaudit (bilangan anak atau RM?).

**C. Pepijat kecil**
- `[D]` Slip gaji: tempoh mengikut hari bekerja, cth. "15 – 31 Oct 2026 · 17 of 31 days".
- `[D]` CSV senarai bayaran: lajur IC/pasport dan rujukan "Salary Oct 2026".
- `[D]` Amaran di langkah Pay bila akaun bank syarikat tiada; HRD: no. ahli "–".
- `[D]` Employees: butang "Add your first staff" bila kosong; penapis "Accounts
  without HR record" diterangkan; Job titles dan EPF basis di bawah *More*.
- `[D]` Bulan yang belum boleh mula: satu mesej + pautan tambah pekerja bergaji.
- `[D]` Amaran hubungan kecemasan tanpa nama; Review tunjuk EPF, SOCSO, kategori
  cukai, hari rehat; muat naik logo dalam wizard.

**B. Lalai bagi mana-mana klinik (semua tetapan klinik)**
- `[D]` *Defaults for new staff* di Pay rules: hari seminggu (6), percubaan (3 bulan),
  senarai jabatan (Clinical, Pharmacy, Front desk, Admin).
- `[D]` *Probation until* memakai lajur sedia ada `confirmed_date` (tiada migrasi),
  diisi dari tarikh mula, peringatan di Employees sebulan sebelum tamat.
- `[D]` Senarai jawatan awal klinik baharu: Doctor, Nurse, Clinic Assistant, Pharmacy
  Assistant, Clerk, Locum.
- `[D]` Item gaji standard kini set asas generik; house call, panel claim, insentif
  prosedur, marketing dan item pemeriksaan perubatan menjadi *Optional items*.
  Nama Inggeris diseragamkan. *Night shift pay* kekal dalam set asas kerana roster
  Kuwick membayar shift malam doktor ke item itu.
- `[D]` **Bonus**: tidak lagi dikenakan SOCSO/EIS dalam set standard. Sumber: risalah
  PERKESO menyenaraikan "annual bonus" sebagai bukan gaji. `[A]` EIS memakai takrif
  gaji yang sama — sila sahkan dengan PERKESO. Klinik sedia ada kekal dengan tetapan
  mereka (tukar di Payroll items dengan tarikh dan sebab).
- `[D]` Poskod mengisi negeri (julat Pos Malaysia); bandar perlu senarai penuh (backlog).
  No. PERKESO = IC bagi warganegara jika kosong; bank dan jabatan ialah senarai.
- `[D]` *Days a week* **mengubah gaji** bila Pay rules mengira bulan tidak penuh
  mengikut hari bekerja (`proration.ts`); petunjuk lama "display only" salah.

**D. Bahasa mudah**
- `[D]` Kod dalaman (EPF_THIRD_SCHEDULE…, "Revision 1 of 1 · verification") disorok.
- `[D]` Rujukan undang-undang di belakang "?" (LawRef) di sebelah ayat mudah.
- `[D]` Petunjuk Add employee ditulis semula; suis login menerangkan My Kuwick;
  Payroll items menerangkan tarikh bayar 30hb / 15hb.

**Ujian:** API unit 2951, web 2029 lulus. Integrasi: 1 gagal pada larian penuh —
ujian item tangan "Housecall" mendedahkan nama baharu "House call" tidak dikenali;
padanan nama kini abaikan ruang/tanda baca, 72/72 lulus bila diulang `[D]`.
Playwright 102/104: kewangan (dikenali tidak stabil) lulus bila diulang; tempahan awam
gagal seperti Batch 62–65 `[D]`.

---

## Batch 65 — 15 Oktober 2026 — UAT klinik baharu (A): panduan kali pertama

**Tiada migrasi.**

- `[D]` **HR dibuka pada *Set up payroll*** selagi ada langkah belum siap (bagi
  orang yang boleh menyediakannya); selepas siap, pada Payroll. Tab HR dan URL
  `/admin/hr` sama (`HrLanding`).
- `[D]` Wizard kini lapan langkah: nombor syarikat + kelas HRD Corp + asas levi
  (lalai Akta PSMB), akaun bank syarikat, pay rules, payroll items, **cuti umum**
  (senarai 2026 persekutuan + negeri, ditanda dahulu sebelum ditambah), **opening
  balances** (soalan "sudah bayar gaji tahun ini dalam sistem lain?"), pekerja
  (rekod HR sahaja — akaun pemilik tidak dikira), kadar statutori.
- `[D]` Wizard, kad Settings dan halaman Company membaca **satu status persediaan**
  (`useHrSetup`), jadi "Setup complete" tidak lagi muncul bila Company kata "missing".
  Klinik tanpa pekerja kini disemak juga (dahulu: hanya majikan yang ada pekerja).
- `[D]` Punca "Blocked" dalam UAT: bila *Start payroll* tidak dapat mengira bulan
  itu, run dibuka kosong dan semua orang "Blocked" tanpa sebab; *Fix* ke rekod yang
  sudah lengkap. Kini: "This month has not been worked out yet" + sebab penolakan +
  pautan ke halaman yang membetulkannya (cth. Payroll items); baris "left out"
  memakai pautan *Fix* daripada server. `[A]` Dalam UAT punca sebenar mungkin item
  gaji belum ditambah semasa bulan dimulakan; "kadar statutori belum disemak" tidak
  menyekat apa-apa dalam kod `[D]`.
- `[D]` Kadar statutori: "Mark as checked" diganti **Acknowledge these rates**, dengan
  tarikh edisi dan sumber; ayat bercanggah "already checked" dibuang.
- `[D]` Add employee → Review bertanya semakan intake server yang sama (tanpa simpan),
  dan menyebut langkah persediaan yang belum siap.
- `[A]` Senarai cuti 2026 disusun daripada kalendar terbitan (laman rasmi JPM tidak
  dapat dicapai dari sini); tarikh yang berbeza antara sumber ditanda *check*. Cuti
  ganti tidak dimasukkan.

**Ujian:** API unit 2950 lulus. Integrasi 749/752 pada larian penuh — 3 gagal kerana
transaksi tamat masa semasa saya menjalankan ujian lain serentak `[A]`; dua fail itu
diulang sendirian: 51/51 lulus `[D]`. Web 2028/2028 bila diulang sendirian (larian
pertama: 9 tamat masa 5 s sebab beban yang sama). Playwright 102/104: *hr-navigation*
dibetulkan (URL kini ditunggu selepas redirect) dan lulus; tempahan awam gagal seperti
Batch 62–64 (tugasan berasingan sudah dibuka) `[D]`.

---

## Batch 64 — 15 Oktober 2026 — Borang EA mengikut templat juruaudit (C.P.8A Pin. 2017)

**Migrasi:** `20261016110000_legal_employer_phone` (no. telefon majikan), dijalankan
di staging dengan *Migrate only* sebelum master — run #31.

- `[D]` Templat juruaudit disimpan di `docs/templates/EA_Pin2017_1.xlsx`.
- `[D]` PDF kini **dilukis daripada templat itu sendiri**: lebar lajur, tinggi baris,
  kotak bercantum, garisan, warna (bar hitam A–F, kotak biru muda), fon Arial 8
  dan semua perkataan, dicetak pada skala templat (83%) di A4. Skrip
  `apps/api/scripts/ea-template-to-layout.py` menukar xlsx kepada susun atur.
- `[D]` Kepala: versi (tetapan), No. Siri (tahun/nombor larian bagi setiap
  majikan), No. Majikan E, tahun, No. Cukai Pendapatan Pekerja, Cawangan LHDNM.
  Blok tandatangan: Nama Pegawai, Jawatan, Nama dan Alamat Majikan (3 baris),
  Tarikh, No. Telefon Majikan.
- `[D]` **Versi borang** ialah tetapan klinik di Reports → EA forms → *Form version*
  (lalai "(C.P.8A - Pin. 2017)").
- `[D]` No. telefon majikan baharu di Settings → Company & statutory; tiada nombor =
  amaran pada senarai semakan.
- `[A]` Dibiarkan kosong untuk diisi tangan: Cawangan LHDNM (Kuwick tidak menyimpan
  cawangan cukai pekerja), Nama Pegawai, Jawatan, Tarikh, tempoh ganjaran B1(f),
  D4(b) zakat bukan melalui gaji, D5 jumlah pelepasan anak. Amaun sifar dicetak kosong.

**Ujian:** API 2947, web 2027 lulus. Integrasi 751/752: satu ujian senarai pekerja
mendapat 500 pada larian pertama selepas lajur baharu ditambah, lulus 46/46 bila
fail itu diulang `[A]`. Playwright 103/104: tempahan awam gagal pada data baharu dan
lulus bila diulang (sama seperti Batch 62–63; tidak berkaitan EA) `[D]`.

---

## Batch 63 (Malam 6) — 15 Oktober 2026 — Panduan pengguna BM dan EN, butang Help

**Tiada migrasi.**

- `[D]` `docs/guides/owner-hr-guide.ms.md` / `.en.md`: persediaan → pekerja →
  syif dan roster → kehadiran QR → cuti → tuntutan → faedah perubatan → gaji
  bulanan (prepare, review, approve, pay, slip gaji, pemfailan) → Borang EA dan E.
- `[D]` `docs/guides/staff-guide.ms.md` / `.en.md`: setiap perjalanan My Kuwick.
- `[D]` Satu tindakan bagi setiap langkah, dengan "Anda nampak" selepasnya. Nama
  butang disemak dengan tangkapan skrin dan kod (contoh *+ New employer*,
  *Open 2026 accounts*, *Work the month out again*, *Record the transfer*).
- `[D]` Butang **Help** pada setiap halaman HR (`/admin/hr/help`) dan di bar atas
  My Kuwick (`/my/help`). Bahasa Melayu dahulu; *English* satu ketikan (diingat
  oleh pelayar).
- `[D]` **Open kiosk screen** di HR → Attendance (pilih cawangan dahulu).
- Kemas kini: `docs/HR_HANDOVER.md` (§8 My Kuwick, §9 Help), `docs/HR_BACKLOG.md`.

**Ujian:** gate 0–3 lulus (API 2947, integrasi 752, web 2027). Playwright 101/103;
dua ujian (kiraan tunai kewangan, tempahan awam) gagal pada larian pertama
selepas data dibina semula dan lulus bila diulang `[D]`; CI GitHub yang
menjalankan suite penuh lulus pada commit sebelumnya `[D]`. Tiada kod itu diubah.

---

## Batch 62 (Malam 5) — 15 Oktober 2026 — My Kuwick di telefon (390px)

**Migrasi:** `20261016100000_bank_change_requests` (jadual permintaan tukar
akaun bank + jenis fail `BANK_PROOF`), dijalankan di staging dengan *Migrate
only* sebelum master — run #30.

Dijalani setiap perjalanan staf pada 390px (tangkapan skrin) dan dibetulkan:

| Perjalanan | Yang dibetulkan |
|---|---|
| QR clock in/out | `[D]` **Scan to clock in** kini di Home (dulu hanya di Attendance); mesej "Clocked in at 08:02"; butang besar tersusun satu baris seorang (dulu terkeluar skrin pada 360px). |
| PIN | `[D]` Panel Kiosk PIN dipindah ke bawah; HR kini ada **Open kiosk screen** di Attendance (dulu tiada pautan ke skrin kiosk langsung). |
| Roster | `[D]` **My roster** di atas halaman Attendance. Home dulu menunjukkan syif daripada roster **belum diterbitkan**; kini hanya yang diterbitkan, sama seperti tab Attendance. |
| Cuti | `[D]` Baki ditunjuk **sebelum** borang; **Cancel request** bagi permohonan yang menunggu (dua ketikan); ayat "by email" dibuang (Kuwick tidak menghantar e-mel). |
| Tuntutan | `[D]` **Withdraw** bagi tuntutan yang menunggu; "Take a photo of the receipt" (bukan "Drop"). |
| Slip gaji | `[D]` Butang PDF terkeluar skrin; lajur Gross disembunyi pada telefon. |
| Pembetulan kehadiran | `[D]` **Ask for a fix** di bawah tarikh (dulu di lajur paling kanan, perlu skrol ke tepi). |
| Profil | `[D]` Staf boleh ubah telefon, e-mel, alamat dan orang kecemasan. **Akaun bank**: dulu "beritahu HR"; kini permintaan dengan gambar bukti → HR **Approve** di Employees (notis kuning). Kod sengaja menghalang staf menukar akaun terus `[D]`; reka bentuk ini mengekalkan semakan HR. |
| Tab | `[D]` Enam tab dalam satu baris yang boleh diskrol (dulu dua baris). |

Pihak penyelia/HR: cuti, tuntutan dan pembetulan diluluskan di HR → Leave /
Claims / Attendance, yang berfungsi pada telefon `[D]` (tangkapan skrin).

**Ujian:** gate 0–3 lulus (API 2947, integrasi 752, web 2025). Playwright 100/103:
`my-kuwick` (butang keluar skrin — dibetulkan, 9/9 lulus), kewangan dan tempahan
awam gagal sekali dan lulus bila diulang `[D]` — jam klinik baru melepasi tengah
malam `[A]`; tiada kod itu diubah.

---

## Batch 61 (Malam 2 dan 3) — 15 Oktober 2026 — Bahasa mudah di skrin HR; Borang EA dan Borang E; klinik demo kosong

**Tiada migrasi.** Kotak EA sudah ada pada setiap item gaji (`ea_field`).

**Bahasa mudah**
- `[D]` Payroll items: nama sahaja (kod di bawah *Details*), dalam tiga kumpulan
  *Earnings*, *Claims*, *Deductions*; "Carry forward" → *Repeat next month
  automatically*, "Prorate" → *Reduced for part months*, "OT base" → *Counts in
  the overtime rate*, "Unpaid-leave base" → *Counts in the unpaid-leave deduction*.
- `[D]` Reports: *This month*, *To send*, *HR*, dan *Advanced* (dilipat); satu
  baris soalan bagi setiap laporan; bahagian "Not available yet" dan entri
  Payslips berganda dibuang.
- `[D]` ~163 ayat di 38 skrin HR ditukar ("run" → bulan, "rule set" → pay rules,
  "frozen snapshot" → the approved figures, ralat "server" → ayat biasa, kod
  status → perkataan). Tiada kiraan diubah.

**Borang EA dan Borang E** (Reports → *EA forms* → *Year-end forms*)
- `[D]` Satu muka surat EA bagi setiap pekerja, susunan C.P.8A (Melayu dahulu,
  Inggeris di bawah), *Download all* = satu PDF semua orang.
- `[D]` *Check before you print*: tiada no. cukai, tiada IC/pasport, majikan
  tiada no. E, bulan yang hanya ada jumlah (diletak di B1(a)), bulan belum diluluskan.
- `[D]` Borang E: jumlah setiap majikan + senarai pekerja C.P.8D (CSV); tarikh akhir 31 Mac.
- `[D]` **Bercanggah dengan arahan:** "box mapping already stored on each payroll
  item" — medan itu wujud tetapi **kosong pada setiap item** (DB tempatan; staging
  dijangka sama `[A]`). Cadangan yang dibina: Kuwick mencadangkan kotak dari jenis
  item (gaji → B1(a), bonus/komisen/insentif → B1(b), elaun → B1(c), tidak
  bercukai → F); klinik boleh tukar di Payroll items → *EA form box*.
- `[A]` SOCSO dan EIS bahagian pekerja dijumlahkan di E2; LINDUNG tidak. Semak
  dengan penasihat cukai dan borang C.P.8A terkini sebelum diedar.

**Klinik demo** — `[D]` "Klinik Demo Baru" dicipta di staging (1 cawangan,
1 log masuk pemilik, 0 pekerja, 0 gaji), cara yang sama seperti konsol platform.
Klinik Contoh (UAT) tidak disentuh. Workflow: *Create demo clinic*.

**Ujian:** gate 0–3 lulus; Playwright 102/103 — golden path gagal sekali
(preskripsi belum kelihatan sejurus disimpan) dan lulus bila diulang `[D]`;
tiada kod klinikal diubah dalam batch ini.

---

## Batch 60 (Malam 1) — 15 Oktober 2026 — Akses klinikal doktor, sebab pembetulan gaji

**Migrasi:** `20261016090000_clinical_access` (satu lajur `staff.clinical_access`,
kosong = ikut doktor atau staf), dijalankan di staging dengan *Migrate only*
sebelum master — run #29.

- `[D]` Pekerja yang ditanda **Doctor** dalam HR kini mendapat akses klinikal
  (konsultasi, nota, MC) secara lalai, walaupun peranan akaunnya lain.
- `[D]` Pemilik (kebenaran *users.manage*) boleh menukar di Employees → Edit →
  Employment → **Clinical access**: *Doctors yes, staff no* / *Clinical access* /
  *No clinical access*. Ditutup = peranan Doctor dibuang daripada akaun itu.
  Setiap perubahan direkod dalam audit.
- `[D]` Label baris pekerja: "Clinical access" / "No clinical access" (bukan
  "Not a clinician").
- `[D]` Menandatangani nota masih memerlukan kelayakan MMC yang lengkap,
  seperti sebelum ini; akses klinikal tidak memberi hak tandatangan.
- `[D]` Baris gaji yang dibetulkan atau dipadam kini menunjukkan sebabnya di
  lajur Reason, cth. "Increment. Corrected: keying error" atau
  "… The row from 2026-11-01 was deleted: …".

**Cara uji:** Employees → doktor → label *Clinical access*. Edit → Employment →
*No clinical access* → simpan → log masuk sebagai doktor itu: tiada menu
klinikal. Pay → betulkan baris gaji dengan sebab → lajur Reason.

---

## Batch 58 (Seksyen C, D, E, F) — 15 Oktober 2026 — Lebih masa mingguan, cuti, tuntutan, faedah perubatan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261015130000_weekly_hours`, `20261015140000_clinic_leave_types`,
`20261015150000_clinic_claim_types`, `20261015160000_benefit_policy`,
dijalankan di staging dengan *Migrate only* sebelum master — run #28.
Semua peraturan ialah tetapan klinik. Serahan: `docs/HR_HANDOVER.md`.

**C — Lebih masa dan lokum, minggu demi minggu**
- `[D]` Set peraturan gaji → **How overtime is counted**: Employment Act (lalai
  untuk set baharu), Weekly only (dengan amaran), s.60C 3 minggu; serta
  *Weekly normal hours* (lalai 45), *Overtime for wages up to* (hanya boleh
  dinaikkan dari RM4,000), *Doctors' locum rate*.
- `[D]` Set sedia ada kekal "day by day, approved on the Timesheet" sehingga
  klinik memilih asas, supaya bulan yang sudah dibayar tidak dibayar lagi.
- `[D]` Minggu yang tamat dalam bulan lalu dibayar dalam run bulan ini,
  "earned in" bulan lalu. Roster yang diterbitkan ialah kelulusan; masa
  melebihi roster masih perlu kelulusan di Timesheet.
- `[D]` Cuti umum mengurangkan satu hari biasa; minggu separa dipotong ikut
  hari bekerja.
- `[D]` Doktor: jam siang melebihi normal mingguan = jam lokum (kadar doktor,
  jika tiada kadar set peraturan); cuti umum ikut pengganda cuti itu (1× jika
  kosong); syif malam berasingan: tetap per syif atau per jam, per doktor atau
  per templat malam.
- `[D]` Cuti umum → *Hours paid at*: pengganda per cuti; staf di bawah Akta
  tidak kurang daripada 3×.
- `[D]` Halaman gaji seseorang → **Week by week**.
- `[A]` Tukar asas pada bulan peralihan: minggu yang tamat pada bulan lalu
  dikira semula dari roster; masa tambahan yang sudah dibayar hari demi hari
  untuk minggu itu tidak ditolak secara automatik. Semak run pertama.

**D — Cuti asas**
- `[D]` Settings → Attendance & leave → **Leave types**: jenis klinik sendiri
  (dibayar/tidak, hari setahun, dokumen, had bawa ke hadapan). Jenis berkanun
  tidak boleh kurang daripada Akta; setiap orang mendapat lantai Akta ikut
  tahun perkhidmatan.
- `[D]` My Kuwick menyenaraikan jenis klinik; dokumen diminta jika ditetapkan.
- `[D]` Semua jenis tidak dibayar dipotong dalam gaji.
- `[D]` Leave → **Import opening balances** (CSV: employee_no, leave_type,
  taken_days, carried_in_days). Semua atau tiada; setiap masalah disenaraikan.
- `[D]` Data sedia ada kekal: lajur jenis cuti ditukar kepada teks di tempat.

**E — Tuntutan asas**
- `[D]` Settings → Attendance & leave → **Claim types**: kadar per km dan had
  km sehari, atau jumlah; resit per jenis.
- `[D]` Melebihi had: dibayar sehingga had, tuntutan menyatakan km yang tidak
  dibayar dan sebabnya. Data sedia ada kekal (kategori ditukar kepada teks).
- `[D]` Cukai tuntutan: kekal "to confirm with your tax adviser".

**F — Faedah perubatan minimum**
- `[D]` Employees → Benefits → **Benefit settings**: had setahun, hari potong
  bulan masuk (cth. 15), paras amaran (%). **Open 2026 accounts** membuka akaun
  untuk semua, pekerja baharu ikut bulan penuh yang tinggal ÷ 12.
- `[D]` Penggunaan dimasukkan secara manual dari laci akaun; amaran "Low" dan
  "Overdrawn" ikut paras klinik, juga di My Kuwick.

**Ujian**: unit `weekly-hours` (10), `benefit-allowance` (4); API
`weekly-pay`, `leave-types`, `claim-types`, `benefit-policy`; web
`weekByWeek`, `leaveOpeningBalances`.
## Batch 59 — 15 Oktober 2026 — Roster masih kosong di staging: semakan pemilik, tiada logik "provider"

Tiada migrasi.

- `[D]` **Satu peraturan roster** (`appointment/roster-eligibility.ts`) untuk papan
  dan untuk semakan: pekerja yang rekod HR-nya di cawangan ini (atau tiada
  cawangan) dan bekerja dalam tempoh itu, ada login atau tidak, akaun aktif
  atau tidak. Akaun tanpa rekod HR kekal jika aktif di cawangan.
- `[D]` **HR → Roster tidak lagi bergantung pada status "provider"**: semua yang
  disenaraikan pelayan ada di papan, termasuk doktor pada corak mingguan tetap.
  Mesej "No provider is on the monthly roster yet" dan bahagian corak mingguan
  kini hanya di paparan baca sahaja Appointments.
- `[D]` Jika permintaan roster gagal, papan kini menunjukkan ralat sebenar,
  bukan "No provider…" (sebelum ini ralat dan papan kosong kelihatan sama).
- `[D]` **Roster check (pemilik sahaja)** di HR → Roster: bilangan orang yang
  dipertimbangkan, berapa di roster, setiap yang tertinggal dengan sebab
  (cawangan lain, belum mula / sudah berhenti, status pekerjaan, tiada rekod HR,
  akaun dimatikan), dan **build API** yang menjawab.
- `[D]` `/health` kini membaca `RENDER_GIT_COMMIT`; sebelum ini hanya
  pembolehubah Railway, jadi di Render ia sentiasa "untracked-local".
- `[A]` Saya tidak dapat menyemak Render dari sini (staging tidak boleh dicapai
  dari persekitaran ini, dan GitHub tidak menunjukkan deploy Render).
- `[D]` **Ujian**: API `roster-views` +1; web `rosterViews` +1.

---

## Batch 57 — 15 Oktober 2026 — Penghalang staging: roster kosong, wizard Settings, dialog Shifts

Tiada migrasi.

- `[D]` **Roster menyenaraikan semua pekerja cawangan** yang bekerja dalam
  tempoh itu, daripada rekod pekerja HR, doktor dan staf, ada login atau
  tidak. Pekerja yang sudah berhenti sebelum bulan itu tidak disenaraikan.
  Akaun tanpa rekod HR kekal seperti dahulu.
- `[D]` Pekerja tanpa cawangan pada rekod HR dipaparkan di roster setiap
  cawangan dengan amaran "N employees have no branch on their HR record".
- `[A]` Punca roster kosong di staging tidak dapat disemak terus (tiada akses
  baca ke DB staging). Andaian: 28 pekerja yang diimport tiada cawangan pada
  rekod Staff (import CSV tanpa lajur cawangan oleh akaun pelbagai cawangan),
  atau rekod Staff mereka tidak aktif. Kedua-dua kes kini disenaraikan.
- `[D]` **Roster diedit di HR sahaja**: HR → Roster (menu baharu). Appointments
  → Roster & Availability kini baca sahaja dengan nota "edited in HR → Roster".
  Hak mengedit ikut kebenaran: roster staf / roster doktor.
- `[D]` *Add shift* berfungsi untuk mana-mana pekerja yang disenaraikan.
- `[D]` **Wizard Settings**: nombor berkanun hanya diminta untuk majikan yang
  ada staf; majikan ujian tanpa staf tidak lagi menahan langkah 1. Pautan
  "Open all settings now" sentiasa membuka semua kad Settings.
- `[D]` **Dialog Settings → Shifts**: laci HR kini dipaparkan di peringkat atas
  shell HR, bukan di dalam panel. Di Chrome desktop tempatan ia sudah kelihatan
  sebelum pembetulan; `[A]` di staging ia keluar dari paparan, mungkin pada
  pelayar atau saiz skrin lain.
- `[D]` Batch 56: peraturan imbasan berganda 60 saat kini untuk imbasan QR/PIN
  sahaja, bukan butang clock (dua ujian My Kuwick gagal kerananya).
- `[D]` **Ujian**: API `roster-views` +1; web `rosterViews` +1,
  `hrSettingsPage` +1; jangkaan rel HR dikemas kini (Roster).

---

## Batch 56 (Seksyen B) — 15 Oktober 2026 — Kehadiran QR, PIN kiosk, lokasi, peraturan jam dibayar

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261015120000_qr_attendance` (nilai `PIN` untuk sumber kehadiran; lajur
`attendance_policies.qr_rotate_seconds`, `location_mode`, `clinic_networks`,
`paid_hours_rule`; `staff.attendance_pin_hash`), dijalankan di staging dengan
*Migrate only* sebelum master — run #27.

- `[D]` **Kiosk**: `/kiosk/attendance?clinicId=…` (perlu `hr.attendance.manage`)
  memaparkan kod QR yang bertukar setiap 30 saat (tetapan cawangan). Kod
  ditandatangani pelayan; kod lama ditolak selepas beberapa saat masa ihsan.
- `[D]` **My Kuwick → My attendance → Scan to clock**: imbas kod di kiosk
  dengan kamera telefon; cawangan diambil daripada kod.
- `[D]` **PIN**: setiap orang tetapkan PIN 4–6 digit di My Kuwick. Di kiosk,
  pilih nama dan masukkan PIN. Rekod bertanda *PIN* dan sentiasa ditunjukkan
  kepada HR. 5 cubaan salah dalam 15 minit = dikunci sementara.
- `[D]` **Lokasi** (tetapan cawangan): Off, Flag (lalai) atau Refuse. WiFi
  klinik (alamat IP dalam *Clinic networks*) atau GPS dalam radius dikira
  "di klinik".
- `[D]` **Peraturan jam dibayar** (tetapan cawangan, dipakai di Seksyen C):
  ikut roster selepas imbas masuk (lalai), imbasan dihadkan kepada roster, atau
  imbasan sahaja.
- `[D]` Imbasan kedua dalam 60 saat ditolak dengan mesej mesra.
- `[D]` **Timesheet → Exceptions only**: tertinggal imbas, lewat, balik awal,
  imbas tanpa syif, PIN di kiosk, jauh dari klinik.
- `[D]` **Ujian**: unit `attendance-qr` (4); API `qr-attendance` (3).
- `[A]` Alamat IP pekerja dibaca daripada `x-forwarded-for` hop pertama;
  betul di belakang proksi staging, perlu disemak jika hos berubah.

---

## Batch 55 (Roster A4) — 15 Oktober 2026 — "Doktor atau staf" pada rekod pekerja

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261015110000_staff_group` (lajur `staff.staff_group`, kosong), dijalankan di
staging dengan *Migrate only* sebelum master — run #26. Jawapan
keputusan: `docs/HR_DECISIONS.md`.

- `[D]` Rekod pekerja → Employment → **Doctor or staff**: Doctor, Staff, atau
  "From the account role". Pemilik boleh direkod sebagai doktor.
- `[D]` Nilai ini menentukan kumpulan roster (paparan Doktor/Staf, *On duty
  today*), templat syif yang ditawarkan, kebenaran roster doktor/staf, dan
  peraturan gaji doktor/staf. Kosong = peranan akaun, seperti dahulu, jadi
  tiada apa berubah sehingga ditetapkan.
- `[D]` Dilog (`staff.groupChanged`). Bulan draf yang terkesan diminta dikira
  semula; cap jari hanya berubah apabila nilai ditetapkan.
- `[D]` **Ujian**: unit `workforce-category` +3; API `roster-views` +1; web
  `employeeEditDrawer` +2.

---

## Batch 53–54 (Roster A2, A3) — 15 Oktober 2026 — Paparan roster, terbit, lokum luar, kebenaran berasingan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi
(A3):** `20261015100000_roster_publish_locums` (jadual `roster_publications`,
`roster_locum_slots`), dijalankan di staging dengan *Migrate only* sebelum
master — run #25.

**A2 — paparan**
- `[D]` Roster kini ada empat paparan: *Everyone · month*, *Doctors · month*,
  *Staff · week* (7 hari dari hari mula minggu cawangan) dan *On duty today*.
- `[D]` *On duty today*: doktor dan staf berasingan; hanya syif kerja dan lokum
  (OFF/LEAVE/BLOCKED tidak lagi dikira "scheduled"); syif malam semalam yang
  belum tamat dikira; cawangan, syif dan status (In / Not in yet / Due / On
  leave) bagi setiap orang.
- `[D]` Lorekan Sabtu/Ahad tetap dibuang; garis di hari mula minggu cawangan,
  dan waktu buka cawangan di sebelah tajuk.

**A3 — terbit, lokum luar, kebenaran**
- `[D]` Sebulan roster cawangan ialah **draf** sehingga diterbitkan; My Kuwick
  hanya menunjukkan bulan yang diterbitkan. Sepanduk: "is a draft … *Publish
  November*" atau "is published (tarikh, siapa)"; perubahan selepas terbit
  dikira dan butang *Publish again*. Bulan sedia ada dikira sudah diterbitkan
  oleh migrasi, supaya tiada roster hilang dari My Kuwick.
- `[D]` Baris **External locums**: slot dengan nama lokum (bukan staf), syif
  doktor atau masa sendiri; tidak boleh ditempah, tidak dibayar oleh payroll.
  Turut muncul dalam *On duty today*.
- `[D]` Kebenaran baharu **Write the staff roster** (`roster.manage_staff`) dan
  **Write the doctor roster** (`roster.manage_doctors`), boleh diberi kepada
  seorang. *Write the whole roster* kekal untuk kedua-duanya. Templat syif,
  pola mingguan doktor dan lokum luar ikut kumpulan masing-masing.
- `[D]` Had: kumpulan doktor/staf ikut **peranan akaun**, jadi pemilik yang
  juga doktor (cth. demo "Dr Aisyah Rahman", peranan Owner) berada di bawah
  Staf. Belum diubah.
- `[D]` **Ujian**: API baharu `roster-views` (2) dan `roster-publish-locums` (3);
  web baharu `rosterViews` (6); ujian katalog kebenaran dikemas kini (84).

---

## Batch 52 (Roster A1) — 15 Oktober 2026 — Templat syif, hari mula minggu, waktu buka cawangan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261015090000_shift_templates` (jadual baharu `shift_templates`; lajur baharu
pada `provider_shifts` dan `attendance_policies`), dijalankan di staging dengan
*Migrate only* sebelum master — run #24. Audit jurang:
`docs/HR_GAP_AUDIT.md`.

- `[D]` **Settings → Attendance & leave → Shifts** (`/admin/hr/settings/shifts`):
  syif klinik sendiri untuk **Doktor** dan **Staf**: nama, mula, tamat, rehat
  (minit, tidak dibayar), malam atau siang, warna, semua cawangan atau satu
  cawangan; atau "hari cuti" bernama (Off, Post-night). Melintasi tengah
  malam dikira daripada masa (tamat ≤ mula), bukan suis. Kuwick tidak membawa
  apa-apa syif terbina: senarai bermula kosong.
- `[D]` **Hari mula minggu roster** (lalai Isnin) dan **waktu buka cawangan**
  (tidak ditetapkan / 24 jam / buka–tutup, termasuk tutup selepas tengah
  malam): lalai kumpulan atau setiap cawangan.
- `[D]` Roster → *Add shift*: pilihan **Shift** menyenaraikan syif kumpulan orang
  itu; masa diambil daripada templat, rehat dan bendera malam disalin ke syif.
  Sel roster menunjukkan nama syif dengan warnanya. *Custom times* kekal.
  *Copy last month* membawa templat bersama.
- `[D]` Menukar templat kemudian **tidak** menulis semula syif yang sudah
  diroster; templat yang telah digunakan di-*retire*, bukan dipadam.
- `[D]` Kebenaran: tulis templat = `appointment.manage_roster` (pecahan staf vs
  doktor dalam A3).
- `[D]` **Ujian**: API baharu `shift-templates` (3); web baharu
  `shiftTemplates` (3); semakan pelayar: tambah syif malam, roster dari templat.

---

## Batch 51 — 14 Oktober 2026 — "Correct" dan "Delete" pada baris gaji

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.**

- `[D]` Setiap baris gaji kini ada **Correct** (tukar amaun dan basis; tarikh
  kekal) dan **Delete** (buang baris yang tersalah tambah; baris sebelumnya
  terus berjalan atas tarikh baris itu). Sebab wajib.
- `[D]` Ditolak jika ada bulan DILULUSKAN (APPROVED/PAID) untuk pekerja itu
  dalam tempoh baris tersebut, menamakan bulan itu: "Jun 2026 is approved for
  this employee and paid from this salary row. Nothing was changed. Reopen
  that month and then correct the row." Peraturan sama seperti item payroll
  dan HRD, tetapi dikira bagi pekerja itu sahaja.
- `[D]` Dilog: `employeeSalary.corrected` dan `employeeSalary.deleted`, dengan
  nilai lama, nilai baharu, siapa, bila dan sebab.
- `[D]` Bulan draf yang memakai baris itu akan meminta dikira semula (cap
  jari rekod gaji berubah).
- `[D]` Paparan asal kini menunjukkan baris yang berkuat kuasa hari ini
  sebagai *Current*, walaupun baris kemudian sudah direkod (sebelum ini baris
  Jun tersembunyi di bawah *History* dalam kes no. 42).
- `[D]` **Ujian**: API baharu `employee-salary-correct` (4); web baharu
  `salaryRowFix` (4).

---

## Batch 50 — 14 Oktober 2026 — Pratonton payslip ("Preview payslips")

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261014090000_payroll_payslip_checks` (jadual baharu sahaja), dijalankan di
staging dengan *Migrate only* sebelum master — run #23.

- `[D]` Butang **Preview payslips** pada langkah Review (draf, setiap halaman
  bertanda air "DRAFT") dan pada Pay → Payslips (yang diluluskan, revisi
  terkini).
- `[D]` Setiap payslip dilukis daripada PDF pelayan itu sendiri (pdf.js), jadi
  rupanya sama dengan PDF. *‹ Previous* / *Next ›*, "3 of 20", kekunci anak
  panah, senarai nama di sisi untuk lompat; di telefon senarai menjadi pemilih
  dan leret ke kiri/kanan menukar payslip.
- `[D]` **Mark as checked** setiap payslip, dengan kiraan "12 of 20 checked",
  siapa dan bila. Selepas tanda, terus ke payslip seterusnya. Hanya pemegang
  kebenaran jalankan atau lulus payroll.
- `[D]` "Mark as checked" sedia ada (halaman pekerja dalam run) hanya
  mengakui amaran orang itu, bukan status payslip, jadi tidak digunakan
  semula. Rekod baharu `payroll_payslip_checks`, satu bagi setiap orang
  setiap bulan, menyimpan gross dan net semasa ditanda: kalau angka berubah
  selepas itu, payslip dikira belum disemak dan berkata "Checked earlier, but
  the figures have changed since".
- `[D]` **Download all**: satu PDF, satu halaman setiap payslip, nama
  `payslips-2026-08-DRAFT.pdf` untuk draf. Dilog sekali.
- `[D]` Tiada angka diubah: pratonton draf menggunakan muatan yang sama yang
  akan dibekukan semasa kelulusan, tanpa menyimpannya.
- `[D]` Dibaiki sekali: PDF payslip mencetak `"` di tempat tanda tolak pada
  baris unpaid leave (fon Helvetica terbina tiada aksara "−"); kini tanda
  sempang biasa. Angka tidak berubah.
- `[D]` Skrip lap data (`wipe-*`) dan `seed-admin-uat` turut mengosongkan
  jadual baharu.
- `[D]` **Ujian**: API baharu `payroll-payslip-preview` (6); PDF unit +2; web
  baharu `payslipPreview` (5).

---

## Batch 49 — 14 Oktober 2026 — "Reopen this month" pada bulan yang diluluskan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Pelayan sudah ada `reopen`; tiada butang di mana-mana skrin.

- `[D]` Butang **Reopen this month** pada langkah Approve dan Pay bagi bulan
  APPROVED, untuk pemilik atau pemegang kebenaran lulus payroll. Sebab wajib;
  dilog (`payroll.reopened`, siapa/bila/sebab). Bulan kembali ke draf
  (CALCULATED); kelulusan dan senarai bayaran dikosongkan.
- `[D]` Ditolak, menamakan semua sebab sekali gus: bulan kemudian yang sudah
  diluluskan ("July 2026 is already approved… reopen the later month first"),
  pemfailan statutori yang direkod (skim, tarikh, rujukan), atau pindahan wang
  yang direkod.
- `[D]` Selepas diluluskan semula: payslip "Revision 2 of 2"; Payslips kini ada
  pemilih **Revision** untuk melihat, mencetak dan memuat turun revisi lama
  (ditanda "superseded").
- `[D]` Had: tiada cara dalam Kuwick untuk membatalkan rekod pindahan atau
  pemfailan yang sudah direkod; mesej menyuruh guna pelarasan (adjustment).
- `[D]` **Ujian**: API baharu `payroll-reopen` (4); web baharu `reopenMonth` (2);
  tujuh suite sedia ada yang memanggil reopen lulus.

---

## Batch 48 — 12 Oktober 2026 — Bayaran akhir selepas berhenti (tunggakan bulan berikutnya)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.**

- `[D]` Pekerja yang berhenti sebelum sesuatu bulan kini boleh masuk ke run
  bulan itu **hanya** untuk baris yang ditaip atau diimport: tunggakan, item
  "earned in" dan bayaran akhir sekali. Tiada gaji, tiada proration, tiada item
  berulang atau terbitan (kehadiran, cuti, insentif, tuntutan). EPF, SOCSO, EIS
  dan PCB dikira atas baris itu seperti biasa untuk bulan itu, menggunakan
  kedudukan statutori dan gaji pada hari terakhir bekerja.
- `[D]` Dinamakan "Final pay (left 21 Feb 2026)": pada grid (di tempat jawatan),
  pratonton import, dan baris INFO *Final pay after leaving* pada run.
- `[D]` Import CSV dan grid menerima baris pendapatan untuk mereka; menolak
  potongan, hari cuti tanpa gaji, gaji pokok, dan apa-apa yang "earned in"
  selepas bulan mereka berhenti, dengan sebab yang jelas.
- `[D]` Prepare: senarai "Left before <bulan>" untuk yang berhenti bulan lepas
  (atau lebih awal dengan item bulan ini) yang belum dibayar, dengan butang
  **Add final pay** yang membuka item mereka.
- `[D]` Kes sebenar diuji: no. 48 berhenti 21 Feb 2026; OT (tunggakan, earned
  Feb) RM300 dan night incentive (earned Feb) RM200 diimport ke Mac 2026 → baris
  Mac: basic 0, gross 500, SOCSO dikira, tiada penyekat.
- `[D]` **Ujian**: API baharu `payroll-final-pay` (3); web `payrollGrid` +1,
  `itemsImport` dikemas kini.

---

## Batch 47 — 12 Oktober 2026 — Tiada kotak YTD; nama paparan boleh ditukar (dilog)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Tiada angka berubah.

- `[D]` (1) PDF payslip: kotak Year-to-date dibuang. Yang lain kekal.
- `[D]` (2) **My Kuwick → Profile** (tab baharu): pengguna menukar nama
  paparan sendiri. **Settings → Organisation & Branches → Users** (halaman
  baharu): pemilik (kebenaran `users.manage`) menamakan semula sesiapa. Setiap
  tukaran nama, termasuk melalui suntingan staf sedia ada, direkod dalam log
  audit `staff.renamed` dengan nama lama dan baharu.
- `[D]` Payslip: Prepared by / Approved by kini dibekukan dalam rekod kelulusan
  (versi 7). Bulan yang diluluskan sebelum ini membaca nama dari log: tukaran
  nama pertama selepas kelulusan menyimpan nama hari itu dalam `before`; tiada
  tukaran → nama semasa. Hanya bulan yang diluluskan selepas tukaran mencetak
  nama baharu. Jawatan (position) kekal semasa.
- `[A]` Tukaran nama sebelum hari ini yang tidak melalui skrin ini (contoh
  seed) tiada dalam log, jadi bulan lama berkenaan akan mencetak nama semasa.
- `[D]` **Ujian**: e2e `payroll-payslip` +1 (403 bukan pemilik, 400 nama
  kosong, dua tukaran dilog, payslip kekal nama lama); unit
  `payroll-payslip-employer.spec` +2; web baharu `myProfile` (1),
  `usersSettings` (2).

---

## Batch 46 — 12 Oktober 2026 — Payslip mencetak butiran majikan seperti semasa kelulusan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi** (rekod kelulusan ialah JSON). Membetulkan keputusan Batch 45 (7).

- `[D]` Pemilik: "Payslips are historical documents." Nama majikan, no.
  pendaftaran, no. EPF/SOCSO/LHDN dan alamat kini dicetak seperti semasa bulan
  itu diluluskan. Hanya bulan yang diluluskan selepas sesuatu perubahan
  menunjukkan butiran baharu.
- `[D]` Rekod kelulusan versi 6 menyimpan butiran itu bersama angka (dalam
  hash yang sama). Pengesahan rekod lama tidak berubah.
- `[D]` Bulan yang diluluskan sebelum hari ini dibina semula dari log audit:
  perubahan pertama kepada majikan selepas kelulusan menyimpan, dalam
  `before`, apa yang majikan nyatakan pada hari itu; jika tiada perubahan sejak
  itu, rekod hari ini adalah sama. Nama yang dibekukan bersama setiap rekod
  sentiasa diutamakan.
- `[D]` Logo kekal logo semasa. Footer PDF: "employer details as at approval".
- `[D]` **Ujian**: e2e `payroll-payslip` +1 (namakan semula selepas kelulusan,
  payslip kekal lama); unit baharu `payroll-payslip-employer.spec` (3).

---

## Batch 45 — 12 Oktober 2026 — PDF payslip: nama penuh, tajuk, logo, jadual bayaran, akaun, YTD

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261012090000_legal_employer_logo` (satu lajur boleh-null,
`legal_employers.logo_media_id`). Staging: *Migrate only* #22 pada
`9f972ee`, berjaya; "159 migrations found … Database schema is up to date".
Tiada angka berubah.

- `[D]` (1) Nama pekerja dicetak penuh; baris fakta bertambah tinggi dan nama
  dibalut ke baris kedua.
- `[D]` (2) Tajuk "Payslip — January 2026" besar; "1 – 31 Jan 2026" kecil di
  bawahnya.
- `[D]` (3) *Company & statutory* → Edit syarikat → **Payslip logo** (PNG/JPG,
  ≤1 MB, disahkan dengan magic bytes, disimpan dalam `media_assets` seperti
  imej halaman tempahan). Dicetak di payslip; tiada logo → huruf pertama nama.
  Tukar/buang direkod dalam log audit.
- `[D]` (4) Ayat "Paid in 3 parts…" diganti jadual kecil Date | Amount di bawah
  Net pay, hanya bila bulan itu ada lebih daripada satu tarikh bayar. Teks
  "paid <tarikh>" pada setiap baris pendapatan dibuang; label bulan diperoleh
  seperti "(December 2025)" kekal.
- `[D]` (5) "Paid to: <bank> ·· <4 digit akhir>" (atau "Cash") di bawah Net
  pay: akaun dari senarai pindahan run itu, atau rekod semasa jika tiada; hanya
  4 digit akhir keluar dari pelayan.
- `[D]` (6) Kotak kecil Year to date (Jan–bulan ini): Gross, EPF (pekerja),
  SOCSO + EIS (pekerja), PCB, dari jadual YTD yang ditulis semasa kelulusan.
- `[D]` (7) Nama syarikat penuh seperti direkod (sebelum ini nama yang dibekukan
  semasa kelulusan), no. pendaftaran dan alamat: baris alamat dicetak seperti
  ditaip; poskod, bandar dan negeri hanya ditambah jika belum disebut.
- `[D]` **Ujian**: API baharu `payroll-payslip-pdf.spec` (4); e2e
  `payroll-payslip` +1 (logo, 4 digit, PDF dengan imej); web
  `legalEmployersPage` +1.

---

## Batch 44 — 11 Oktober 2026 — Label item dalam bahasa biasa; senarai pekerja hanya yang ada rekod HR

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Label sahaja; tiada perubahan pengiraan.

- `[D]` (2) *Payroll items*: PCB "Monthly tax · calculated automatically";
  Zakat "Reduces monthly tax"; Unpaid leave "Reduces salary"; potongan
  selepas statutori (Uniform, Medical checkup, Medical claim recovery, Other
  deduction, Salary advance recovery) "Taken from take-home pay".
- `[D]` (3) *Employees*: Active / Resigned / All kini hanya orang yang ada rekod
  pekerjaan. Akaun log masuk tanpa rekod HR di bawah penapis baharu
  **Accounts without HR record (N)**, dan tidak dikira dalam angka di atas
  senarai. Klik baris di situ masih membuka "lengkapkan rekod".
- `[D]` (4) *HR UAT Seed*: sudah siap dalam pusingan lalu (`5452330`): rebuild
  off secara lalai, ditolak tanpa nama cawangan ditaip. Tidak dijalankan.
- `[D]` **Ujian**: web `payrollItems` dikemas kini; web baharu `employeesList` (1).

---

## Batch 43 — 11 Oktober 2026 — Rawatan item payroll boleh bertarikh lebih awal

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.**

- `[D]` (1) Peraturan HRD kini untuk item payroll. Dua cara:
  - **Change the month** (rawatan sama, tarikh lebih awal) kini juga untuk
    versi klinik yang sudah berkuat kuasa: mula versi itu dibetulkan, versi
    sebelumnya tamat sehari sebelum. Ditolak jika ada versi lain di
    tengah-tengah tempoh itu (dinamakan).
  - **Tukar suis dengan bulan lebih awal** (contoh SOCSO off untuk ALLOWANCE
    dari Jan 2026): versi yang meliputi tarikh itu dipecah, versi baharu
    bermula pada tarikh itu, dan setiap versi kemudian turut menerima
    perubahan yang sama, jadi "dari Jan" bermakna dari Jan seterusnya.
- `[D]` Ditolak, menamakan bulan dan cawangan (contoh "Aug 2025 (Contoh
  Central) is approved…"), jika **mana-mana cawangan** ada run APPROVED/PAID
  dalam tempoh yang berubah. Sebab wajib; setiap baris yang disentuh direkod
  dalam log audit (siapa, bila, sebab).
- `[D]` Tarikh sama dengan mula versi berkuat kuasa masih ditolak ("not
  before"): itu pembetulan sejarah, bukan tarikh lebih awal.
- `[A]` Pada staging, ALLOWANCE v2 dari 2026-10-01: jika ia sudah SOCSO off,
  pilih **Change the month** → Jan 2026; jika SOCSO masih on, tukar suis SOCSO
  dengan bulan Jan 2026.
- `[D]` **Ujian**: API baharu `pay-component-backdate` (3); `payroll-snapshot`
  dikemas kini (tarikh lebih awal tanpa sebab kini "Send a reason"); web
  `payrollItems` +1.

---

## HR UAT Seed: rebuild dimatikan secara lalai dan dikawal — 11 Oktober 2026

**Tiada migrasi. Workflow tidak dijalankan.**

- `[D]` *Rebuild the demo tenant* kini **off** secara lalai.
- `[D]` Jika ditanda, langkah baharu (baca sahaja, sebelum apa-apa ditulis,
  `apps/api/scripts/guard-hr-uat-rebuild.mjs`) menolak rebuild selagi
  KLINIK HIJRAA BANGI dalam tenant *Klinik Contoh (UAT)* ada rekod pekerja,
  run payroll atau item payroll, kecuali nama cawangan ditaip dalam
  *confirm_branch*. Jika semakan tidak dapat dibaca, ia menolak.
- `[D]` Diuji pada DB tempatan: ada data tanpa nama → tolak; nama betul (huruf
  besar/kecil dan ruang diabaikan) → teruskan dengan amaran; nama salah →
  tolak; cawangan kosong, tenant lain atau tiada cawangan → dibenarkan; tidak
  dapat sambung → tolak.
- `[D]` **Mod top-up (kini lalai)** memerlukan akaun *Rohana Yusof* (pengurus
  klinik) yang telah dibuang oleh pembersihan tadi, jadi ia berhenti pada
  langkah 2 sebelum menulis data HR. `[A]` Jika akaun itu wujud semula, top-up
  mencipta tiga bulan PAID di Contoh Central, yang akan menyekat semula
  perubahan item bertarikh Jan 2026. Cadangan: kawalan yang sama untuk
  top-up dan BANDING, jika mahu.

---

## Pembersihan staging — 11 Oktober 2026 — data HR & payroll ujian di luar KLINIK HIJRAA BANGI

**Staging sahaja.** Skrip sekali guna `apps/api/scripts/wipe-other-branches-hr-data.mjs`
melalui workflow *Wipe HR outside Hijraa Bangi*: dry run #1 (selamat), apply #2
(commit). Diraptai dahulu pada pangkalan data tempatan.

- `[D]` Tenant *Klinik Contoh (UAT)*: BANDING (perbandingan Ogos 2026), Contoh
  Bandar dan Contoh Central kini **0 rekod pekerja, 0 run payroll**. KLINIK
  HIJRAA BANGI **tidak berubah** (cap jari sebelum/selepas sama): draf Jan
  2026, 20 baris payslip, 46 input, 28 rekod pekerja.
- `[D]` Dibuang 533 baris: 16 rekod pekerja, 17 gaji, 16 kedudukan statutori,
  5 asas EPF, 3 item berulang, 40 input, 31 YTD, 8 cuti, 5 tuntutan, 4
  akaun manfaat perubatan, 4 fail, 85 rekod kehadiran, 5 run (3 PAID Contoh
  Central Jun–Ogos, 1 draf BANDING Ogos, 1 draf seluruh tenant Sep yang hanya
  mengandungi staf cawangan itu) dengan 43 baris payslip, 3 snapshot, 3
  listing pembayaran, 24 baris pindahan, 3 kelulusan, 16 amaran.
- `[D]` 7 orang dibuang sepenuhnya (4 BANDING, 3 tanpa sebarang rekod lain).
  **9 akaun dikekalkan tanpa rekod HR** kerana lawatan, invois, stok,
  pembayaran atau tuntutan panel menunjuk kepada mereka (termasuk akaun
  pemilik/admin). Data klinikal/kewangan tidak disentuh.
- `[D]` Selepas: **0 run diluluskan/dibayar dari Jan 2026** dalam tenant ini,
  iaitu syarat yang menyekat perubahan rawatan item bertarikh Jan 2026
  (`pay-component.service.ts`). Satu baris `audit_logs`
  (`admin.otherBranchesHrWiped`).
- `[D]` Tenant lain *Kuwick UAT Staging (Synthetic)* (1 rekod pekerja, 1 run)
  tidak disentuh.
- `[D]` **Amaran:** workflow *HR UAT Seed* dengan "Rebuild the demo tenant"
  (lalai: ditanda) membina semula *Klinik Contoh (UAT)*, tenant yang sama
  dengan KLINIK HIJRAA BANGI. Jangan jalankannya dengan pilihan itu.

---

## Item 7 — 11 Oktober 2026 — Pelepasan anak 50/50 dalam MTD: tiada perubahan

**Tiada perubahan kod.**

- `[D]` Enjin PCB (`apps/api/src/statutory/pcb-2026.ts`) mengambil
  `qualifyingChildren` sebagai bilangan bulat dan menolak RM2,000 bagi setiap
  anak, iaitu "C = bilangan anak yang layak" dalam formula MTD.
- `[A]` Spesifikasi Kaedah Pengiraan Berkomputer PCB 2026 HASiL takrifkan C
  sebagai **bilangan** anak; tiada medan pecahan. Pembahagian 50% yang
  diterangkan sumber awam adalah bagi ibu bapa yang bercerai/berpisah, dan
  dituntut semasa e-Filing (BE), bukan melalui MTD bulanan. hasil.gov.my
  disekat dari bekas kerja, jadi ini daripada petikan carian, belum dibaca
  terus:
  - https://www.hasil.gov.my/media/arvlrzh5/spesifikasi-kaedah-pengiraan-berkomputer-pcb-2026.pdf
  - https://www.hasil.gov.my/majikan/majikan-payroll-spesifikasi-data/
  - https://help.talenox.com/en/articles/5312058-guide-to-filing-taxes-in-malaysia-tax-deduction-for-children
- `[A]` Cadangan: pasangan itu rekodkan anak pada **seorang** sahaja dalam
  MTD (atau 0 pada kedua-duanya) dan selaraskan 50/50 semasa e-Filing.
  Mana-mana beza diselesaikan semasa taksiran.

---

## Batch 42 — 11 Oktober 2026 — Pekerja yang masuk lewat: dibayar bulan berikutnya selepas hari N

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi:**
`20261011090000_payroll_policy_late_joiner_cutoff` (satu lajur boleh-null,
`payroll_policies.late_joiner_cutoff_day`). Staging: *Migrate only* #21
pada `75ba7f5`, berjaya; "158 migrations found … Database schema is up to
date".

- `[D]` (6) *Settings → Pay rules*, setiap rule set: **Part-month pay for late
  joiners** — *Same month* (lalai, tingkah laku sedia ada) atau *Next month,
  for anybody who joins after a day* dengan hari 1–28. Baris rule set
  menunjukkan "joiners after day N paid the next month".
- `[D]` Dengan cut-off 25: pekerja yang mula 27 Apr tidak masuk run April
  (INFO *Joined after the cut-off*); run Mei menambah hari April (4/30) pada
  gaji pokok, 1,800 + 240 = 2,040, dengan INFO *Last month's days added*.
  Hari dikira dengan asas part-month rule set yang sama.
- `[D]` Jika April sudah diluluskan dan membayar mereka (cut-off ditetapkan
  kemudian), Mei tidak membayar hari April sekali lagi.
- `[D]` Jika tiada gaji bulanan tunggal pada bulan masuk, Mei disekat untuk
  orang itu (*Last month's days cannot be priced*) dan bukannya meneka.
- `[A]` EPF/SOCSO/EIS/PCB Mei dikira atas gaji pokok Mei yang termasuk hari
  April, seperti payroll lama membayarnya dalam run Mei. Tiada perubahan lain
  pada logik statutori.
- `[D]` **Ujian**: API baharu `payroll-late-joiner-cutoff` (3). Ujian
  `payroll-synthetic-month` kini menetapkan *Claim reimbursement* pada 30hb
  supaya bulan itu kekal satu tarikh bayar (kesan Batch 39: lalai 15hb).

---

## Batch 41 — 11 Oktober 2026 — Eksport payroll: Employee No. dahulu, satu lajur bagi setiap item

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Tiada perubahan pengiraan.

- `[D]` (4) *Export* pada payroll: lajur pertama **Employee No.**; "Other
  income", "Claims" dan "Other deductions" diganti dengan satu lajur bagi
  setiap item yang ada amaun bulan itu (contoh Night incentive, Claim
  reimbursement, Uniform deduction): pendapatan sebelum *Gross*, potongan
  selepasnya. Overtime, unpaid leave dan PCB kekal dengan lajur sedia ada.
- `[D]` Jika item seseorang tidak menjumlah kepada angka pelayan, bezanya
  diberi lajur "… (not itemised)" dan bukannya hilang; pada bulan yang dikira
  oleh enjin, lajur itu tidak muncul.
- `[D]` Pelayan kini menghantar Employee No. dan sisi (tambah/tolak) bagi
  setiap baris item.
- `[D]` **Ujian**: web baharu `payrollExport` (3).

---

## Batch 40 — 11 Oktober 2026 — Pendaftaran HRD boleh dibawa ke tarikh lebih awal

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Pengiraan levi tidak berubah: ia masih membaca kelas yang berkuat
kuasa bagi bulan itu.

- `[D]` (1) Satu-satunya rekod majikan yang bertarikh dalam Kuwick ialah kelas
  pendaftaran HRD Corp; tetapan majikan lain tidak bertarikh.
- `[D]` Tarikh sebelum rekod sedia ada kini diterima: kelas yang sama dengan
  versi seterusnya = membetulkan tarikh mula versi itu (contoh: 1 Sep 2026 →
  1 Jan 2026); kelas berbeza = versi lebih awal ditambah, tamat sehari sebelum
  versi seterusnya. Sebab wajib. Dilog dengan tarikh lama dan baharu.
- `[D]` Ditolak, dengan nama bulan, jika bulan yang diluluskan berada dalam
  tempoh yang kelasnya akan berubah ("Aug 2025 is approved for …").
- `[D]` **Ujian**: e2e baharu `employer-hrd-backdate` (3); `payroll-hrd` lulus.

### Uji di staging

1. *Settings → Company & statutory* → Hijraa Sdn Bhd → HRD registration →
   Mandatory s.14, dari 1 Jan 2026, dengan sebab → simpan: rekod kini bermula
   1 Jan 2026.
2. Kira semula Januari 2026: levi HRD dikira.

---

## Batch 39 — 11 Oktober 2026 — Bulan pada Prepare, ringkasan tarikh bayar, hari 15 untuk item standard

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Tiada perubahan pengiraan.

- `[D]` (2) Payroll yang dibuka melalui pautan run (selepas *Start*, dari
  History) kini menunjukkan pemilih bulan "Dec | Jan 2026 | Feb"; bulan jiran
  membuka halaman bulan itu.
- `[D]` (3) *Settings*, langkah dan kad Payroll items: setiap tarikh bayar
  disenaraikan (30hb, 15hb dan 1hb untuk Director's fee), bukan dua sahaja.
- `[D]` (5) Item standard Housecall, Panel claim dan Claim reimbursement kini
  bermula pada 15hb (masih boleh diubah). Item standard lain kekal 30hb. Hanya
  item yang ditambah selepas ini; item yang sudah ada tidak diubah.
- `[D]` **Ujian**: e2e `pay-component-pay-date` dikemas kini; web
  `hrSettingsPage` +1 semakan.

### Uji di staging

1. Payroll → *Start* bulan baharu: pemilih bulan kelihatan di atas.
2. *Settings → Review setup → Payroll items*: 30hb, 15hb dan 1hb kelihatan.

---

## Batch 38 — 10 Oktober 2026 — Asas EPF: lalai majikan untuk staf baharu, dan satu asas untuk seluruh cawangan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi**
`20261010180000_legal_employer_default_epf_basis`: satu lajur
`default_epf_basis` (ContributionBasisMode, lalai `ALL_APPLICABLE`) pada
`legal_employers`. `[D]` Dijalankan di staging dengan *Migrate only* run
#20 (38067637647) dari cawangan ini sebelum master digerakkan: "Applying
migration `20261010180000_legal_employer_default_epf_basis`", kemudian
"Database schema is up to date!". Tiada perubahan pada pengiraan EPF: run masih
membaca rekod asas EPF bertarikh setiap orang.

### Keputusan anda (10 Oktober 2026)

- `[D]` "The clinic's EPF basis policy must be the default for every new
  employee, including Add several and CSV import", dan "Set EPF basis for all
  staff in this branch" dengan tarikh berkuat kuasa dan sebab, dilog.

### Percanggahan, dilaporkan

- `[D]` Tiada polisi asas EPF peringkat klinik dalam Kuwick sebelum ini. Asas
  EPF direkod bagi setiap orang; tanpa rekod = semua gaji yang dikenakan EPF.
  "Basic salary only" dalam Pay rules ialah unjuran PCB, dan pada majikan
  ialah asas levi HRD. Jadi tetapan baharu ditambah pada majikan (*Company &
  statutory → EPF for new staff*), kerana EPF difailkan oleh majikan.

### Apa yang berubah

- `[D]` *Company & statutory*: "EPF for new staff" (All EPF-liable pay /
  Basic salary only).
- `[D]` Setiap cara staf masuk (satu demi satu, Add several, CSV)
  meletakkan mereka dengan majikan melalui satu tempat; di situ, orang baharu
  (tiada asas sendiri, belum dibayar) diberi rekod asas EPF bertarikh dari
  tarikh mula mereka. Staf sedia ada tidak disentuh.
- `[D]` *Employees* (satu cawangan dipilih): **Set EPF basis for branch** →
  pilih asas, tarikh, sebab → *Check who changes* (siapa berubah, siapa sudah
  ada, siapa disekat oleh bulan yang diluluskan) → *Set for N staff*. Semua
  yang bekerja di cawangan pada atau selepas tarikh itu, termasuk yang telah
  berhenti. Semua atau tiada: jika tarikh itu sampai ke bulan yang diluluskan
  bagi sesiapa, tiada apa diubah. Setiap orang mendapat rekod sendiri (sama
  seperti di halaman mereka, dengan log masing-masing) dan satu baris log
  untuk batch (`employeeContributionBasis.branchRecorded`).
- `[D]` **Ujian**: e2e baharu `epf-basis-default-and-branch` (3), web
  baharu `epfBasisForBranch` (2).

### Uji di staging

1. *Employees* → pilih KLINIK HIJRAA BANGI → *Set EPF basis for branch* →
   Basic salary only, 1 Jan 2026, sebab → *Check who changes* → *Set for N
   staff*.
2. Payroll → Januari 2026 → kira semula: EPF sepatutnya sama dengan payroll
   lama.
3. *Settings → Company & statutory* → edit majikan → *EPF for new staff* =
   Basic salary only, supaya staf baharu mendapatnya secara automatik.

---

## Batch 37 — 10 Oktober 2026 — Import item bulan dari CSV (skrin)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.**

### Apa yang berubah

- `[D]` Langkah Prepare, bulan draf sahaja: butang **Import items (CSV)** dan
  **Download template** (lajur: Employee No. · Item code · Amount (RM) ·
  Earned in (YYYY-MM, optional) · PCB type (normal / additional) · Note
  (optional); contoh baris demo sahaja).
- `[D]` Selepas memilih fail: setiap baris disemak dan ditunjuk (baris yang
  perlu dibaiki di atas, dengan sebabnya); "N rows need fixing. Nothing has
  been saved."; butang **Add N lines** hanya aktif apabila semua lulus.
  Jika bulan itu sudah ada import, notis "Replaces the N lines imported
  earlier". Senarai kod yang dibenarkan di bawah *Item codes you can use*.
- `[D]` Selepas *Add N lines*: bulan dikira semula. Baris yang diimport
  menunjukkan asal "Imported" dalam laci item setiap orang.
- `[D]` **Ujian**: web baharu `itemsImport` (5).

### Uji di staging

1. Payroll → Januari 2026 (draf) → *Download template*.
2. Isi beberapa baris (Employee No. sebenar klinik, kod daripada senarai),
   tambah satu baris dengan Employee No. yang salah → *Import items (CSV)*:
   baris itu ditanda *Fix*, tiada apa disimpan.
3. Betulkan dan pilih semula → *Add N lines* → grid dikira semula; buka
   item seseorang: asal "Imported".
4. Import fail kedua untuk bulan yang sama: notis "Replaces …"; selepas
   simpan, hanya baris fail kedua yang tinggal.

---

## Batch 36 — 10 Oktober 2026 — Import item bulan dari CSV (API)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Migrasi**
`20261010170000_payroll_input_quantity`: satu lajur `quantity`
(DECIMAL(6,2), boleh kosong) pada `payroll_input_entries`, untuk hari cuti
tanpa gaji yang diimport. `[D]` Dijalankan di staging dengan *Migrate only*
run #19 (38062059498) dari cawangan ini sebelum master digerakkan: "Applying
migration `20261010170000_payroll_input_quantity`", kemudian "Database
schema is up to date!".

### Keputusan anda (10 Oktober 2026)

- `[D]` "Import this month's items (CSV)" pada langkah Prepare, untuk
  memindahkan Jan–Sep 2026 daripada payroll lama: satu muat naik sebulan,
  semak setiap baris dahulu, tiada apa disimpan sehingga semua lulus, muat
  naik semula MENGGANTIKAN import sebelumnya, setiap import dilog, bulan
  draf sahaja; OVERTIME boleh dalam RM dan ditanda "Imported";
  UNPAID_LEAVE_DAYS dalam hari.

### Apa yang berubah

- `[D]` `GET /workforce/payroll/items-import/codes`: kod yang dibenarkan.
  `POST /workforce/payroll/runs/:id/items-import`: tanpa `commit`, semak
  sahaja; dengan `commit`, simpan semua hanya jika setiap baris lulus.
- `[D]` Semakan setiap baris: Employee No. tidak dikenali, orang tidak dalam
  run bulan itu (peraturan Batch 35), kontraktor, kod tidak dikenali, BASIC
  / PCB / UNPAID_LEAVE (guna UNPAID_LEAVE_DAYS), amaun tidak sah, bulan
  *earned in* tidak sah atau selepas bulan run, item untuk orang terpilih
  sahaja, baris berganda bagi orang dan item yang sama, baris yang ditaip
  di grid bulan ini, dan baris daripada kehadiran / cuti / tuntutan / item
  berulang (akan dibayar dua kali).
- `[D]` Baris yang diimport ialah baris tangan dengan `source = IMPORT`:
  satu bagi setiap orang dan item; slip gaji, label *earned in*, tarikh
  bayar dan statutori sama seperti baris tangan; boleh disunting di grid;
  asal ditunjuk "Imported". Item bayaran tertunggak tanpa *earned in*
  dianggap diperoleh bulan sebelumnya, seperti baris tangan.
- `[D]` Muat naik semula: semua baris import terdahulu bulan itu (bagi orang
  dalam run) dibuang, dan baris yang dibawa dari bulan lepas bagi orang dan
  item yang sama digantikan. Satu baris `audit_logs`
  (`payrollInput.imported`) bagi setiap import: siapa, bila, fail, bilangan
  baris, bilangan diganti.
- `[D]` UNPAID_LEAVE_DAYS disimpan sebagai baris Unpaid leave dengan bilangan
  hari; run menilainya pada kadar harian set peraturan setiap kali bulan
  dikira ("Unpaid leave · 2 days at RM100.00").
- `[D]` **Ujian**: e2e baharu `payroll-items-import` (6).

### Percanggahan, dilaporkan

- `[D]` Jenis PCB (normal / additional) ditentukan oleh tetapan item dalam
  Payroll items, bukan oleh baris; pengiraan membaca tetapan item. Lajur
  yang bercanggah akan diabaikan secara senyap, jadi: sel kosong = tetapan
  item; sel yang bercanggah ditolak dengan arahan untuk menukar item.
- `[D]` Beberapa kod dalam senarai anda tiada dalam katalog standard Kuwick
  (MARKERTING_INCENTIVE, INCENTIVE_PROCEDURE, OTHER_CLAIM,
  REFUND_MEDICAL_CHECKUP, HUTANG_MEDICAL_CLAIM, MEDICAL_CHECKUP); katalog
  standard menggunakan MARKETING, PROCEDURE_INCENTIVE_BOD /
  PROCEDURE_INCENTIVE_RESIDENT, MEDICAL_CHECKUP_REFUND,
  MEDICAL_CLAIM_RECOVERY, MEDICAL_CHECKUP_DEDUCTION. Import menerima kod yang
  ada dalam Payroll items klinik itu sendiri; templat menyenaraikannya.

### Andaian, dilaporkan

- `[A]` Jika bulan yang diimport kemudian mendapat lebih masa daripada
  kehadiran untuk orang yang sama, kedua-duanya dibayar; untuk bulan lepas
  yang tiada rekod kehadiran, ini tidak berlaku.

---

## Batch 35 — 10 Oktober 2026 — Payroll bulan lepas: semua yang bekerja dalam bulan itu

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Formula gaji tidak berubah: pengiraan sebahagian bulan (hari
kalendar) yang sedia ada kini sampai kepada mereka yang patut.

### Keputusan anda (10 Oktober 2026)

- `[D]` "A month's run must include everyone employed at any point in THAT
  month: start date on or before the month's last day, AND no end date or
  end date on or after the month's first day. Part-month people are
  prorated." Pekerja yang bermula selepas bulan itu tidak muncul langsung.
  Amaran bulan tanpa payroll guna peraturan yang sama. Tarikh berhenti
  ditunjuk di kepala rekod dan senarai staf.

### Punca

- `[D]` Setiap senarai payroll (run, grid Prepare, readiness, cap perubahan,
  carry-forward) memilih status HARI INI (ACTIVE/PROBATION/NOTICE), dan
  pengiraan melangkau sesiapa yang log masuknya dimatikan. Jadi Januari 2026
  hanya menyenaraikan staf aktif hari ini, dan staf yang bermula Ogos
  muncul sebagai "Blocked: Salary setup is incomplete".

### Apa yang berubah

- `[D]` Satu peraturan, `employed-in-month.ts`, dipakai oleh run, grid
  Prepare, readiness, cap perubahan dan carry-forward: tarikh mula ≤ hari
  terakhir bulan, dan tiada tarikh akhir atau tarikh akhir ≥ hari pertama.
  Pekerja yang telah berhenti (RESIGNED/TERMINATED) termasuk sehingga tarikh
  akhirnya; log masuk yang dimatikan tidak lagi menyingkirkan mereka.
- `[D]` Bulan tanpa payroll dikira dari tarikh mula hingga tarikh akhir
  setiap orang.
- `[D]` Kepala rekod pekerja dan lajur *Type* dalam senarai: "Resigned ·
  7 Jan 2026".
- `[D]` **Ujian**: e2e baharu `payroll-employed-in-month` (2: Januari
  membayar yang kekal, yang berhenti 7 Jan (7/31 = RM700 daripada RM3,100)
  dan yang berhenti 25 Ogos; tidak termasuk yang berhenti Dis 2025, yang
  bermula 17 Ogos dan yang berhenti tanpa tarikh; readiness sama). Gagal pada
  kod lama, lulus pada kod baharu. Unit `payroll-readiness` +1, web
  `leftLabel` (2).

### Andaian, dilaporkan

- `[A]` Pekerja RESIGNED/TERMINATED tanpa tarikh akhir tidak dimasukkan ke
  mana-mana bulan, kerana bila mereka berhenti tidak direkod. Isikan tarikh
  akhir dan mereka akan muncul dalam bulan yang betul.
- `[A]` SUSPENDED kekal tidak termasuk, seperti dahulu.
- `[A]` Amaran bulan tanpa payroll mengira orang dalam bulan yang sedang
  disediakan; bagi setiap orang, hanya bulan mereka bekerja dikira.

### Uji di staging

1. Payroll → Januari 2026 → *Discard draft*, kemudian mulakan semula.
2. Semak: no. 43 (berhenti 7 Jan) dan no. 20 (berhenti 10 Jan) ada, dengan
   gaji sebahagian bulan; no. 46 (berhenti 25 Ogos) ada untuk sebulan penuh;
   no. 63 (mula 17 Ogos 2026) tiada.
3. Buka rekod no. 43: kepala menunjukkan "Resigned · 7 Jan 2026"; senarai
   staf (*Resigned*) juga.

---

## Batch 34 — 10 Oktober 2026 — Payroll items: satu baris, suis dalam panel

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Tiada perubahan pengiraan, peraturan statutori atau data.

### Keputusan anda (10 Oktober 2026)

- `[D]` B4: "Payroll items table is too dense: show item name, adds/deducts,
  a one-line summary ('EPF · SOCSO · EIS · PCB · paid 15th, a month in
  arrears') and In use. All switches move into an edit panel opened by
  clicking the row."

### Apa yang berubah

- `[D]` Jadual: *Item*, *Adds or deducts*, *What it counts towards* (satu
  baris, contoh "EPF · SOCSO · EIS · PCB · paid 15th, a month in arrears";
  potongan: "Reduces …" atau "Taken from net pay") dan *In use* (cip).
- `[D]` Klik baris membuka panel item: 8 suis rawatan (masih minta bulan
  berkuat kuasa dan sebab, di bawah suis itu sendiri), *Paid on*, *Own
  column* / *Carry forward*, *Applies to*, *In use*, *History*, dan *Change
  the month* untuk versi yang belum bermula. Cara simpan sama seperti dahulu.
- `[D]` Nota panjang di bawah jadual kini di belakang *Details*.
- `[D]` **Ujian**: web `payrollItems` dikemas kini (buka panel dahulu) +2
  baharu (31 lulus). Skrip UAT `own-columns.uat.ts` membuka panel dahulu.

### Uji di staging

1. *Settings → Payroll items*: setiap baris satu ayat; tiada suis dalam
   jadual.
2. Klik *Overtime*: panel dibuka; matikan EPF: kotak "From which month / Why"
   muncul di bawahnya; *Cancel* tidak menyimpan apa-apa.

---

## Batch 33 — 10 Oktober 2026 — Settings: langkah setup, kemudian empat kad

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Tiada perubahan pengiraan, peraturan statutori atau data.

### Keputusan anda (10 Oktober 2026)

- `[D]` B1–B3: Settings semasa setup belum lengkap = hanya langkah setup
  (SetupWizard.html); selepas lengkap = "Setup complete ✓ — Review setup" +
  empat kad + *Advanced* berlipat (SettingsHome.html); Employees keluar dari
  Settings; setiap tetapan di satu tempat sahaja.

### Apa yang berubah

- `[D]` Setup belum lengkap: kiri lima langkah dengan status (Company &
  statutory numbers, Pay rules, Payroll items, Employees, Check statutory
  rates; "Optional later: bank payment file"); kanan satu langkah terbuka.
  Langkah syarikat ada borang (nama, no. pendaftaran, EPF, SOCSO, LHDN, zakat,
  asas levi HRD) dengan *Save for later* dan *Save & next* / *Save & finish
  setup*. Langkah lain menunjukkan fakta dan butang ke halaman masing-masing;
  langkah kadar statutori ada *I've checked them*.
- `[D]` Setup lengkap: satu baris "Setup complete", kad *Company &
  statutory*, *Pay rules*, *Payroll items*, *Attendance & leave* (tiga fakta
  setiap satu), *Advanced* (Statutory rates, Opening balances, Bank payment
  file) berlipat. *Review setup* membuka semula langkah.
- `[D]` *Payroll policies* kini bernama **Pay rules** (halaman yang sama);
  *Attendance & leave policies* kini **Attendance & leave** dan memaut ke
  *Public holidays*. Langkah *Employees* membuka halaman Employees.
- `[D]` Pembetulan ditemui semasa membina langkah syarikat: menyimpan di
  halaman *Company & statutory* dahulu mengosongkan no. HRD, alamat baris 2
  dan poskod (borang tidak menghantarnya, API mengosongkan medan yang tiada).
  Kini dihantar semula seperti sedia ada.
- `[D]` **Ujian**: web baharu `hrSettingsPage` (6), `hrRoutes` dikemas kini
  (empat kad), e2e `hr-navigation` "Settings is the setup steps until setup is
  done".

### Andaian, dilaporkan

- `[A]` Kelas HRD Corp tidak dipilih dalam wizard (mockup menunjukkan tiga
  butang): ia direkod dengan tarikh berkuat kuasa dan sebab di halaman
  *Company & statutory*, jadi wizard menunjukkan kelas semasa dan pautan.
- `[A]` *Pay rules* sentiasa "selesai" kerana peraturan lalai Kuwick terpakai
  sehingga klinik menetapkan sendiri (sama seperti senarai semak lama).

### Uji di staging

1. Klinik yang belum menyemak kadar statutori: *HR → Settings* hanya
   menunjukkan "Set up payroll" dan lima langkah.
2. Isi nombor SOCSO/LHDN demo, *Save & next*: langkah bertukar hijau.
3. Langkah *Check statutory rates* → *I've checked them*: Settings bertukar
   ke "Setup complete" dengan empat kad; *Show* membuka *Advanced*.

---

## Batch 32 — 10 Oktober 2026 — Rupa premium untuk semua skrin HR

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. **Tiada
migrasi.** Gaya sahaja: tiada perubahan pengiraan, peraturan statutori atau
data.

### Keputusan anda (10 Oktober 2026)

- `[D]` B5: lebar maksimum 1440px di tengah; teks 15px; tajuk 32–34px; amaun
  utama 28–30px tabular; latar #ECEEF5; kad putih radius 22px dengan bayang
  lembut; jubin ikon 38px radius 12px; indigo #4B4FC4; butang 44px radius
  12px; cip pil dengan titik; penerangan panjang di belakang *Details*.

### Apa yang berubah

- `[D]` Token HR sahaja (`.kw-hrSlate`), jadi klinikal dan portal tidak
  berubah: latar, indigo, warna cip, bayang, radius kad 22px dan kawalan
  12px; tajuk 34px/800; amaun kad statistik 30px tabular; butang 44px (kecil
  36px); cip 13px dengan titik 7px; jubin ikon 38px; antd dalam HR guna indigo
  yang sama, 15px dan radius 12.
- `[D]` Tangkapan skrin desktop dan telefon (390px) untuk Payroll,
  Employees, Settings, Payroll items: tiada skrol mendatar.

### Uji di staging

1. Buka *HR → Payroll* pada desktop lebar: kandungan berhenti pada 1440px di
   tengah, latar lavender, kad bulat.

---

## Batch 31 — 10 Oktober 2026 — Amaran bulan awal tahun tanpa payroll

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. Komit: komit
yang menambah bahagian ini. **Tiada migrasi.**

### Keputusan anda (10 Oktober 2026)

- `[D]` A2: "Warn before working out a month when earlier months of the year
  have no payroll run for staff who were employed then (e.g. 'Jun–Sep have no
  payroll run — PCB may be understated'). Do not block."

### Apa yang berubah

- `[D]` Langkah Prepare, sebelum bulan dikira: notis "Jun–Sep have no payroll
  run — PCB may be understated" dengan bilangan orang, dan senarai nama serta
  bulan setiap orang di bawah *Details*. Butang kira tidak disekat.
- `[D]` Bulan dikira hanya ketika orang itu bekerja di sini (dari tarikh
  mula), dan "ada rekod" bermaksud bulan yang diluluskan atau baki pembukaan
  yang diimport. Tarikh mula tiada: tidak ditanya (seperti dahulu).
- `[D]` Rekod pekerja (*Pay history for the year*) kini menamakan bulan yang
  sama, bukan hanya "tiada langsung".
- `[D]` **Ujian**: unit `payroll-readiness` +4; web baharu
  `payrollStartGate` (2).

### Andaian, dilaporkan

- `[A]` Bulan yang ada run tetapi belum diluluskan dikira "tiada payroll",
  kerana PCB hanya membaca bulan yang diluluskan.

### Uji di staging

1. Pekerja demo bermula Januari, hanya Jan–Mei diluluskan. Buka run Oktober:
   notis "Jun–Sep have no payroll run — PCB may be understated"; butang kira
   masih boleh ditekan.

---

## Batch 30 — 10 Oktober 2026 — "Paid on": hari bulan ini atau bulan berikutnya

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`. Komit: komit
yang menambah bahagian ini. **Migrasi**
`20261010150000_pay_component_pay_date_month`: satu lajur
`pay_date_month_offset` (SMALLINT, lalai 0) pada `pay_components`. `[D]`
Dijalankan di staging dengan *Migrate only* run #18 (38046073291) dari
cawangan ini SEBELUM master digerakkan: "Applying migration
`20261010150000_pay_component_pay_date_month`", kemudian "Database schema is
up to date!".

### Keputusan anda (10 Oktober 2026)

- `[D]` A1: "'Paid on' in Payroll items: add 'of this month / of the
  following month' (e.g. salary paid on the 1st of the following month, or
  the 25th of this month). The per-run override on the Pay step stays."

### Apa yang berubah

- `[D]` *Settings → Payroll items*, lajur *Paid on*: pilihan **Of this month /
  Of the following month** di sebelah hari. Label: "1st of the following
  month". Gaji pokok boleh dibayar pada bulan berikutnya (berbeza daripada "a
  month in arrears", yang tetap tidak dibenarkan untuk gaji pokok).
- `[D]` Tarikh bayar, tarikh gaji (yang melepaskan payslip), senarai bank,
  payslip dan portal pekerja mengikut bulan itu. Statutori kekal pada bulan
  run. Pilihan tarikh setiap run pada langkah Pay kekal.
- `[D]` **Ujian**: e2e baharu `payroll-pay-date-following-month` (3: gaji
  Ogos dibayar 1 September dengan potongan diambil daripadanya; payslip
  dilepaskan dengan pemindahan gaji); unit `pay-dates` +3; web
  `payrollItems` +1.

### Uji di staging

1. *Settings → Payroll items* → *Basic pay* → *Paid on*: pilih *Of the
   following month* dan *1st*. Lajur berkata "1st of the following month".
2. Run bulan ini → langkah Pay: tarikh gaji ialah 1hb bulan depan.

---

## Batch 29 — 10 Oktober 2026 — OT tertunggak dinilai seperti bulan ia dikerjakan; tarikh bayar yang sudah lepas

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
`a0e1766`. Komit: komit yang menambah bahagian ini (hash dalam laporan).
**Tiada migrasi.**

### Keputusan anda (10 Oktober 2026)

- `[D]` A3: "Overtime paid in arrears: use the rest day and rule set of the
  month the overtime was worked, not the paying month."
- `[D]` A4: "Pay date in the past: reword to 'Already paid on 1 Oct? Record
  the transfer with that date.' It must not block."

### Apa yang berubah

- `[D]` **Hari rehat bulan kerja** (`payroll.service.ts`,
  `statutory-classification.ts` `classificationOn`): setiap hari OT bulan
  lepas dinilai sebagai hari rehat atau tidak mengikut rekod statutori pekerja
  yang berkuat kuasa **pada hari itu**.
- `[D]` **Rule set bulan kerja** (`ruleSetOfWorkedMonth`): rule set tiada
  tarikh, jadi yang terpakai pada bulan itu diambil daripada slip bulan itu
  yang sudah diluluskan (terkunci): hari dan jam kadar biasa (ORP), nama rule
  set, mod (Akta atau kadar klinik) dan kadar klinik. Pendarab diambil daripada
  rule set yang sama namanya.
- `[D]` Jika bulan kerja belum diluluskan dalam Kuwick, rule set yang berkuat
  kuasa sekarang digunakan, dengan hari rehat bulan kerja.
- `[D]` **Tarikh bayar yang sudah lepas** pada langkah Pay kini berkata
  "Already paid on 1 Oct? Record the transfer with that date." Ia petunjuk
  sahaja; tarikh masih boleh diubah dan tiada apa disekat.
- `[D]` **Ujian**: e2e baharu `payroll-arrears-worked-month` (2: Sabtu
  September dibayar sebagai OT hari biasa dan Ahad sebagai hari rehat,
  kedua-duanya pada formula Akta seperti September, walaupun Oktober bertukar
  kepada hari rehat Sabtu dan kadar klinik; bulan yang belum diluluskan
  dinilai dengan rule set semasa); unit `classificationOn` +1; web
  `paymentPanel` dikemas kini.

### Andaian, dilaporkan

- `[A]` Pendarab OT tidak dibekukan dalam slip, jadi pendarab bulan kerja
  diambil daripada rule set yang sama namanya seperti sekarang.

### Uji di staging

1. Pekerja demo dengan OT tertunggak: tukar hari rehat dalam rekod statutori
   mulai bulan ini. Run bulan ini menilai OT bulan lepas mengikut hari rehat
   lama.
2. Langkah Pay pada run yang ada tarikh sudah lepas: baris berkata "Already
   paid on …? Record the transfer with that date." dan tarikh masih boleh
   diubah.

---

## Bahagian 6 — 10 Oktober 2026 — Data ujian KLINIK HIJRAA BANGI dipadam di staging

**Arahan anda:** "wipe now" (10 Oktober 2026). Skrip sekali guna
`apps/api/scripts/wipe-hijraa-bangi-test-data.mjs`, dijalankan melalui
workflow manual "Wipe Hijraa Bangi test data (one-off, manual)". Komit:
`cf2bb5b`, `1d207f9`, `a0e1766`.

### Apa yang berlaku

- `[D]` Larian kering pertama (run 38042374305) **berhenti**: cawangan itu
  ada **4** rekod pekerja, bukan 3. Yang keempat: doktor residen, status
  RESIGNED, no pekerja 1036, ada log masuk, nama bukan salah satu daripada
  tiga yang dinamakan. Tiada apa diubah.
- `[D]` Skrip diubah supaya hanya tiga yang dinamakan (DR RESIDEN + BOD,
  CLINICAL STAFF, STAFF ADMIN) dipadam; orang lain disimpan dan dilaporkan.
- `[D]` Larian kering kedua (run 38042629064) **berhenti**: satu run
  September 2026 untuk **seluruh tenant** (CALCULATED, 15 slip, semuanya
  orang cawangan lain, tiada seorang pun daripada tiga itu) dikira sebagai
  run cawangan. Skrip diubah: run seluruh tenant yang tidak membayar
  seorang pun daripada tiga itu disimpan.
- `[D]` Larian kering ketiga (run 38042960371): selamat, 160 baris. Dengan
  no 1036 sekali (run 38042962105): selamat, 165 baris. Tiada apa diubah.
- `[D]` **Dipadam** (run 38043215966, satu transaksi): 3 pekerja, 3 log
  masuk mereka, 6 run 2026 cawangan (Jan–Mei dan Okt, semuanya APPROVED),
  6 rekod lulus, 18 slip, 23 amaran, 3 senarai bayaran dengan 7 baris,
  1 rekod filing, 6 kelulusan, 43 input, 18 baris YTD, 3 gaji, 5
  klasifikasi statutori, 3 asas caruman, 3 pengakuan amaran, 2 item
  berulang, 1 tuntutan (dengan 1 lampiran, 1 peristiwa), 1 fail pekerja.
  Jumlah 160 baris.
- `[D]` **Selepas**: baris rancangan yang tinggal 0; tiga pekerja itu 0;
  run 2026 cawangan 0; kunci kelulusan hidup 2 daripada 2; satu baris
  `audit_logs` (`admin.branchTestDataWiped`). Pekerja dalam cawangan: **1**,
  iaitu no 1036 (disimpan, tidak dinamakan).
- `[D]` Kunci kelulusan tidak dilemahkan: run yang diluluskan dibatalkan
  dahulu (peralihan yang dibenarkan kunci itu sendiri); kunci rekod lulus
  dimatikan hanya di dalam transaksi skrip dan dihidupkan semula sebelum
  komit. Tiada kod, migrasi atau trigger diubah.
- `[D]` Disimpan: cawangan, majikan dan nombor pendaftaran, polisi, item
  payroll, kalendar, jadual statutori, semua data klinikal/pesakit/stok/
  kewangan, 3 cawangan lain, tenant lain, dan run September 2026 seluruh
  tenant. `audit_logs` lama tidak disentuh.

### Larian kedua: no pekerja 1036

- `[D]` Arahan anda (10 Oktober 2026): "Yes, remove employee no. 1036 too,
  same way (staging, logged, nothing else touched)."
- `[D]` Skrip yang sama, satu perubahan: nama yang tiada lagi diterima
  hanya apabila baris `audit_logs` skrip ini sendiri untuk cawangan itu
  menunjukkan larian awal telah memadamnya; jika tiada sesiapa untuk dipadam
  ia berhenti. Diuji dahulu secara tempatan (4 ujian lulus, termasuk larian
  kedua).
- `[D]` Dry run (run 38050312034): selamat, 5 baris, tiada apa di luar
  skop. Apply (run 38050433789): 1 gaji, 1 klasifikasi statutori, 1 profil
  pekerja, 1 staf, 1 log masuk pengguna. **Jumlah 5 baris.** Tiada run
  payroll disentuh (run September 2026 seluruh tenant disimpan).
- `[D]` **Selepas**: pekerja dalam cawangan **0**; run 2026 cawangan 0;
  kunci 2 daripada 2 hidup; baris `audit_logs` kedua merekod tambahan
  pemilik. Jumlah kedua-dua larian: 165 baris.

---

## Batch 28 — 10 Oktober 2026 — Pemilik memilih tarikh bayar bagi setiap run, pada langkah Pay

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 27 (`14afc50`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi** `20261010140000_payroll_run_pay_dates`: satu lajur
`pay_dates` (JSONB, boleh kosong) pada `payroll_runs`. Dijalankan di staging
dengan *Migrate only* run #17 dari cawangan pada `3d41f10` SEBELUM master
digerakkan: satu migrasi tertunggak, digunakan, 154 migrasi terkini.

### Keputusan anda (10 Oktober 2026)

- `[D]` "Pay date: the owner chooses it per run. The component's 'Paid on'
  (e.g. 15th, 1st) is only the default date within that run's month, and can
  be changed on the Pay step for each run before the listing is prepared."

### Apa yang berubah

- `[D]` **"Pay dates for this run"** pada langkah Pay (*Paying this month*):
  satu baris bagi setiap tarikh dalam rekod lulus, dengan item yang dibayar
  pada tarikh itu, jumlahnya, tarikh dalam *Payroll items*, dan pemilih
  tarikh *Pay on*. Tarikh yang diubah berkata "Changed for this run" dengan
  pautan "Back to <tarikh asal>". Tarikh yang sudah lepas diberi amaran.
- `[D]` **Untuk run ini sahaja** (`payroll-payment.service.ts`
  `choosePayDate`, `PATCH /workforce/payroll/runs/:id/payment/dates`):
  *Payroll items* kekal dengan hari mereka. Tiada amaun berubah: statutori,
  payslip dan rekod lulus kekal seperti diluluskan; hanya tarikh pemindahan
  berubah. Disimpan pada run (`pay_dates`), diaudit
  (`payrollPayment.payDateChosen`).
- `[D]` **Dua tarikh pada satu hari ialah satu pemindahan**, dan dipisahkan
  semula dengan memilih tarikh asal.
- `[D]` **Dikunci apabila senarai disediakan**: selepas *Prepare the payment
  listings*, tarikh itu kekal. Run yang PAID tidak boleh diubah. Hanya run
  APPROVED, oleh orang yang boleh menyediakan senarai (`hr.payroll.export.bank`).
- `[D]` **Yang mengikut tarikh pilihan**: senarai bank bagi setiap tarikh,
  tarikh gaji (yang melepaskan payslip kepada pekerja), tarikh tuntutan
  dibayar, payslip (*Paid on* setiap item dan bahagian pembayaran), dan
  portal pekerja.
- `[D]` **Ujian**: e2e baharu `payroll-run-pay-dates` (6); unit
  `pay-dates` +3 dan `payroll-payment-schedule` +2; web `paymentPanel` +2.

### Andaian, dilaporkan

- `[A]` Tarikh pilihan mesti dalam bulan run atau bulan berikutnya (contoh run
  Ogos: 1 Ogos hingga 30 September). Ini menangkap tahun yang tersalah taip.
- `[A]` Pilihan tarikh kekal pada run jika run dibuka semula dan diluluskan
  semula; tarikh yang tiada lagi dalam rekod baharu diabaikan.
- `[A]` Semua tarikh dikunci serentak kerana *Prepare* menyediakan senarai
  bagi setiap tarikh sekali gus.

### Uji di staging (ikut urutan)

1. Run demo yang APPROVED tetapi senarai belum disediakan → *Paying this
   month*: bahagian "Pay dates for this run" dengan tarikh 1hb, 15hb, 30hb.
2. Tukar tarikh 1hb kepada 28hb → baris berkata "Changed for this run";
   notis atas menunjukkan 28hb. Buka payslip pekerja demo: *Paid on* yuran
   pengarah ialah 28hb.
3. Klik "Back to 1 …" → kembali ke tarikh asal.
4. *Prepare the payment listings* → tarikh kini "listing prepared" dan tiada
   pemilih.
5. *Settings → Payroll items*: hari bayar item tidak berubah.

---

## Batch 27 — 10 Oktober 2026 — Item tertunggak sebulan masuk run bulan berikutnya; tarikh bayar dalam bulan run

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 26 (`7d3d9ba`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Tiada migrasi**: lajur `pay_month_offset` yang sedia ada kini
bermaksud "sebulan tertunggak" (1) dan bukan lagi "dibayar bulan depan".

### Keputusan anda (10 Oktober 2026)

- `[D]` "September's overtime, locum and director's fee go INTO THE OCTOBER
  RUN — counted in October's statutory, labelled 'earned September' (same as
  the existing earned-in labels). Do not shift them a second month."
- `[D]` "The component's 'Paid on' (e.g. 15th, 1st) is only the default date
  within that run's month, and can be changed on the Pay step for each run
  before the listing is prepared." Bahagian kedua (tukar pada langkah Pay)
  ialah Batch 28.

### Apa yang berubah

- `[D]` **Setiap tarikh bayar kini dalam bulan run itu sendiri**
  (`pay-dates.ts`): run Oktober membayar yuran pengarah pada 1 Okt, OT dan
  tuntutan pada 15 Okt, gaji pada 30 Okt. Tiada lagi "bulan depan".
- `[D]` **"A month in arrears"** di *Settings → Payroll items*, lajur *Paid
  on*: suis di sebelah hari. Label lajur: "15th · a month in arrears". Gaji
  pokok tidak boleh tertunggak (ditolak). Ditulis pada setiap versi item,
  seperti hari bayar.
- `[D]` **Overtime tertunggak** (`payroll.service.ts`
  `unpaidDaysOfLastMonth`, `overtime-pricing.ts` `combinePricing`): run
  Oktober membayar OT, gaji hari rehat dan cuti umum bulan September, dikira
  dalam statutori Oktober, berlabel "Overtime (September 2026)" seperti label
  earned-in sedia ada, dan **dinilai dengan gaji September** (bukan gaji
  Oktober jika ada kenaikan). OT Oktober menunggu run November.
- `[D]` **Tidak dibayar dua kali, tidak hilang**: hari yang sudah dibawa oleh
  run bulan lain tidak dibayar semula, jadi menghidupkan tertunggak selamat.
  Tanpa tertunggak, run masih mengambil hari bulan lepas yang belum dibayar
  oleh mana-mana run — contohnya OT yang diluluskan selepas bulan lepas
  diluluskan, atau bulan tertunggak dimatikan — tetapi hanya jika bulan lepas
  dijalankan dalam Kuwick untuk pekerja itu.
- `[D]` **Item yang dikunci dengan tangan** (Locum fee, Director's fee) yang
  tertunggak: baris tanpa bulan dianggap bulan lepas ("earned September"). Di
  laci input, *Earned in* diisi bulan lepas apabila item tertunggak dipilih;
  boleh diubah atau dikosongkan.
- `[D]` Rekod lulus format 5 merekod hari bayar dan "tertunggak" secara
  berasingan. Rekod format 4 kekal seperti diluluskan.
- `[D]` **Ujian**: e2e baharu `payroll-arrears` (5: OT bulan sendiri tanpa
  tertunggak; hidupkan tertunggak tanpa bayar dua kali; OT Oktober dalam run
  November pada kadar gaji Oktober RM3,000 walaupun gaji November RM3,600;
  matikan tertunggak tanpa kehilangan OT November; item tangan tertunggak
  dianggap bulan lepas); `payroll-pay-dates` dan `pay-component-pay-date`
  dikemas kini; unit `pay-dates` ditulis semula; web `payrollItems` +1 dan
  `payrollInputsDrawer` +1.

### Andaian, dilaporkan

- `[A]` OT tertunggak menggunakan hari rehat dan rule set pekerja pada bulan
  run (bukan bulan kerja) — hanya gaji yang diambil daripada bulan kerja.
- `[A]` Tanpa tertunggak, run mengambil OT bulan lepas yang belum dibayar.
  Ini perubahan kecil: sebelum ini OT yang diluluskan lewat tidak pernah
  dibayar secara automatik.
- `[A]` Tarikh bayar 1hb untuk run yang diluluskan pada hujung bulan sudah
  lepas; pemilik akan mengubahnya pada langkah Pay (Batch 28).

### Uji di staging (ikut urutan)

1. *Settings → Payroll items*: Overtime, Locum fee → **15th** dengan **A
   month in arrears**; Director's fee → **1st** dengan **A month in
   arrears**; Housecall, Claim reimbursement, Panel claim → **15th**.
2. Pekerja demo dengan OT diluluskan pada bulan lepas: run bulan ini
   menunjukkan baris "Overtime (<bulan lepas>)".
3. Laci input pada run bulan ini: pilih *Director's fee*; *Earned in* terisi
   bulan lepas.
4. *Paying this month*: tarikh 1hb, 15hb dan 30hb semuanya dalam bulan run.

---

## Batch 26 — 10 Oktober 2026 — Asas levi HRD kembali kepada takrif Akta PSMB secara lalai

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 25 (`7e649b8`). Komit: `7d3d9ba`; migrasi dijalankan di staging
dengan *Migrate only* run #16 sebelum master dimajukan, status selepas
"Database schema is up to date!". **Migrasi:
`20261010130000_hrd_levy_base_default_psmb`** — lajur
`hrd_levy_base` pada `legal_employers` digugurkan dan ditambah semula dengan
lalai `BASIC_PLUS_FIXED_ALLOWANCES`, dalam satu transaksi. Dijalankan di
staging dengan *Migrate only* dari cawangan ini **sebelum** master dimajukan.

### Keputusan anda (10 Oktober 2026)

- `[D]` "HRD levy base: revert the default to follow the PSMB Act (basic +
  allowances marked HRD). Keep 'Basic salary only' as an option."

### Apa yang berubah

- `[D]` Lalai asas levi HRD kini **Basic + allowances marked HRD (PSMB
  Act)**: gaji pokok tolak cuti tanpa gaji, campur setiap elaun yang suis
  HRD-nya hidup di *Payroll items*. *Basic salary only* kekal sebagai pilihan.
- `[D]` **Setiap majikan sedia ada** berpindah ke lalai baharu. Tiada majikan
  yang memilih *Basic salary only*; itu hanya lalai lajur selama kira-kira
  sejam di staging.
- `[D]` Kenapa gugur dan tambah semula, bukan `UPDATE`: setiap jadual ialah
  FORCE ROW LEVEL SECURITY, dan `UPDATE` oleh peranan migrasi tanpa konteks
  tenant boleh tidak mengena sebarang baris secara senyap. DDL tidak ditapis
  oleh row security, dan transaksi bermakna tiada permintaan melihat jadual
  tanpa lajur itu. Diuji pada pangkalan data tempatan: 2 majikan
  `BASIC_ONLY` menjadi `BASIC_PLUS_FIXED_ALLOWANCES`.
- `[D]` Penerangan lajur **HRD** di *Payroll items* dan baris majikan
  ("levy on basic + allowances marked HRD") dikemas kini.
- `[D]` **Ujian**: e2e `payroll-hrd-base-and-zakat` kini bermula pada RM85.00
  (RM8,000 + elaun RM500) dan RM80.00 selepas memilih *Basic salary only*;
  web `legalEmployersPage` bermula pada takrif Akta.

### Uji di staging

1. *Settings → Company & statutory → Edit*: **HRD levy base** = *Basic +
   allowances marked HRD (PSMB Act)*.
2. Bulan payroll bagi majikan berdaftar dengan pekerja demo yang ada elaun
   bertanda HRD: levi = 1% daripada gaji pokok campur elaun itu.

---

## Batch 25 — 10 Oktober 2026 — Zakat melalui payroll, dan asas levi HRD (Bahagian 4)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 24 (`b555678`). Komit: `7e649b8`; migrasi dijalankan di staging
dengan *Migrate only* run #15 sebelum master dimajukan, status selepas
"Database schema is up to date!". **Migrasi:
`20261010120000_legal_employer_hrd_base_and_zakat`** —
satu jenis enum baharu `HrdLevyBase` dan dua lajur pada `legal_employers`
(`hrd_levy_base` lalai `BASIC_ONLY`, `zakat_through_payroll` lalai `false`);
tiada pernyataan data, tiada jadual baharu. Dijalankan di staging dengan
*Migrate only* dari cawangan ini **sebelum** master dimajukan.

### Perubahan angka, dilaporkan

- `[D]` **Levi HRD sebelum ini** dikira atas gaji pokok tolak cuti tanpa gaji
  **campur** setiap elaun yang suis HRD-nya hidup di *Payroll items* (item
  *Allowance* standard hidup secara lalai). Itu takrif "wages" Akta PSMB.
  Arahan anda menjadikan **Basic salary only** sebagai lalai, jadi bagi majikan
  sedia ada yang membayar elaun bertanda HRD, levi dari pengiraan seterusnya
  akan **lebih rendah**. Bulan yang sudah diluluskan tidak berubah.
  `[A]` Semak dengan HRD Corp; jika pendaftaran anda mengira elaun tetap
  sebagai gaji, pilih *Basic + fixed allowances*.
- `[D]` **Zakat**: Kuwick sudah lama memotong item *Zakat* dan menolaknya
  daripada PCB. Kini ia hanya berlaku apabila tetapan dihidupkan (lalai
  mati). Pekerja yang ada item Zakat ketika tetapan mati: bulan itu
  **disekat** (`ZAKAT_THROUGH_PAYROLL_OFF`), bukan dipotong atau diabaikan
  secara senyap. `[A]` Jika mana-mana klinik di production sudah memotong
  zakat melalui item Zakat, hidupkan tetapan itu sebelum run seterusnya.

### Apa yang berubah

- `[D]` *Settings → Company & statutory → Edit*: **HRD levy base** (*Basic
  salary only*, lalai, atau *Basic + fixed allowances*) dan suis **Deduct
  zakat through payroll** (lalai mati), dengan penerangan di bawah setiap
  satu. Baris majikan berdaftar menunjukkan "levy on basic salary only".
- `[D]` **Levi atas gaji pokok sahaja** (`basicOnlyHrdCents`): gaji pokok
  tolak cuti tanpa gaji; tiada elaun, apa pun suis itemnya. Lajur **HRD** di
  *Payroll items* kini ada penerangan bahawa suis itu hanya dikira jika asas
  levi majikan ialah *Basic + fixed allowances*.
- `[D]` **Zakat hidup**: jumlah bulanan setiap pekerja ialah item berulang
  *Zakat* pada rekod mereka (*Employment & salary → Recurring items*), dipotong
  daripada gaji bersih dan ditolak daripada PCB bulan itu, ringgit untuk
  ringgit selagi ada PCB. **Zakat mati**: item Zakat tidak boleh ditambah
  (mesej menyuruh hidupkan tetapan dahulu). Zakat yang dibayar sendiri
  melalui TP1 tidak berubah.
- `[D]` **Ujian**: API unit +1 (`basicOnlyHrdCents`), e2e +5
  (`payroll-hrd-base-and-zakat`: RM80.00 atas RM8,000, RM85.00 dengan elaun
  RM500, item Zakat ditolak ketika mati, PCB turun RM100 dan gaji bersih kekal
  ketika hidup, bulan disekat bila dimatikan semula), web +1
  (`legalEmployersPage`). Ujian *synthetic month* kini menghidupkan zakat
  bagi majikannya kerana pelakonnya membayar zakat melalui payroll.

### Uji di staging (ikut urutan)

1. *Settings → Company & statutory → Edit* majikan: **HRD levy base** =
   *Basic salary only*, **Deduct zakat through payroll** mati.
2. Bulan payroll bagi majikan berdaftar s.14 dengan pekerja demo yang ada
   item *Allowance*: levi = 1% gaji pokok. Tukar kepada *Basic + fixed
   allowances*, kira semula: levi termasuk elaun.
3. Cuba tambah item berulang *Zakat* pada pekerja demo: ditolak dengan mesej.
4. Hidupkan zakat, tambah *Zakat* RM100 sebulan, kira semula: baris Zakat
   pada payslip, PCB turun RM100, gaji bersih sama.
5. Matikan zakat, kira semula: sekatan **Zakat on record, not deducted**.

---

## Batch 24 — 10 Oktober 2026 — Bulan separa: hari kalendar atau hari bekerja (Bahagian 3)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 23 (`0a2a92f`). Komit: `b555678`. **Migrasi:
`20261010110000_payroll_policy_part_month_basis`** — satu lajur
`part_month_basis` pada `payroll_policies` (lalai `CALENDAR_DAYS`) dan satu
semakan (hanya `CALENDAR_DAYS` atau `WORKING_DAYS`); tiada pernyataan data,
tiada jadual baharu. Dijalankan di staging dengan *Migrate only* run #14 dari
cawangan ini **sebelum** master dimajukan; status selepas: "Database schema
is up to date!".

### Percanggahan dengan kod, dilaporkan

- `[D]` Kod sebelum ini **sengaja membuang** pilihan pembahagi bulan separa,
  dengan sebab bertulis dalam `schema.prisma` (PayrollPolicy) dan
  `upsert-payroll-policy.dto.ts`: s.18A Akta Kerja menetapkan bulan yang tidak
  lengkap dikira dengan **hari kalendar** (gaji × hari bekerja ÷ hari dalam
  bulan), jadi pilihan lain "is a choice the law does not give". Permintaan
  anda menambahnya semula. Saya ikut permintaan anda, dengan tiga pengaman:
  lalai kekal hari kalendar (s.18A); pilihan *Working days* dicatat dalam
  audit; dan setiap bulan yang hari bekerja membayar **kurang** daripada angka
  s.18A, review menamakan pekerja itu dan beza wangnya.
- `[A]` Cadangan saya: kekalkan *Calendar days* melainkan kontrak pekerja
  memang menyebut hari bekerja.

### Apa yang berubah

- `[D]` **Settings → Payroll policies → rule set → Part-month proration**:
  *Calendar days (Employment Act s.18A)* (lalai) atau *Working days*.
  Penerangan di bawahnya menunjukkan contoh anda: RM1,800 × 11/31 =
  RM638.71. *Unpaid leave keeps its own divisor: the days in the month.*
  Senarai rule set menunjukkan "part months by working days" bila dipilih.
- `[D]` **Hari bekerja** (`proration.ts` `workingWeek`, `partMonthPay`):
  gaji × hari bekerja semasa bekerja ÷ hari bekerja dalam bulan, dikira
  daripada minggu kerja pekerja itu sendiri (5, 5.5 atau 6 hari pada rekod
  pekerja) dan hari rehatnya. Tiada angka tetap.
  `[A]` Pada minggu 5 hari, hari sebelum hari rehat juga cuti; pada minggu
  5.5 hari, hari itu dikira separuh. Cuti umum dikira sebagai hari bekerja
  biasa.
- `[D]` Pekerja tanpa minggu kerja tetap pada rekod (tiada 5/5.5/6, atau hari
  rehat berubah-ubah) dibayar dengan hari kalendar, dan baris *Part of the
  month only* menyebut sebabnya.
- `[D]` Amaran baharu **Part month below the Act’s calendar days**
  (`PART_MONTH_BELOW_STATUTORY`, WARNING, tidak menyekat): contohnya pekerja
  yang berhenti pada hari Ahad 4 Oktober dibayar RM200.00 dengan hari
  bekerja, sedangkan s.18A memberi RM232.26 — kurang RM32.26.
- `[D]` **Cuti tanpa gaji tidak berubah**: masih gaji ÷ hari dalam bulan.
- `[D]` Ayat lama di halaman yang berkata bulan separa "not the clinic’s to
  choose" telah dibetulkan.
- `[D]` **Ujian**: API unit +6 (`proration`), e2e +3
  (`payroll-part-month-basis`: 638.71 kalendar, 666.67 hari bekerja, 200.00
  dengan amaran, pekerja tanpa minggu kerja, FIXED_DAYS ditolak), web +1
  (`payrollPartMonth`).

### Uji di staging (ikut urutan)

1. *Settings → Payroll policies* → *Edit* rule set lalai: medan
   **Part-month proration** = *Calendar days (Employment Act s.18A)*.
2. Pekerja demo yang mula kerja pada 21 haribulan dengan gaji RM1,800: bulan
   itu membayar RM638.71 (11/31).
3. Tukar kepada **Working days**, simpan, kira semula bulan itu: pekerja
   minggu 6 hari dengan Ahad sebagai hari rehat dibayar RM666.67 (10/27).
4. Pekerja yang berhenti pada hari rehat: review menunjukkan **Part month
   below the Act’s calendar days** dengan beza wangnya.

---

## Batch 23 — 10 Oktober 2026 — Satu bulan payroll, tiga tarikh bayar (Bahagian 1)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 22 (`5348779`). Komit: `0a2a92f`. **Migrasi:
`20261010100000_payment_batch_pay_date`** — satu lajur boleh-null `pay_date`
pada `payroll_payment_batches`; tiada pernyataan data, tiada jadual baharu.
Dijalankan di staging dengan *Migrate only* run #13 dari cawangan ini
**sebelum** master dimajukan; status selepas: "Database schema is up to
date!". **Tiada logik pengiraan statutori diubah**:
EPF, SOCSO, EIS, PCB dan levi HRD masih dikira atas seluruh bulan, dan payslip
masih satu bagi setiap bulan; hanya bayaran yang dipecah.

### Apa yang berubah

- `[D]` **Rekod lulus membekukan tarikh bayar** (`pay-dates.ts`
  `splitByPayDate`, snapshot format 4): tarikh setiap item, tarikh pada
  setiap baris pendapatan, dan berapa setiap orang dibayar pada setiap tarikh.
  Setiap pendapatan pergi ke tarikh itemnya. Semua yang ditolak bulan itu
  (statutori, cuti tanpa gaji, potongan selepas statutori) diambil daripada
  **bayaran gaji dahulu** (tarikh item *Basic*); jika tidak cukup, bakinya
  daripada tarikh lain mengikut urutan. Jumlah semua tarikh mesti sama dengan
  gaji bersih hingga ke sen; pengesahan rekod menyemaknya
  (`SNAPSHOT_PAYMENTS_VS_NET`).
- `[D]` ***Paying this month*** (`PaymentPanel.tsx`): notis "This month is
  paid on 3 dates: 30 Oct 2026 RM… · 1 Nov 2026 RM… · 15 Nov 2026 RM…", satu
  senarai bayaran dan satu butang **Record the transfer** bagi setiap tarikh,
  dan tarikh gaji ditanda "· the salary". CSV dimuat turun bagi satu tarikh
  (`…-paid-2026-11-15-batchN.csv`, baris pertama menyebut tarikhnya). Pada
  telefon, tag status kini berbalut dan tidak terpotong.
- `[D]` **Status run**: kekal APPROVED sehingga pemindahan terakhir direkod,
  kemudian PAID. **Payslip sampai ke portal pekerja apabila pemindahan gaji
  direkod** (`payslip-release.ts`), bukan menunggu tarikh 15hb. Tuntutan
  pekerja ditanda dibayar pada tarikh item tuntutan.
- `[D]` **Payslip** (cetak, PDF, portal): setiap pendapatan dengan tarikh
  bayarnya, dan bahagian **When it is paid**: setiap tarikh, jumlahnya, dan
  "paid" (tarikh sebenar) atau "due". Bulan yang dibayar pada satu tarikh
  kelihatan seperti dahulu.
- `[D]` **Buka semula**: bulan yang sudah ada mana-mana pemindahan direkod
  ditolak (409, "A transfer for this month was recorded on …"). Bulan yang
  dibuka semula sebelum itu: senarai bayarannya ditarik balik (SUPERSEDED,
  disimpan), supaya tiada senarai dengan angka lama atau tarikh lama yang
  boleh dibayar. Senarai bagi tarikh yang tidak lagi dibayar juga ditarik
  balik semasa *Prepare*.
- `[D]` **Laporan *Payment status*** menunjukkan satu blok bagi setiap tarikh.
  **Suapan Finance** (`/workforce/payroll/finance/liabilities`) menganggap
  bulan itu dibayar hanya apabila semua pemindahan direkod ("1 of the 3
  transfers … are recorded … Treat the rest of the net pay liability as
  outstanding"), dengan senarai `transfers` bagi setiap tarikh.
- `[D]` Rekod yang diluluskan sebelum batch ini: satu senarai dan satu
  pemindahan, tepat seperti dahulu.
- `[D]` **Ujian**: API unit +9 (`pay-dates` +5, `payroll-payment-schedule`
  +3, `payroll-snapshot` +1), e2e +5 (`payroll-pay-dates`: pecahan, satu
  senarai bagi setiap tarikh, muat turun, buka semula, rekod dan laporan),
  web +2 (`paymentPanel`).
- `[D]` **Semakan pelayar** (klinik UAT sintetik, Oktober 2026, pekerja demo
  sahaja): 30 Okt RM43,684.87 untuk 8 orang, 1 Nov RM1,000.00 untuk 1 orang,
  15 Nov RM835.00 untuk 2 orang. Payslip cetak Dr Meera Kaur (demo): gaji
  bersih 10,647.60 = 8,897.60 + 1,000.00 + 750.00. Portal telefon Puteri
  Balqis (demo): "15 Nov 2026 · due RM 85.00". Tiada skrol mendatar pada
  telefon.

### Uji di staging (ikut urutan)

1. *Settings → Payroll items*, lajur **Paid on**: Overtime, Locum fee,
   Housecall, Claim reimbursement dan Panel claim → **15th, next month**;
   Director's fee → **1st, next month** (jika belum dibuat selepas Batch 22).
2. *Payroll* → bulan baharu → *Work out* → *Approve*.
3. Langkah *Complete* → *Paying this month*: notis tiga tarikh. Tekan
   **Prepare the payment listings**; tiga blok muncul, 30hb bertanda "the
   salary".
4. Muat turun CSV bagi 15hb; semak nama fail dan jumlahnya.
5. **Record the transfer** pada blok 30hb. Log masuk sebagai pekerja: payslip
   bulan itu kini kelihatan, dengan **When it is paid**.
6. Cuba **Reopen** bulan itu: ditolak, kerana wang sudah keluar.
7. Rekod blok 1hb dan 15hb: run menjadi **PAID**. *Reports → Payment
   status* menunjukkan tiga blok.

### Keputusan terbuka

- `[A]` **Tarikh gaji ialah tarikh item *Basic***, dan semua potongan bulan
  itu diambil daripada bayaran gaji dahulu. Jika klinik mahu potongan
  tertentu (contohnya *Hutang medical claim*) diambil daripada bayaran 15hb,
  beritahu: itu peraturan berasingan bagi setiap potongan.
- `[A]` Tafsiran "1 month in arrears" daripada Batch 22 kekal: dibayar pada
  bulan selepas bulan payroll, dikira daripada rekod bulan itu sendiri.
- `[A]` *Date the money left* dalam dialog rakaman bermula pada tarikh bayar
  jika tarikh itu sudah lepas, atau hari ini jika belum.

---

## Batch 22 — 10 Oktober 2026 — Settings: tarikh bayar bagi setiap item, dan item klinik yang belum ada (Bahagian 2, dan asas Bahagian 1)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 21 (`bc85fe7`). Komit: `5348779`. **Migrasi:
`20261010090000_pay_component_pay_dates`** — dua lajur
dengan nilai lalai pada `pay_components` (`pay_day` 30, `pay_month_offset` 0)
dan dua semakan julat; tiada pernyataan data, tiada jadual baharu. Dijalankan
di staging dengan *Migrate only* run #12 dari cawangan ini **sebelum** master
dimajukan; status selepas: "Database schema is up to date!". **Tiada logik
pengiraan statutori diubah.**

### Apa yang berubah

- `[D]` **Tarikh bayar bagi setiap item** (`pay-dates.ts`,
  `pay-component.service.ts`, `PayDateCell.tsx`): lajur baharu **Paid on**
  pada *Settings → Payroll items*. Satu tekan untuk "30th", "1st, next month"
  atau "15th, next month", atau mana-mana hari 1–31 "of the payroll month" /
  "of the next month". Hari yang tiada dalam bulan dibayar pada hari
  terakhirnya (30hb pada Februari → 28/29 Feb). Pembayaran, bukan rawatan
  statutori: disimpan terus tanpa tarikh berkuat kuasa atau sebab, ditulis
  pada **setiap versi** item itu (`PATCH /workforce/pay-components/:code/pay-date`),
  dan diaudit (`payComponent.payDateSet`). Perubahan rawatan yang membuat
  versi baharu membawa tarikh bayar bersama. Potongan tiada tarikh sendiri:
  "From the salary payment" (pelayan menolak dengan 400).
- `[D]` Semua item sedia ada bermula pada **30hb bulan payroll** — satu
  tarikh untuk seluruh bulan, jadi setiap run, senarai bayaran dan angka
  kekal seperti sebelum ini sehingga klinik menukar tarikh. Pemisahan bayaran
  mengikut tarikh ialah Batch 23.
- `[D]` **Item standard baharu** (`pay-component-catalogue.ts`), mengikut
  jadual anda sebagai kedudukan permulaan (DRAFT, belum disahkan, seperti
  semua baris lain): Night incentive, Marketing, Incentive procedure (BOD),
  Incentive procedure (resident), Housecall — EPF/SOCSO/EIS/PCB ya, HRD
  tidak; Panel claim, Refund medical checkup — tuntutan, tiada caruman dan
  tidak bercukai; Hutang medical claim / overpaid, Medical checkup — potongan
  selepas statutori (NET_ONLY). Ditambah melalui butang *Add N standard
  items* yang sedia ada.
- `[D]` Item standard tidak ditawarkan lagi jika klinik sudah membuatnya
  dengan tangan di bawah kod lain tetapi **nama yang sama** (contohnya
  "Housecall" sebagai `HOUSE_CALL`), supaya tiada pendua.
- `[D]` **Ujian**: API unit +3 (`pay-dates`), e2e +5
  (`pay-component-pay-date`), web +2 (`payrollItems`).

### Uji di staging (ikut urutan)

1. *Settings → Payroll items*: lajur **Paid on** menunjukkan "30th" untuk
   semua item; potongan menunjukkan "From the salary payment".
2. Tekan "30th" pada *Overtime* → **15th, next month**. Lakukan sama untuk
   Locum fee, Housecall, Claim reimbursement (*Other claim*) dan Panel claim;
   *Director's fee* → **1st, next month**.
3. Jika butang *Add N standard items* muncul, tekan untuk menambah item
   klinik yang belum ada; semak suisnya.

### Keputusan terbuka

- `[A]` Tafsiran "1 month in arrears": **dibayar pada bulan selepas bulan
  payroll** (Overtime/Locum pada 15hb bulan berikutnya, BOD pada 1hb bulan
  berikutnya). Angka bulan itu masih dikira daripada rekod bulan itu sendiri
  (contohnya OT Oktober daripada kehadiran Oktober). Jika maksud anda ialah
  run Oktober perlu mengira OT **September**, itu mengubah bulan rekod yang
  dibaca oleh pengiraan; beritahu dan ia boleh ditambah sebagai tetapan item.
- `[A]` Item standard sedia ada tidak diubah suisnya oleh batch ini. Mengikut
  jadual anda, yang berbeza daripada lalai Kuwick ialah: Bonus (SOCSO/EIS
  tidak), Locum fee (EPF/SOCSO/EIS ya), Incentive (bukan *additional
  remuneration*). Tukar di *Payroll items* dengan sebab dan bulan berkuat
  kuasa jika belum.
- `[A]` Housecall dan Panel claim bermula pada 30hb seperti item lain; jadual
  anda meletakkannya pada 15hb, jadi tetapkan di lajur *Paid on* (langkah 2).

---

## Batch 21 — 10 Oktober 2026 — CI: ujian pelayar hijau semula (Bahagian 5)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 20 (`c22584c`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada kod aplikasi diubah** — `ci.yml` sahaja.

### Punca

- `[D]` Kerja *golden path (E2E)* dalam CI merah pada setiap push ke master
  sejak sekurang-kurangnya 17 September (run 397 hingga 436). Pada run 436:
  1 gagal, 1 *flaky*, 2 dilangkau, 102 lulus.
- `[D]` Yang gagal: `e2e/admin-hr.spec.ts:160` "the seeded month reads as
  what it is…", yang menunggu cip **Paid** pada bulan yang di-seed. Bulan
  berbayar itu hanya dibuat oleh `prisma/seed-hr-uat.ts`, yang memandu API
  yang sedang berjalan (cipta, kira, lulus, sediakan bayaran, rekod dibayar).
  Gate tempatan menjalankannya; CI tidak pernah menjalankannya.

### Apa yang berubah

- `[D]` `ci.yml`: langkah baharu **Seed the HR world through the API**
  selepas API dan web hidup dan kedua-dua ujian asap, sebelum Playwright,
  dengan `KUWICK_HR_UAT_SKIP_BASE=yes` (klinik admin sudah di-seed oleh
  langkah sebelumnya) dan kata laluan E2E CI.
- `[D]` Disahkan secara tempatan dengan urutan CI yang sama (seed asas →
  `seed-admin-uat.ts` → bina → API dan web → seed HR melalui API →
  Playwright): **104 lulus, 2 dilangkau, 0 gagal**. Seed HR membayar Julai,
  Ogos dan September 2026.

### Keputusan terbuka

- `[D]` `e2e/appointment-module.spec.ts:519` (pautan token membatalkan
  temujanji) *flaky* dalam CI: gagal sekali, lulus pada ulangan, lulus
  setiap kali secara tempatan. Ia tidak memerahkan kerja (Playwright
  menganggap *flaky* sebagai lulus). Artifak CI (tangkapan skrin, jejak)
  tidak dapat dimuat turun dari bekas ini kerana polisi rangkaian, jadi
  puncanya belum diketahui.

---

## Batch 20 — 6 Oktober 2026 — Review: satu kad bagi setiap jenis, tiga bahagian, satu kiraan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 19 (`fd3a887`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada logik pengiraan statutori diubah** — hanya
cara amaran disimpan selepas diakui, dikira dan dipaparkan. Penemuan UAT,
bahagian C, item 13–17.

### Apa yang berubah

- `[D]` **C13 — satu kad bagi setiap jenis** (`PayrollExceptionCentre.tsx`):
  baris dikumpul mengikut jenis dalam setiap bahagian, contohnya satu kad
  *EPF on the employer-selected basis · 3 staff: A, B, C*. Amaran polisi
  (kini hanya `EPF_BASIS_DISCREPANCY`, ditanda `acknowledgedFor: 'YEAR'`
  dalam katalog) mendapat satu butang **Acknowledge for 2026** (tahun bulan
  run). Butang memanggil laluan baharu
  `PATCH /workforce/payroll/runs/:id/exceptions/acknowledge` `{ code, reason }`:
  setiap baris terbuka jenis itu diakui satu persatu dalam satu transaksi —
  audit yang sama dan rekod tahunan yang sama seperti mengakui seorang demi
  seorang. Tiada baris terbuka → 404; sebab kurang 5 aksara → 400. Butiran
  setiap orang di bawah **Details** (tertutup).
- `[D]` **C14 — tiga bahagian**: *Needs action* (blocker dan amaran yang
  belum diakui), *For information* (baris INFO, dan baris yang dibawa dari
  bulan lepas sebagai satu kad — notis berasingan di atas Review dibuang) dan
  *Done* (yang telah diakui, tertutup dengan *Show/Hide*).
- `[D]` **C15 — rupa yang sama sebelum dan selepas kira semula**
  (`payroll.service.ts`): pengiraan menulis semula baris amaran setiap kali;
  kini amaran yang kembali SAMA (kod, orang dan ayat yang sama) mengekalkan
  siapa mengakuinya, sebab dan tarikh. Amaran EPF yang diakui untuk tahun itu
  kini ditulis sebagai baris `EPF_BASIS_DISCREPANCY` yang sama, sudah diakui
  (orang, sebab dan tarikh dari rekod tahunan), bukan baris INFO
  `EPF_BASIS_ACKNOWLEDGED` yang lain rupa. Kod lama kekal dalam katalog untuk
  baris yang ditulis sebelum ini (dipaparkan dalam *Done*). Satu ayat untuk
  semua: *Acknowledged for 2026 by … on 6 Oct 2026: "sebab"*.
- `[D]` **C16 — satu kiraan**: pengepala "N need action", kaki "N need
  action. B of them block approval." atau "Nothing needs action.", dan ayat
  gate pelayan (dipaparkan pada langkah *Approve*) "N need action. None of
  them blocks approval." — semuanya mengira baris yang sama: blocker yang
  masih berdiri + amaran yang belum diakui (`approvalGate().needAction`
  baharu). Kiraan "to check" pada grid, senarai semak *Attendance and leave
  are settled* dan `worthALook` tidak lagi mengira amaran yang sudah diakui.
- `[D]` **C17 — teks pendek**: setiap 35 kod dalam katalog mendapat tajuk
  pendek (`title`, contohnya "Missing clock-in or clock-out", "Monthly tax
  (PCB) missing"); sebab, akibat dan "What to do" di bawah **Details**.
- `[D]` **Susunan nama dalam kad**: dalam setiap jenis, orang disusun
  mengikut susunan pekerja yang satu (`employee-order.ts`). Semasa ujian
  skrin, "3 staff: A, B, C" bertukar susunan selepas kira semula kerana
  pangkalan data memulangkan baris yang sama jenis dalam sebarang susunan.
- `[D]` **Ujian**: API unit +2 (tajuk katalog dan polisi tahunan; kiraan
  `needAction`) dan satu dikemas kini (ayat gate); e2e: amaran EPF kekal
  diakui selepas kira semula dan pada bulan berikutnya, butang polisi
  (`{ acknowledged: 1 }`, 404 bila tiada, 400 bila sebab pendek), amaran HRD
  kekal diakui selepas kira semula, nama dalam setiap jenis mengikut susunan
  pekerja (gagal tanpa susunan baharu, lulus dengannya); web +7
  (`payrollExceptionCentre.test.tsx`).
- `[D]` **Dokumen**: `KUWICK_MANAGEMENT_A_TO_Z_USER_UAT_GUIDE.md` (ayat gate,
  PAY-03, PAY-04) dan `HR_UAT_CHECKLIST.md` (7c, 7i, 8) mengikut skrin baharu.
- `[D]` **Semakan skrin tempatan** (klinik UAT sintetik, Oktober, Contoh
  Central, tiga pekerja demo pada EPF gaji pokok sahaja): satu kad EPF untuk
  3 staff; selepas **Acknowledge for 2026** pengepala dan kaki turun bersama
  dari 7 kepada 4 *need action*; kad dalam *Done* membaca ayat yang sama
  selepas kira semula; lebar telefon tanpa skrol sisi.

### Uji di staging (ikut urutan)

1. Bulan dengan dua atau lebih pekerja pada asas EPF pilihan majikan →
   *Review*: satu kad *EPF on the employer-selected basis · N staff*, satu
   butang **Acknowledge for 2026**; **Details** menunjukkan setiap orang.
2. Tekan butang, beri satu sebab → kad berpindah ke *Done* (tekan *Show*):
   "Acknowledged for 2026 by … on …". Pengepala dan kaki menyebut nombor
   *need action* yang sama.
3. Kembali ke grid, ubah satu angka (bulan dikira semula) → *Review*: kad
   yang diakui masih dalam *Done* dengan ayat yang sama.
4. Bulan dengan baris dibawa dari bulan lepas → kadnya dalam *For
   information*, bukan notis berasingan.
5. Langkah *Approve*: ayat atas butang menyebut nombor yang sama dengan
   *Review*.

### Keputusan terbuka

- `[A]` Amaran yang ayatnya berubah selepas kira semula (contohnya jam OT
  belum diluluskan bertambah) ditanya semula — sengaja: pengakuan dibuat
  untuk apa yang ia katakan pada hari itu.
- `[A]` Hanya asas EPF dianggap polisi tahunan dengan satu butang. Amaran
  lain untuk beberapa orang (contohnya *Missing clock-in or clock-out*) satu
  kad, tetapi diakui seorang demi seorang dalam *Details*, kerana setiap satu
  fakta bulan itu. Cadangan: tambah jenis lain sebagai polisi hanya bila
  anda memintanya.
- `[A]` Run yang sudah diluluskan dibekukan dengan baris lamanya: nota EPF
  yang ditulis sebelum batch ini kekal dengan ayat lama, di bawah *Done*.
- `[D]` Kiraan pada stepper ("2 blocked, 1 to check") mengira orang, Review
  mengira perkara; label berbeza untuk unit berbeza.

---

## Batch 19 — 6 Oktober 2026 — fail dan rekod: CSV dibuka betul dalam Excel, mesej rujukan, "tiada akaun bank", lajur Position dan Employee No.

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 18 (`8e9a24a`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada logik pengiraan statutori diubah.**
Penemuan UAT, bahagian D, item 18–21.

### Apa yang berubah

- `[D]` **D18 — CSV untuk Excel** (`apps/api/src/workforce/csv.ts`):
  senarai sumbangan statutori (KWSP/PERKESO/EIS/LINDUNG/PCB/HRD) dan senarai
  arahan bayaran kini UTF-8 **dengan BOM** — "—" tidak lagi menjadi "â€”" —
  dan nombor IC, nombor ahli KWSP/PERKESO, nombor cukai dan nombor akaun bank
  ditulis sebagai `="…"` supaya Excel menyimpannya sebagai teks (tiada
  9.63E+12, tiada sifar hadapan hilang). Nota pembuka fail kini satu sel, jadi
  tidak lagi pecah merentas lajur. Sebelum ini setiap fail mempunyai salinan
  fungsi `escape` sendiri; kini satu.
- `[D]` **D19 — rujukan kosong**: kedua-dua laluan rekod pemfailan (pelayan
  dan dua borang web) kini berkata **"Please enter the portal reference."**
  untuk kotak kosong, dan "That portal reference looks too short. Please
  check it against the portal." untuk 1–2 aksara.
- `[D]` **D20 — tiada akaun bank**: senarai pekerja menunjukkan **"Complete —
  no bank account"** (amber) bila semua perkara yang menyekat payroll lengkap
  tetapi akaun bank tiada; pengepala rekod pekerja: "Record complete — no bank
  account". Kad *Records incomplete* tidak mengiranya sebagai tidak lengkap
  tetapi menyebut "N without a bank account".
- `[D]` **D21 — Position dan Employee No.**: dua lajur baharu dalam grid *Add
  several* dan templat CSV, terus selepas *Full name*. *Position* menawarkan
  senarai jawatan klinik semasa menaip; nama yang sepadan dengan jawatan aktif
  dipautkan kepada jawatan itu oleh pelayan, perkataan lain disimpan seperti
  ditaip. *Employee No.* disemak unik (dalam kelompok dan dengan pekerja
  sedia ada) seperti sebelumnya. Contoh lajur baharu kosong, supaya templat
  lama masih dikenali.
- `[D]` **Ujian**: API unit +3 (`csv`), e2e dilanjutkan (BOM dan `="…"` dalam
  kedua-dua muat turun; mesej rujukan kosong dan pendek; intake +1: Employee
  No. dan Position, termasuk pautan kepada jawatan sedia ada), web dikemas kini
  dan +2 (lajur baharu, templat lama).

### Uji di staging (ikut urutan)

1. Bulan diluluskan → *Statutory outputs* → *Listing* KWSP → buka dalam
   Excel: "—" dipaparkan betul, nombor IC dan nombor ahli penuh (bukan
   9.63E+12). Senarai bank: nombor akaun penuh.
2. *Statutory filing* → *Mark as submitted* → kosongkan rujukan → *Record*:
   "Please enter the portal reference."
3. *Employees*: pekerja tanpa akaun bank tetapi lain-lain lengkap →
   "Complete — no bank account"; buka rekod → "Record complete — no bank
   account".
4. *Add several* → muat turun templat: lajur *Employee No.* dan *Position*
   selepas *Full name*; isi dan muat naik → kedua-duanya masuk ke rekod.

### Keputusan terbuka

- `[A]` Senarai bank (bukan fail statutori) turut menerima BOM dan nombor
  akaun sebagai teks — nombor akaun 12 digit mengalami masalah Excel yang
  sama.
- `[A]` Templat import pekerja (fail web) sudah mempunyai BOM; IC dalam
  templat bertanda sengkang jadi Excel menyimpannya sebagai teks. IC tanpa
  sengkang yang ditaip dalam Excel masih boleh ditukar Excel — cadangan:
  tulis IC dengan sengkang, atau format lajur sebagai Text sebelum menaip.

---

## Batch 18 — 6 Oktober 2026 — rekod berubah kini MENYEKAT kelulusan; keputusan anda direkod

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 17 (`fec0e73`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada logik pengiraan statutori diubah.**

### Keputusan anda (6 Oktober 2026)

1. `[D]` **Hari OFF roster untuk staf "Rotating"**: tidak sekarang — dikaji
   semula bersama pilot Kehadiran. Payroll kekal mengira seperti "Varies
   week to week".
2. `[D]` **Perubahan bertarikh ke belakang vs bulan diluluskan**: peraturan
   semasa dikekalkan (ditolak jika mana-mana bulan ≥ tarikh itu sudah
   diluluskan untuk pekerja itu).
3. `[D]` **Sepanduk rekod berubah**: kini MENYEKAT kelulusan sehingga bulan
   dikerjakan semula — batch ini.
4. `[D]` **Susunan senarai bank dengan baris dikecualikan**: diterima
   (mengikut nama, ditanda).

### Apa yang berubah

- `[D]` **Pelayan menolak kelulusan** (`PayrollService.refuseChangedRecords`,
  dipanggil dalam `approve` sejurus selepas semakan jadual statutori dan
  sebelum sebarang rekod kelulusan ditulis): cap jari input dikira semula
  dan dibanding seperti sepanduk; jika berbeza → 409 "Records changed since
  this month was worked out (Nama: jenis rekod). Work it out again, then
  approve." Terpakai pada pelulus pertama dan kedua. Run yang dikerjakan
  sebelum cap jari wujud tidak ditolak atas sebab ini.
- `[D]` **Gerbang di ruang kerja** (`journey.review.gate`): `canApprove`
  palsu dengan `recordsChanged: true` dan sebabnya sendiri; butang *Proceed
  to approval* dan *Approve* dimatikan, dan teks yang dahulu mengira
  "0 things must be sorted" kini menyebut sebab rekod berubah dan "Locked
  until the month is worked out again". Langkah Review tidak bertanda.
- `[D]` **Sepanduk** menambah baris "Approval is blocked until it is worked
  out again."
- `[D]` **Ujian**: e2e `pcb-additional` dilanjutkan (gerbang palsu dengan
  sebab; `approve` → 409 dengan nama dan jenis; tiada baris kelulusan;
  selepas dikerjakan semula `recordsChanged: false`), web +1 pengawal sumber
  dan sepanduk diperluas.

### Uji di staging (ikut urutan)

1. Draf bulan yang sudah dikerjakan → ubah Additional PCB seorang pekerja →
   *Payroll*: sepanduk dengan "Approval is blocked until it is worked out
   again."; langkah *Approve*: butang dimatikan, "Locked until the month is
   worked out again".
2. *Work it out again* → sepanduk hilang, butang *Approve* aktif semula.

### Keputusan terbuka

- `[A]` Senarai run bulanan (cawangan) masih membaca gerbang pengecualian
  sahaja; sekatan rekod berubah dikuatkuasa di ruang kerja run dan di
  pelayan. Mengira cap jari untuk setiap run dalam senarai bulan akan
  memperlahankan halaman itu.

---

## Batch 17 — 5 Oktober 2026 — "Records changed since this draft was worked out — work it out again"

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 16 (`f925fb2`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: `20261005140000_payroll_run_input_stamps`** — satu
lajur `input_stamps jsonb` (boleh null) pada `payroll_runs`, tiada
pernyataan data. **Tiada logik pengiraan statutori diubah.** Penemuan UAT 5
Okt, item B5.

### Apa yang berubah

- `[D]` **Cap jari input** (`payroll-input-stamps.ts`): di hujung setiap
  pengiraan — selepas tuntutan dipaut dan item terbitan ditulis — setiap
  pekerja dalam skop run diberi cap jari bagi setiap jenis rekod yang dibaca
  pengiraan: rekod pekerja (medan yang dibaca payslip/pengiraan sahaja; nombor
  telefon tidak), gaji, kedudukan statutori, asas KWSP, TP1/TP3, kehadiran
  bulan itu, cuti diluluskan, insentif, item bulan itu, tuntutan, item
  berulang, YTD bulan sebelumnya. Cap jari ialah hash **kandungan**, bukan
  masa — simpan tanpa ubah tidak menggerakkannya; tambah/padam
  menggerakkannya.
- `[D]` **Ruang kerja** (`journey`): untuk draf yang sudah dikerjakan
  (`CALCULATED`), cap jari dikira semula dan dibanding; perbezaan dinamakan
  — siapa, dan jenis rekod — serta pekerja yang masuk atau keluar skop.
- `[D]` **Sepanduk** di atas ruang kerja Payroll: "Records changed since this
  draft was worked out — work it out again." dengan senarai (8 pertama + "and
  N more") dan butang **Work it out again** (bagi pemegang
  `hr.payroll.run`). Hilang selepas dikerjakan semula. Tidak dipaparkan untuk
  bulan diluluskan/dibayar (perubahan kepada bulan itu melalui pelarasan).
- `[D]` Run yang dikerjakan sebelum lajur wujud tiada cap jari → tiada
  sepanduk sehingga dikerjakan semula (tidak meneka).
- `[D]` Cap jari membaca **bulan itu sahaja**: versi gaji/kedudukan/asas
  KWSP dibaca hanya jika berkuat kuasa pada mana-mana hari bulan itu, dan
  untuk nilainya (bukan id, sebab, nota); tarikh di luar bulan dibaca
  sebagai "sebelum/selepas bulan". Jadi merekod gaji tahun depan, atau
  menukar nombor telefon, tidak menimbulkan sepanduk.
- `[D]` **Ujian**: API unit +7 (`diffInputStamps`, `storedInputStamps`, dan
  tiga ujian tetingkap bulan: versi ditutup selepas bulan / sebab ditukar →
  tiada perubahan; gaji bulan itu berubah atau versi baharu bermula di
  tengah bulan → "salary"; telefon → tiada, bank → "employee record"), e2e
  +1 (kerjakan bulan → tiada; ubah Additional PCB → "statutory standing";
  kerjakan semula → hilang), web +3 (sepanduk, 8 nama + "and N more", tiada
  butang tanpa kebenaran).
- `[D]` **Disemak dalam pelayar** (klinik UAT sintetik, draf Oktober Contoh
  Central): selepas dikerjakan → tiada sepanduk; Additional PCB Puteri
  Balqis ditukar → sepanduk "Puteri Balqis: statutory standing"; *Work it
  out again* → hilang; 390px tiada limpahan.

### Uji di staging (ikut urutan)

1. *Payroll* → bulan draf yang sudah dikerjakan → tiada sepanduk kuning.
2. Buka seorang pekerja dalam draf itu → *Statutory* → *Record a change* →
   ubah Additional PCB → simpan. Kembali ke *Payroll*: sepanduk "Records
   changed since this draft was worked out — work it out again." dengan
   "<nama>: statutory standing".
3. Tekan **Work it out again** → sepanduk hilang dan PCB pekerja itu
   termasuk amaun baharu.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Sepanduk ialah amaran, bukan sekatan: kelulusan tidak dihalang oleh
  sepanduk ini (sekatan sedia ada kekal). Cadangan: jika mahu, tambah
  pengadang di `approve` yang menolak draf yang ketinggalan — perlu keputusan
  anda kerana ia mengubah aliran kelulusan.
- `[A]` Tetapan seluruh run (komponen gaji, polisi payroll, cuti umum, jadual
  statutori) tidak termasuk dalam cap jari: item meminta "employee records";
  jadual statutori sudah ada semakan sendiri semasa kelulusan.

---

## Batch 16 — 5 Oktober 2026 — payroll: baris PCB, YTD, earned-in, hari bekerja, memuat, susunan, amaun dalam perkataan

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 15 (`70d4367`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada logik pengiraan statutori diubah** —
angka PCB, KWSP, PERKESO, EIS sama; yang berubah ialah cara ia dibentangkan
dan disusun. Penemuan UAT 5 Okt, bahagian B, item 6–12.

### Apa yang berubah

- `[D]` **B6 — "How this was worked out" (PCB)**: dua baris baharu, *MTD
  worked out for this month* dan *Additional PCB each month (statutory
  standing)* (dengan nota CP38), serta *PCB deducted this month* =
  jumlahnya. Nota lama dikekalkan. Terpakai pada bulan yang dikerjakan
  selepas kemas kini (kerjakan semula draf untuk melihatnya).
- `[D]` **B7 — Year to date**: label kini bulan yang **benar-benar dijumlah**
  ("Jan – Apr 2026"), bukan bulan draf; jurang dinamakan ("March not on
  record"), dan bulan draf disebut "May is added when it is approved".
  Pepijat ditemui: web menghantar `?taxYear=` tetapi API membaca `?year=`,
  jadi kad sentiasa tahun semasa — dibetulkan, dan API menerima
  `throughMonth` supaya kad bulan lama tidak mengira bulan kemudian.
- `[D]` **B8 — Earned-in** pada halaman payroll pekerja: "Director's fee
  (April 2026)", format sama dengan PDF dan payslip.
- `[D]` **B9 — "Days worked 0"**: tanpa kehadiran direkod, baris menjadi
  *Pay basis: Monthly salary* (halaman pekerja dan cetakan payslip
  diluluskan); dengan kehadiran, bilangan hari kekal.
- `[D]` **B10 — memuat**: halaman Payroll tidak lagi berkelip "Not started"
  dan sepanduk "not production-ready" semasa membaca bulan; ia menulis
  "Loading September 2026…". Sepanduk di ruang kerja juga menunggu data.
- `[D]` **B11 — satu susunan**: grid, sebelum/seterusnya pekerja, senarai
  payslip, senarai bank (skrin dan CSV), laporan status bayaran dan laporan
  YTD kini disusun dengan satu pembanding (`employee-order.ts`): nama A–Z
  tanpa beza huruf besar/kecil, nombor dibaca sebagai nombor, kemudian id.
  Baris dikecualikan dalam senarai bank kini berada di tempat namanya
  (ditanda, tidak dipindah ke hujung).
- `[D]` **B12 — amaun dalam perkataan** (PDF payslip): "Ringgit Malaysia
  Thirteen Thousand Eight Hundred Six and Thirty-One Sen Only".
- `[D]` **Ujian**: API unit +4 (perkataan: contoh UAT tepat dan
  "Minus"; susunan 3), dua ujian e2e dilanjutkan (baris PCB dalam
  `pcb-additional`; `throughMonth` dan 400 dalam `workforce-payroll`), web +8
  (`payrollLabels` 7, keadaan memuat 1).
- `[D]` **Disemak dalam pelayar** pada klinik UAT sintetik (Puteri Balqis,
  draf Oktober, Additional PCB RM100 CP38, Director's fee RM500 earned
  September): "Director's fee (September 2026)", *Pay basis: Monthly
  salary*, *Year to date: Jul – Sep 2026* + "October is added when it is
  approved", baris *MTD worked out for this month RM0.00* / *Additional PCB
  RM100.00 · CP38 ref 2026/1234* / *PCB deducted RM100.00*; susunan payslip
  September = susunan senarai bank; halaman Payroll menunjukkan "Loading
  October 2026…" dahulu, tidak "Not started".

### Uji di staging (ikut urutan)

1. *Payroll* → tukar bulan: tiada kelipan "Not started"; "Loading …" sebentar,
   kemudian ruang kerja atau "has not been started" yang betul.
2. Draf bulan Mei → buka pekerja dengan Additional PCB → *How this was
   worked out* → PCB: baris *MTD worked out for this month* dan *Additional
   PCB each month*; jumlahnya = PCB pada payslip. (Kerjakan semula draf dulu.)
3. Halaman yang sama: kad *Year to date* bertulis "Jan – Apr 2026" dan "May
   is added when it is approved"; item bulan lain bertulis "(April 2026)";
   tanpa kehadiran, *Pay basis: Monthly salary*.
4. Bulan diluluskan: senarai *Payslips* dan *Bank listing* (skrin dan CSV)
   dalam susunan nama yang sama dengan grid.
5. Muat turun PDF payslip: baris perkataan "Ringgit Malaysia … Sen Only".

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Susunan bank: nama sahaja, baris dikecualikan di tempat namanya —
  "susunan yang sama di mana-mana" dibaca secara literal. Satu baris untuk
  kembali kepada "dikecualikan di hujung" jika itu lebih baik untuk yang
  membayar.
- `[A]` Fail statutori (KWSP/PERKESO/LHDN) tidak disentuh: susunannya
  ikut format agensi.
- `[A]` *Pay basis: Monthly salary* hanya apabila tiada kehadiran direkod;
  payroll hanya membayar gaji bulanan (yang lain dikecualikan dengan
  `SALARY_BASIS_UNSUPPORTED`).

---

## Batch 15 — 5 Oktober 2026 — hari rehat "Rotating — follows the roster"

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 14 (`7e1ba48`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: `20261005130000_statutory_classification_rest_day_roster`**
— satu lajur `rest_day_follows_roster boolean NOT NULL DEFAULT false`
(metadata sahaja, tiada baris disentuh). Dicuba pada `kuwick_test` (kosong)
dan DB tempatan berbenih: bersih. **Tiada logik pengiraan statutori diubah.**
Penemuan UAT 5 Okt, item A4.

### Apa yang berubah

- `[D]` Pilihan hari rehat baharu **"Rotating — follows the roster"** pada
  kelima-lima tempat hari rehat ditanya: *Record a change*/*Correct*
  (kedudukan statutori), laci *Edit employment*, *Add employee*, *Bulk add*
  (CSV: `roster`, `rotating`, `followstheroster`, `ikutroster`), dan
  paparan rekod pekerja/kedudukan. Satu modul `restDay.ts` memegang senarai
  pilihan, label dan badan permintaan supaya lima skrin tidak bercanggah.
- `[D]` Disimpan sebagai `restDayFollowsRoster = true` **bersama**
  `restDayVaries = true` dan tiada hari minggu; memilih hari minggu atau
  "Varies week to week" mengosongkannya (pelayan menormalkan dalam
  `applyToBase`). Masuk `CLASSIFICATION_FIELDS`, jadi ia muncul dalam
  "What changed" dan menyekat bulan jika berubah di tengah bulan, seperti
  medan lain.
- `[D]` **Payroll tidak berubah**: ia mengira tepat seperti "Varies week to
  week" (tiada hari minggu ialah hari rehat; hari bekerja dikira hari biasa;
  notis INFO `REST_DAY_VARIES` setiap bulan; bayaran hari rehat dikunci
  dengan tangan). Ayat notis dan semakan kesediaan kini menyebut "rotates
  with the roster … Kuwick does not read the roster's off days".
- `[D]` Teks bantuan di bawah pilihan menyatakan perkara itu terus terang.
- `[D]` **Ujian**: API unit +2 (notis, kesediaan), e2e +1 (roster disimpan
  sebagai varies tanpa hari; hari Selasa menamatkannya), web +7 (`restDay`
  4, borang kedudukan, laci, intake CSV). Disemak dalam pelayar pada pekerja
  demo sintetik "Demo Roster (Synthetic)".

### Uji di staging (ikut urutan)

1. *Employees* → pekerja → *Statutory* → *Correct* (atau *Record a change*)
   → *Rest day*: pilihan terakhir **Rotating — follows the roster**; pilih →
   "You are changing: Rest day (Sunday becomes Rotating — follows the
   roster)" dan teks bantuan tentang roster.
2. Simpan → panel *Statutory standing* menunjukkan *Rest day: Rotating —
   follows the roster*; lajur *What changed* versi itu menyebut hari rehat.
3. Kerjakan payroll bulan itu untuk pekerja yang bekerja → notis INFO
   "Their rest day rotates with the roster…"; angka gaji sama seperti
   "Varies week to week".

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **Payroll tidak membaca hari OFF roster.** Arahan "jangan ubah logik
  pengiraan statutori kecuali dinyatakan" — item A4 hanya meminta pilihan.
  `[D]` Model roster (`ProviderShift`, jenis `OFF`) wujud tetapi payroll
  tidak pernah membacanya, dan kehadiran membaca masa baris OFF sebagai syif
  (`attendance-record.service.ts` tidak menapis `shiftType`). Cadangan
  susulan, perlu keputusan anda: ajar `classifyDay` menganggap tarikh OFF
  dalam roster sebagai `REST_DAY` bagi pekerja "Rotating", selepas
  pembetulan penapis OFF dalam kehadiran.

---

## Batch 14 — 5 Oktober 2026 — kedudukan statutori: pra-isi ikut tarikh, ringkasan perubahan, versi kemudian, pengesahan padam

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 13 (`7276e71`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: `20261005120000_statutory_classification_changed_fields`**
— satu lajur `changed_fields jsonb` (boleh null) pada
`employee_statutory_classifications`, **tiada pernyataan data**. Dicuba pada
DB ujian kosong (`kuwick_test`, melalui global-setup) dan DB tempatan
berbenih (12 versi sedia ada): kedua-duanya bersih, 0 baris disentuh.
**Tiada logik pengiraan statutori diubah.** Penemuan UAT 5 Okt, bahagian A,
item 1–3.

### Apa yang berubah

- `[D]` **A1 — pra-isi ikut tarikh** (`StatutoryStandingManager.tsx`):
  *Record a change* dahulu mengisi borang daripada versi **terkini** dan
  menghantar kesemuanya terhadap tarikh yang lebih awal — itulah sebabnya
  LINDUNG 24 JAM dan hari rehat ikut berubah apabila hanya Additional PCB
  diubah. Kini borang diisi daripada **versi yang berkuat kuasa pada tarikh
  yang dipilih** (atau versi pertama, jika tarikh mendahuluinya), dan
  mengikut tarikh apabila tarikh diubah. Teks bantuan di bawah tarikh
  menyatakannya.
- `[D]` **A1 — "You are changing: …"** sebelum simpan: senarai medan yang
  berbeza daripada versi asas, dalam perkataan borang ("Additional PCB each
  month (None becomes RM50.00)"), dengan versi perbandingannya dinamakan.
  Jika tiada yang berbeza, notis "Nothing differs…" dan butang *Record*
  dimatikan (pelayan pun menolaknya dengan 400).
- `[D]` **A2 — versi kemudian**: apabila tarikh mendahului versi lain dan ada
  perubahan, borang bertanya *Apply this change to later versions too?*
  (Yes/No, wajib dijawab). `applyToLater` baharu pada DTO; pelayan menyalin
  **medan yang berubah sahaja** ke setiap versi kemudian **yang masih
  memegang nilai lama**; versi yang mengubah medan itu sendiri kekal. Soalan
  yang sama pada *Correct* untuk versi yang mempunyai versi kemudian. Tidak
  ditanya untuk tarikh sebelum versi pertama (tiada nilai lama untuk
  dibawa). Mesej kejayaan menyebut berapa versi kemudian yang berubah.
- `[D]` **A2 — "What changed" kekal asal**: dahulu dikira semula pada setiap
  bacaan terhadap baris sebelumnya, jadi versi Jun yang diselitkan membuat
  September "berubah" medan yang tidak disentuh. Kini senarai medan
  **disimpan semasa versi ditulis** (`changed_fields`) dan tidak dikira
  semula; pembetulan (`correct`) mengira semula untuk baris itu sahaja.
  Baris lama (null) **dibekukan** — teks langsung ditulis sekali — sebelum
  operasi pertama yang menyusun semula rantai pekerja itu (tarikh ke
  belakang, padam, pembetulan), di bawah tenant yang memilikinya.
- `[D]` **A3 — pengesahan padam**: dialog sedia ada (komit `a3e78e9`) kini
  menunjukkan julat *In force*, sebab, perakam, dan **apa yang kembali**:
  versi sebelumnya berlanjutan dan setiap medan yang berbeza disenaraikan
  ("Additional PCB each month: RM50.00 becomes None"); versi pertama: amaran
  bulan-bulan itu tiada kedudukan dan payroll akan menyekatnya.
- `[D]` Lajur *What changed* untuk versi tanpa perubahan yang bukan yang
  pertama kini "Same as the version before" (dahulu "First recorded
  standing", mengelirukan). API `history` menambah `first`.
- `[D]` **Pembetulan sampingan**: baris borang dua lajur dalam modal tidak
  runtuh pada ≤767px (pra-wujud; pada 390px medan kanan terkeluar dari
  tepi) — kini satu lajur; notis dalam borang sejajar dengan medan.
- `[D]` **Ujian**: API e2e `statutory-standing-backdate` +5 (teks September
  kekal selepas Jun diselitkan; baris lama dibekukan; salin ke versi
  kemudian dua kes — masih nilai lama vs sengaja diubah; pembetulan Jan
  dibawa ke Sep; tidak diminta → tidak disentuh), unit +2
  (`storedChangedFields`), web +10 (pra-isi ikut tarikh, ringkasan, soalan
  wajib dan nilainya, soalan pada *Correct*, tiada soalan sebelum versi
  pertama atau tanpa versi kemudian, Record dimatikan, label lajur, dua
  dialog padam).
- `[D]` **Disemak dalam pelayar** pada pekerja demo sintetik ("Demo Backdate
  (Synthetic)", Jan dan Sep, baris dinolkan seperti staging): tarikh 1 Jun
  → Additional PCB kosong (Jan), ringkasan betul, Yes → Sep mendapat RM50
  dan teksnya kekal "LINDUNG 24 JAM participation"; padam Jun → dialog
  betul, Jan berlanjutan ke 31 Ogos; 390px tiada limpahan.

### Uji di staging (ikut urutan)

1. *Employees* → pekerja dengan ≥2 versi kedudukan → *Record a change* →
   tarikh **1 Jun 2026**: medan menunjukkan versi yang berkuat kuasa pada
   tarikh itu (bukan terkini). Taip Additional PCB `50` → notis "You are
   changing: Additional PCB each month (None becomes RM50.00)".
2. Soalan *Apply this change to later versions too?* muncul. Tekan *Record*
   tanpa menjawab → ralat. Pilih **Yes** → versi kemudian yang masih
   memegang nilai lama turut RM50; lajur *What changed* versi kemudian
   **tidak berubah**.
3. *Delete* pada versi Jun → dialog menunjukkan "In force 1 Jun 2026 to 31
   Aug 2026" dan "Additional PCB each month: RM50.00 becomes None"; sahkan →
   versi sebelumnya berlanjutan ke 31 Ogos.
4. *Record a change* tanpa mengubah apa-apa → "Nothing differs…" dan
   *Record* dimatikan.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Soalan versi kemudian **wajib dijawab**, tiada lalai — "Ask" dalam
  penemuan dibaca sebagai soalan yang mesti dijawab, bukan kotak semak.
- `[A]` Salinan ke versi kemudian hanya untuk medan yang versi itu masih
  memegang nilai lama; perubahan sengaja pada versi kemudian dikekalkan.
- `[A]` Teks baris lama dibekukan pada operasi pertama, bukan backfill
  migrasi: jadual ini `FORCE ROW LEVEL SECURITY`, dan pada pemilik bukan
  superuser (staging) backfill tanpa tenant akan menyentuh 0 baris secara
  senyap.
- `[D]` Pengadang bulan diluluskan **tidak diubah**: perubahan bertarikh ke
  belakang masih ditolak jika mana-mana bulan ≥ tarikh itu sudah
  diluluskan untuk pekerja itu (walaupun bulan itu ditadbir versi kemudian
  yang tidak disentuh). Pengadang inilah yang menghalang *Yes* daripada
  mengubah versi yang bulan diluluskan dikira daripadanya. Cadangan:
  longgarkan kepada bulan dalam julat versi yang dibelah, dengan *Yes*
  menolak versi kemudian yang dibaca bulan diluluskan — perlu keputusan
  anda.

---

## Batch 13 — 5 Oktober 2026 — jadual statutori dibuka dalam pemapar besar, bukan laci sempit

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 12 (`ea54f24`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Visual sahaja.**

### Apa yang berubah

- `[D]` **Pemapar jadual** (`admin/hr/ui/TableModal.tsx`, gaya
  `.hr-modal*` dalam `slate.css`): Jadual Ketiga KWSP, jadual PERKESO, jadual
  EIS dan Jadual 1 PCB (dengan parameternya) dibuka dalam tetingkap tengah
  ~90% lebar dan tinggi tetingkap pelayar, halaman di belakang dimalapkan;
  **Esc**, butang tutup atau klik pada kawasan malap menutupnya. Pada
  telefon (≤767px) ia helaian skrin penuh.
- `[D]` **Pengepala lajur melekat** di atas dan **lajur jalur gaji melekat**
  di kiri semasa badan tetingkap diskrol; badan tetingkap ialah satu-satunya
  penskrol (`.hr-table` di dalamnya `overflow: visible`). Pada desktop semua
  lajur kelihatan tanpa skrol sisi (jadual PERKESO 6 lajur muat dalam
  ~1,300px); pada telefon lajur gaji kekal di tempatnya ketika angka diskrol.
- `[D]` **Diukur dalam pelayar** (Chromium, akaun pemilik UAT sintetik):
  pada 1440×900 pemapar 1296×810 (90%/90%), jadual PERKESO 1256px dalam
  badan 1296px (skrol sisi 0), kepala kekal pada y badan selepas skrol
  900px; Esc dan klik di luar menutup `dialog`. Pada 390×844 helaian
  390×844, badan menskrol sisi (PCB +270px, PERKESO +508px) dengan kepala
  dan lajur pertama kekal; `3250` → PERKESO RM3,200.00 – RM3,300.00, KWSP
  RM3,240.01 – RM3,260.00; `45000` → PCB RM35,001.00 – RM50,000.00.
- `[D]` **Kotak "taip gaji"** berpindah ke kepala pemapar untuk keempat-empat
  jadual (PCB: pendapatan bercukai P). Ia **menyerlahkan** jalur yang
  dipadankan (`hr-row--hit`, latar indigo lembut dan jalur kiri) dan
  **menskrol** ke jalur itu (`scrollIntoView`, di tengah) — jadual penuh
  kekal, bukan lagi ditapis kepada 7 baris. Notis "RM… falls in the band …"
  dikekalkan untuk KWSP.
- `[D]` `StatutoryTablesView.tsx` kini memegang keempat-empat jadual
  (`EpfScheduleTable`, `SocsoBandsTable`, `EisBandsTable`,
  `PcbParametersView`) dengan pembantu `amountCents`/`bandIndex` yang sama;
  `StatutoryRatesPage` hanya memilih yang mana. Laci kit (`Drawer`) kekal
  untuk skrin lain (cuti, tuntutan).
- `[D]` **Ujian**: `statutoryRatesEditions.test.tsx` — jalur yang dipadankan
  membawa kelas `hr-row--hit` dan jadual kekal penuh; pemapar bernama
  `dialog` dan ditutup dengan Escape; ujian PERKESO/PCB sedia ada tidak
  berubah.

### Uji di staging (ikut urutan)

1. *Settings → Statutory rates* → **View SOCSO table**: tetingkap besar di
   tengah, keenam-enam lajur kelihatan tanpa skrol sisi; skrol ke bawah —
   baris pengepala kekal di atas. Esc menutup; klik kawasan malap menutup.
2. **View Third Schedule, band by band** → taip `3250` dalam kotak di kepala:
   jalur RM3,240.01 – RM3,260.00 diserlahkan dan diskrol ke pandangan, dengan
   notis angka majikan/pekerja; tukar ke *Part C* — kotak yang sama berfungsi.
3. Pada telefon (390px): **View Table 1 and the parameters** — helaian skrin
   penuh; skrol jadual ke sisi — lajur *P — chargeable income* kekal di kiri;
   taip `45000` — baris RM35,000.01 – RM50,000.00 diserlahkan.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Pemapar dilukis dalam pokok React (bukan portal) dengan
  `position: fixed; z-index: 1000` — menutup bar atas juga, seperti pemapar
  imej; tiada unsur bertransformasi di atasnya dalam shell HR.
- `[A]` Kotak carian pada PCB mencari jalur **P** (pendapatan bercukai),
  dilabel sedemikian dan **menyimpan nilainya sendiri**; pada KWSP/PERKESO/EIS
  ia gaji bulanan seperti dahulu, dan gaji yang ditaip kekal semasa anda
  berada di halaman ini supaya satu gaji boleh dibandingkan merentas ketiga-tiga
  jadual (buka PERKESO selepas KWSP: jalur yang sama terus bercahaya).
- `[D]` Pada skrin ≤991px, `index.css` menjadikan pembalut jadual antd
  penskrol mendatar; dalam pemapar ini ia ditimpa supaya **badan pemapar**
  ialah satu-satunya penskrol (menegak dan mendatar) — diukur: tanpa timpaan,
  kepala jadual PERKESO hilang ke atas pada 390px selepas skrol 900px.
- `[D]` **Pembetulan benih ujian, komit berasingan** (`prisma/seed-e2e.ts`):
  carian benih E2E (`staff`, `diagnosis_catalog`, `service_catalog`, `items`)
  tidak menamakan tenant; ia berjalan sebagai pemilik DB yang RLS tidak
  tapis, jadi selepas klinik admin UAT wujud ia memilih *Paracetamol 500mg*
  klinik itu dan menulis baris `stock_levels` tenant staging untuk item
  tenant lain — baris yang `seed-admin-uat` tidak boleh padam (23503 pada
  `items`), jadi gate 4 gagal pada semaian semula. CI terlepas hanya kerana
  urutannya (admin UAT disemai terakhir). Setiap carian kini berskop
  `tenantId`. Tiada kesan pada kod produk atau staging.

---

## Batch 12 — 4 Oktober 2026 — gaya kanvas klinikal: bar atas putih, kad bulat, jubin ikon, indigo

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 11 (`11c276a`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada. Tiada perubahan tingkah laku** — CSS, token dan
elemen hiasan (jubin ikon, `aria-hidden`) sahaja.

### Apa yang berubah

- `[D]` **Reka bentuk kanvas yang dilampirkan belum wujud dalam repo.** Yang
  ada ialah spek kanvas lama (`docs/design/kuwick2-canvas-final.pdf`, navy
  "Compact Pro", dilaksanakan sebagai token `.kw-canvas2` dalam
  `canvas.css`). Jadi palet baharu diletakkan **sekali** dalam
  `apps/web/src/design-system/tokens.ts` (`canvas`, `tileGradients`) dan
  dalam `index.css` sebagai `--kw-c-*`; `canvas.css` (klinikal) dan
  `slate.css` (HR dan portal) membaca token itu, bukan menyalin hex.
- `[D]` **Bar atas** (`AppLayout`): putih, wordmark KUWICK sebagai teks,
  menu utama sebagai pil dengan keadaan aktif indigo lembut, pil klinik
  bercahaya, avatar indigo; tinggi 60px. Item navigasi tidak berubah.
- `[D]` **Kanvas klinikal**: latar kelabu-lavender, kad putih bucu 18px
  dengan bayang lembut, jubin ikon berkecerunan pada setiap kepala kad
  (Visits, Clinical Notes, Diagnosis, Orders, Medications, Documents,
  Invoice, Appointments, Vitals), butang utama indigo, cip status lembut.
  Kad lawatan semasa kini indigo lembut, bukan navy.
- `[D]` **HR & payroll**: sidebar putih dengan garis halus, bahagian aktif
  sebagai pil indigo lembut; header HR putih dengan tab modul; panel, kad
  stat dan butang pada bucu kanvas; cip = pil; `PanelHead` memakai jubin
  bahagian secara lalai (`SectionTileContext` daripada `HrShell`) atau
  jubin sendiri melalui prop `icon`/`tone`; tajuk kedua dalam satu panel
  (`rule`) tiada jubin. Pada telefon, rail menjadi baris pil di bawah header.
- `[D]` **My Kuwick**: bar atas putih, tab sebagai pil indigo lembut, kad
  dengan jubin (halaman utama: Payslips ungu, Quick actions indigo, Recent
  kelabu; halaman lain mengikut tab).
- `[D]` **Ujian**: `slateIsolation.test.tsx` menjaga kontrak baharu
  (`slate.css` membaca `var(--kw-c-indigo)`/`var(--kw-c-bg)`, tiada hex
  kanvas ditaip di dalamnya); 324 ujian unit HR/portal/kanvas lulus.
- `[D]` **Bajet kanvas 1920×1080** (`canvas-viewport.spec.ts`) diukur
  selepas gaya baharu: rail kanan 873/873 (tiada skrol), dok janji temu
  bawah 878 < 1080, halaman tidak skrol; tiada limpahan mendatar pada 1440
  mahupun 390 untuk kesemua sembilan skrin yang ditangkap.

### Uji di staging (ikut urutan)

1. Log masuk; bar atas putih dengan wordmark **KUWICK**; item menu semasa
   (cth. *Queue*) ialah pil indigo lembut; nama klinik dalam pil putih.
2. Buka satu lawatan dalam susun atur *Canvas*: latar lavender, kad putih
   bulat, jubin ikon pada Visits/Clinical Notes/Medications/Invoice, butang
   *Dispense*/*Start* indigo, cip *In Consult* hijau.
3. *Administration → HR*: sidebar putih, bahagian aktif pil indigo; header
   putih dengan tab Operation/Stock/Panel/HR/Finance; panel Payroll berjubin
   ungu, Leave berjubin teal.
4. *My Kuwick* (akaun nurse): tab Home/Payslips/… sebagai pil; kad Payslips
   jubin ungu, Quick actions indigo, Recent kelabu; butang *Clock in* indigo.
5. Kecilkan ke 390px: tiada skrol mendatar pada kanvas, HR dan portal; rail
   HR menjadi baris pil di bawah header.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Warna utama antd seluruh produk (`colors.primary`, navy) **tidak
  diubah**: Stock/Panel/Finance/Operation/Queue kekal seperti yang disemak,
  dan indigo diskop kepada kanvas klinikal, HR dan portal. Satu baris dalam
  `theme.ts` jika seluruh produk patut indigo.
- `[A]` Wordmark sebagai teks, bukan imej logo, mengikut reka bentuk; PNG
  logo kekal untuk halaman log masuk.
- `[A]` Garis rambut 3px di bawah header HR (Batch 7) dibuang — reka bentuk
  putih tidak mempunyainya.
- `[A]` Latar halaman global `--kw-page-bg` beralih daripada #f4f7fa ke
  #f3f4f9 (kelabu-lavender) supaya satu warna latar untuk seluruh produk;
  perbezaannya hampir tidak kelihatan pada modul lain.
- `[A]` **Jubin pada kad rail kanan kanvas disembunyikan di bawah 1440px.**
  Pada 1366 rail itu 463px lebar dan kad Invoice diukur kepada bajet 160px
  (`canvas-viewport.spec.ts`); jubin 24px menolak cip status kedua ke baris
  baharu (kad 167px). Dari 1440 ke atas jubin dipaparkan; kad lajur tengah
  (Diagnosis) mengekalkan jubinnya pada semua lebar. Pilihan lain ialah
  melonggarkan bajet, dan peraturan spek itu ialah kad yang dipendekkan,
  bukan ujian.
- `[A]` **Bajet ujian `addEmployeeForm.test.tsx` dinaikkan** (20 s setiap
  ujian, 4 s untuk `findBy`/`waitFor`) untuk fail itu sahaja. Mesin ujian
  hari ini ~1.5× lebih perlahan (gate 1: 48 s berbanding 30 s semalam) dan
  dua aliran borang empat peringkat itu melepasi had lalai 5 s **juga pada
  pokok sebelum perubahan ini** (`git stash` → 5.07 s / 5.09 s), jadi ia
  bukan kesan gaya baharu. Tiada ujian dilangkau.

---

## Batch 11 — 3 Oktober 2026 — pembetulan S berkuat kuasa dari 1 Januari 2026

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 10 (`6079be5`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada.**

### Apa yang berubah

- `[D]` **Tarikh kuat kuasa:** edisi `PCB_MTD_2026_S_CORRECTED` kini berkuat
  kuasa **1 Januari 2026** (`registry.ts`, pemalar `JAN_2026`; `OCT_2026`
  dibuang). Ia pembetulan kod, bukan perubahan undang-undang, jadi setiap
  bulan yang belum diluluskan menggunakan S = RM4,000.
- `[D]` **Edisi kod pertama `PCB_MTD_2026`** dikeluarkan daripada senarai
  aktif dan disimpan dalam `SUPERSEDED_SCHEDULES` (id, hash `d2c8fca6b990daf8`
  dan dokumen yang sama; tempoh kosong, tidak pernah dipilih oleh
  `scheduleFor`). Snapshot bulan Jan–Sep 2026 yang diluluskan menamakan id
  dan hash ini, jadi ia kekal dapat dikesan. `builtInPcbParamsFor` dibuang;
  enjin membaca `BUILT_IN_PCB_PARAMS` untuk setiap tempoh.
- `[D]` **Pagar kelulusan baharu** (`payroll.service.ts` →
  `refuseStaleStatutoryStamp`): *Approve* ditolak (400) apabila cap statutori
  yang disimpan semasa pengiraan tidak lagi sepadan dengan jadual yang
  berkuat kuasa untuk tempoh itu (id atau hash edisi berbeza), dengan mesej
  "… changed since this run was calculated (PCB: PCB_MTD_2026 is now
  PCB_MTD_2026_S_CORRECTED). Recalculate …". Tanpa ini, run September yang
  sudah dikira sebelum pembetulan boleh diluluskan dengan S = RM9,000. Run
  tanpa cap (dikira sebelum cap wujud) tidak disentuh; skim yang tiada dalam
  cap lama tidak dihakimi.
- `[D]` **Ujian:** `editions.spec.ts` (empat tarikh 2026 → edisi
  dibetulkan; kod pertama tidak pernah dipilih), `registry.spec.ts` (edisi
  digantikan disimpan mengikut id dan hash, id tidak diguna semula),
  `workforce-payroll.e2e-spec.ts` (run dengan cap lapuk ditolak, dikira
  semula, diluluskan).
- Skrin: tiada kod web berubah. Pemilih bulan pada *Statutory rates*
  menunjukkan RM4,000.00 untuk mana-mana bulan 2026; konsol platform
  menyenaraikan satu edisi PCB terbina dalam (2026-01-01). Tanda "sudah
  disemak" klinik pada *Statutory rates* menjadi tidak semasa (hash registry
  berubah) — semak semula dan tanda sekali lagi.
- `[D]` **Seed UAT (`apps/api/prisma/seed-admin-uat.ts`):** rekod kehadiran
  *dibetulkan* untuk staf kaunter pada hari −22 berlanggar dengan rekod lebih
  masa 12 hb bulan gaji apabila seed dijalankan pada 3–6 hb (waktu Malaysia):
  kunci unik (tenant, staf, tarikh) → seed mati dengan P2002. Kini rekod itu
  berundur sehari apabila bertembung. Ditemui kerana gate 4 batch ini menyemai
  semula dunia UAT pada 4 Oktober waktu Malaysia. Tiada ujian memaut hari itu.

### Uji di staging (ikut urutan)

1. *Settings → Statutory rates*, pilih **Jan 2026** dan kemudian **Sep 2026**,
   buka **View Table 1 and the parameters**: kedua-duanya *Spouse relief
   (category 2)* **RM4,000.00**, garis edisi *… spouse deduction S = RM4,000
   …*, *in force from 1 January 2026*.
2. Konsol platform → *Statutory Tables*: satu baris terbina dalam untuk PCB
   (2026-01-01, edisi S dibetulkan).
3. Payslip Jan–Sep yang diluluskan: angka PCB tidak berubah; **How this was
   worked out** masih menamakan edisi D1 yang lama.
4. Jika ada run yang **sudah dikira tetapi belum diluluskan** (dikira sebelum
   pembetulan): *Approve* ditolak dengan mesej "changed since this run was
   calculated … Recalculate"; tekan *Recalculate*, kemudian *Approve* lulus.
5. Pekerja kategori 2 pada mana-mana bulan yang belum diluluskan: *Reliefs*
   RM13,000.00 (contoh pin RM5,000, KWSP 11%, bulan pertama → PCB RM90.00).

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **Pagar cap lapuk** ditambah tanpa diminta, kerana tanpanya "setiap
  bulan belum diluluskan guna S = RM4,000" tidak benar untuk run yang sudah
  dikira. Ia menolak kelulusan hanya apabila id atau hash edisi berubah;
  jalan keluar sentiasa *Recalculate*.
- `[A]` Edisi kod pertama disimpan (bukan dipadam) supaya hash pada snapshot
  Jan–Sep 2026 masih ada padanannya dalam kod; status
  *OFFICIAL_SOURCE_VERIFIED* edisi dibetulkan kekal seperti Batch 10.
- `[A]` Pembaikan seed di atas ialah infrastruktur ujian, bukan produk —
  dimasukkan dalam batch ini kerana tanpanya gate 4 tidak boleh dijalankan
  pada 3–6 hb mana-mana bulan.

---

## Batch 10 — 3 Oktober 2026 — pelepasan pasangan PCB (S) dibetulkan sebagai edisi baharu

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 9 (`052355c`). Komit: komit yang menambah bahagian ini (hash dalam
laporan). **Migrasi: tiada** — edisi terbina dalam ialah kod.

### Apa yang berubah

- `[D]` **S = RM4,000** (`DEDUCTION_SPOUSE_CENTS`) dalam
  `apps/api/src/statutory/pcb-2026.ts`; angka lama RM9,000 kekal di bawah
  nama sendiri (`DEDUCTION_SPOUSE_CENTS_AS_FIRST_CODED`,
  `PCB_PARAMS_2026_AS_FIRST_CODED`) supaya bulan yang dihargakan dengannya
  boleh dihasilkan semula.
- `[D]` **Registry:** edisi `PCB_MTD_2026` (D1) tamat pada 1 Oktober 2026;
  edisi terbina dalam baharu `PCB_MTD_2026_S_CORRECTED` berkuat kuasa
  1 Oktober 2026 dengan hash kandungannya sendiri (termasuk S), status
  *OFFICIAL_SOURCE_VERIFIED* (Jadual 1 dan D masih menghasilkan semula
  Exhibit 5; S dari senarai parameter spesifikasi — Exhibit 5 ialah kategori
  3 dan tidak pernah menguji S).
- `[D]` **Penyelesai edisi** (`editions.ts` → `builtInPcbParamsFor(on)`)
  mengikut jadual registry: hari terakhir bulan sebelum Oktober 2026 →
  parameter kod pertama; dari Oktober 2026 → parameter yang dibetulkan. Run
  gaji sudah memutuskan edisi pada hari terakhir bulan, jadi tiada perubahan
  lain dalam enjin.
- `[D]` **Bulan yang diluluskan tidak berubah:** snapshot beku, dan bulan
  sebelum Oktober 2026 yang dikira semula masih menggunakan edisi D1 lama.
- `[D]` **Ujian:** `pcb-2026.spec.ts` — contoh kategori 2 dipinkan terhadap
  formula dengan parameter spesifikasi ditulis terang (bulan pertama,
  RM5,000, KWSP 11%: K2 RM313.63, P RM43,000.07, cukai tahun RM1,080.00, MTD
  RM90.00; kod pertama RM65.00); `editions.spec.ts` — 30 Sep 2026 → edisi
  lama, 1 Okt 2026 → edisi baharu, hanya S yang berbeza; `registry.spec.ts`
  — status setiap edisi PCB.
- Skrin: *Settings → Statutory rates* dan konsol platform *Statutory Tables*
  menunjukkan kedua-dua edisi PCB mengikut bulan — tiada kod web berubah.

### Uji di staging (ikut urutan)

1. *Settings → Statutory rates*, pilih **Sep 2026**, buka **View Table 1
   and the parameters**: *Spouse relief (category 2)* **RM9,000.00**; garis
   edisi PCB ialah D1 yang lama.
2. Pilih **Oct 2026**, buka laci yang sama: **RM4,000.00**; garis edisi
   *… spouse deduction S = RM4,000 …*, *in force from 1 October 2026*.
3. Konsol platform → *Statutory Tables*: dua baris terbina dalam untuk PCB
   (2026-01-01 dan 2026-10-01).
4. Payslip September yang diluluskan: angka PCB tidak berubah.
5. Jika ada pekerja **kategori 2** (berkahwin, pasangan tidak bekerja):
   kira Oktober — **How this was worked out** menunjukkan *Reliefs
   (individual, spouse, …)* RM13,000.00 dan PCB lebih tinggi daripada
   September pada gaji yang sama (formula menampung kekurangan Jan–Sep
   melalui X). Contoh pin: RM5,000, KWSP 11%, bulan pertama → RM90.00.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **Tarikh berkuat kuasa 1 Oktober 2026** *(dibatalkan oleh Batch 11:
  kini 1 Januari 2026)* = "bulan seterusnya yang
  belum diluluskan" (hari ini 3 Oktober). Bulan sebelum Oktober yang masih
  belum diluluskan (jika ada) tetap menggunakan S lama — kalau anda mahu
  pembetulan itu juga, tarikh dalam `registry.ts` (`OCT_2026`) ialah satu
  pemalar.
- `[A]` Status edisi baharu *OFFICIAL_SOURCE_VERIFIED* (bukan *TEST_VECTOR*)
  kerana tiada contoh rasmi yang menguji S; memenuhi bar kelulusan.

---

## Batch 9 — 1 Oktober 2026 — laporan hala tuju (dokumen sahaja)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
Batch 8 (`7d82564`). **Tiada kod, tiada migrasi.**

- `docs/HR_DIRECTION_AUDIT.md` `[D]`: audit modul HR berbanding Talenox,
  PayrollPanda, SQL Payroll dan Kakitangan pada paksi *Setup* dan kitaran
  bulanan *Prepare, Adjust, Review, Pay*, kemudian hujung tahun; setiap
  kenyataan ditanda `[D]` (kod Kuwick) atau `[A]` (bahan awam vendor,
  dibaca 1 Oktober 2026 — sumber disenaraikan). Jurang utama: fail muat naik
  portal, fail bank, Borang EA / Borang E / C.P.8D, import .xlsx, aplikasi
  mudah alih asli. Pelan Borang EA enam langkah (katalog kotak EA beredisi
  milik platform, pemetaan item, pengagregat tahunan dari snapshot yang
  diluluskan sahaja, PDF EA, Borang E + C.P.8D sebagai senarai dahulu, ujian
  dengan dunia demo) — dengan satu titik berhenti untuk anda: senarai kotak
  EA ialah tafsiran statutori.

### Uji

1. Buka `docs/HR_DIRECTION_AUDIT.md` dan semak bahagian 3 (di mana Kuwick di
   hadapan / di belakang) dan bahagian 5 (pelan EA) — beritahu saya jika
   susunan keutamaan dalam bahagian 6 tidak seperti yang anda mahu.

---

## Batch 8 — 1 Oktober 2026 — pembantu pemfailan statutori (versi kecil)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master Batch 7 (`85d57b4`). Komit: komit yang menambah bahagian ini (hash
dalam laporan akhir). **Migrasi: tiada** — rekod "submitted" menggunakan
jadual `payroll_statutory_submissions` yang sedia ada (satu baris setiap
skim), jadi laporan dan kontrak kewangan yang membacanya tidak berubah.

### Apa yang berubah

- **`GET /workforce/payroll/runs/:id/filing`** `[D]`: bulan yang diluluskan
  (snapshot disahkan) disusun semula **mengikut agensi** — KWSP (EPF),
  PERKESO (SOCSO + EIS + LINDUNG 24 JAM), LHDN (PCB), HRD Corp (levi; tidak
  berkenaan jika majikan tidak berdaftar). Setiap agensi: baris pekerja
  mengikut **nama** dengan IC, no. keahlian, bahagian setiap skim dan jumlah;
  **joiners** (tarikh mula dalam bulan itu, atau tiada dalam run bulan lepas
  yang diluluskan untuk majikan + cawangan yang sama) dan **leavers** (tarikh
  akhir dalam bulan itu, atau ada dalam run bulan lepas tetapi tiada bulan
  ini); jumlah pekerja / majikan / untuk dibayar (null jika ada baris tidak
  dikira — sama peraturan dengan senarai sedia ada); keadaan pemfailan
  (`NOT_RECORDED` / `PARTIAL` / `RECORDED` / `NOT_APPLICABLE`). Kebenaran
  sama dengan senarai: `hr.payroll.export.statutory`; audit
  `payrollStatutory.filingViewed`.
- **`POST .../filing/:agency/record-submission`** `[D]`: satu tarikh + satu
  rujukan ditulis pada **setiap skim** agensi itu (PERKESO = 3 baris),
  dalam satu transaksi; ditolak (409) jika mana-mana skim agensi itu sudah
  direkod, atau agensi tidak berkenaan. Audit
  `payrollStatutory.filingRecorded`.
- **Halaman `/admin/hr/payroll/:id/filing`** (Slate) `[D]`: tab agensi; kad
  jumlah (pekerja dalam senarai, bahagian pekerja, bahagian majikan, jumlah
  untuk dibayar + nama portal); panel *This month at the portal* (*Add before
  keying* / *Remove after filing* dengan sebab); jadual mengikut urutan
  portal; **Mark as submitted** membuka laci tarikh + rujukan + nota.
  Pautan dari tahap *Pay* run dan dari *Reports → Government reports*.
- **Tiada penjanaan fail** — seperti yang diminta; senarai CSV sedia ada
  setiap skim kekal.
- Ujian: `statutory-filing.e2e-spec.ts` (Feb + Mac untuk 4 pekerja demo:
  mula dalam bulan, akhir dalam bulan, berhenti bulan lepas; PERKESO 3 baris
  sekali sahaja; HRD tidak berkenaan; 403 tanpa kebenaran),
  `statutoryFiling.test.tsx` (4 ujian halaman).

### Uji di staging (ikut urutan)

1. **Payroll → bulan yang diluluskan → tahap Pay → Statutory filing helper.**
   Tab **KWSP**: senarai mengikut nama, IC dan no. KWSP di sebelah, jumlah
   *Total to pay* sama dengan jumlah EPF pada senarai lama.
2. Tab **PERKESO**: tiga lajur skim setiap pekerja (SOCSO, EIS, SKBBK) dan
   satu jumlah; panel *This month at the portal* menamakan sesiapa yang baru
   mula atau berhenti bulan itu (demo: tiada → "Nobody joined/left").
3. Tekan **Mark as submitted** pada KWSP, isi tarikh + rujukan → cip
   *Submitted [tarikh]* dan rujukan tertera; butang hilang. Buka semula
   halaman — kekal.
4. Tab **HRD**: jika syarikat tidak berdaftar dengan HRD Corp → *Nothing to
   file*.
5. *Reports → Government reports* → butang **Filing helper, per agency**
   membuka halaman yang sama untuk bulan yang dipilih.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **"Urutan mesra portal"** saya tafsirkan sebagai lajur *nama, IC,
  no. keahlian, amaun* dan baris **A–Z mengikut nama**. Kalau portal tertentu
  mahu mengikut no. keahlian, itu satu baris `sort`.
- `[A]` Nama portal (i-Akaun (Majikan), ASSIST Portal, e-PCB Plus, e-TRiS)
  ialah label sahaja; tiada pautan ke portal.
- `[A]` **Satu rekod setiap agensi** ditulis sebagai satu baris setiap skim
  (bukan model baharu) supaya tiada migrasi dan laporan sedia ada terus
  membaca per skim; "PARTIAL" muncul hanya jika seseorang merekod skim demi
  skim melalui panel lama.
- `[A]` Joiners/leavers dibandingkan dengan run **REGULAR** bulan lepas
  untuk majikan dan cawangan yang sama; run "All branches" dibandingkan
  dengan run "All branches".

---

## Batch 7 — 1 Oktober 2026 — polish visual: biru Kuwick, fon dan ikon aplikasi utama

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master Batch 6 (`a651408`). Komit: komit yang menambah bahagian ini (hash
dalam laporan akhir). **Migrasi: tiada.** Visual sahaja — tiada tingkah laku
berubah, tiada angka berubah.

### Apa yang berubah

- **Satu tempat untuk token jenama** `[D]`: `apps/web/src/design-system/
  tokens.ts` kini memegang `brandNavy #101632` (biru tua logo — warna bar
  atas sedia ada), `brandNavyRaised`, `brandBlue #2557e8` (biru diraja logo
  — garis aktif tab bar atas sedia ada), `brandBlueHover/Soft`, `onNavy/
  onNavyDim` dan `fontFamily`; `index.css` membawa bentuk CSS-nya
  (`--kw-brand-*`, `--kw-font`). Bar atas aplikasi utama kini membaca token
  itu dan bukan hex yang ditaip (output sama).
- **Modul HR membaca token itu** `[D]`: palet `.kw-hrSlate` (`--hr-slate`,
  `--hr-slate2`, `--hr-slate-txt`, `--hr-slate-dim`) menunjuk ke
  `--kw-brand-navy/raised/on-navy`; warna tindakan `--hr-teal` dinamakan
  semula `--hr-action` = `--kw-brand-blue` (39 tapak guna + 10 lembut +
  3 gaya sebaris). Hijau gelap tiada lagi di mana-mana dalam HR; gold
  (perlu orang), merah (sekat) dan hijau (selesai) kekal sebagai warna
  status HR sahaja.
- **Bar kecerunan biru di bawah header** `[A]`: saya tidak menjumpai bar
  kecerunan dalam kod aplikasi utama (hanya warna bar `#101632` dan garis
  aktif `#2557e8`); saya menambah satu garis 3px (navy → biru diraja →
  biru lembut) di atas shell HR, di bawah header. Kalau bar yang anda
  maksudkan ialah elemen lain, beritahu saya di mana dan saya guna semula.
- **Fon sama dengan aplikasi utama** `[D]`: HR dan portal pekerja kini
  menggunakan stack fon tema antd (`-apple-system, Segoe UI, Roboto…`);
  Inter / Inter Tight dibuang dari `slate.css` dan pautan Google Fonts
  dibuang dari `index.html` (hanya HR yang memintanya).
- **Ikon sama dengan aplikasi utama** `[D]`: 21 ikon HR (`ui/icons.tsx`)
  kini ikon `@ant-design/icons` dengan nama komponen yang sama; peraturan
  CSS `stroke/fill` untuk glyph lama ditindih untuk `.anticon`.
- **Portal pekerja** `[D]`: `colorPrimary`/`colorLink` dari `#0F8F7A` ke
  `colors.brandBlue`; fon tema yang sama.
- **390px** `[D]`: halaman payslip pekerja tidak lagi melimpah ke kanan
  (`.hr-two > * { min-width: 0 }`, `.hr-slip` satu lajur ≤640px); jadual
  kadar SOCSO membalut lajur "Applies" dan tidak lagi dipotong pada desktop.
- Guard `slateIsolation.test.tsx`: warna HR-sahaja = gold/merah/hijau;
  ujian baharu memastikan `slate.css` membaca `--kw-brand-*` dan `--kw-font`
  dan tidak menaip semula hex jenama atau Inter `[D]`.
- Tangkapan skrin 390px dan desktop (sebelum/selepas) dalam laporan akhir.

### Uji di staging (ikut urutan)

1. Buka **HR** — sidebar dan header biru tua (sama dengan bar atas aplikasi
   utama), item aktif dan butang biru diraja, garis nipis biru di bawah
   header; tiada hijau gelap di mana-mana.
2. Tab **Operation / Stock / HR / Finance** pada bar atas — garis bawah tab
   aktif biru diraja, warna sama dalam dan luar HR.
3. **Fon dan ikon**: HR kelihatan sama "jenis huruf" dengan Finance; ikon
   sidebar (Employees, Payroll, Attendance…) ialah ikon yang sama set dengan
   modul lain.
4. Telefon (390px): **Payroll → bulan → mana-mana pekerja** — payslip tidak
   dipotong di kanan; **Settings → Statutory rates** — kad SOCSO tidak
   dipotong.
5. **My Kuwick** (portal pekerja) — butang dan pautan biru, bukan teal.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Bar kecerunan: ditambah seperti di atas kerana tiada dalam kod.
- `[A]` `--hr-teal` → `--hr-action` (nama sahaja; nilai = biru jenama).
- `[A]` Warna status HR (gold/merah/hijau) dikekalkan — ia makna, bukan
  jenama.
- `[A]` Pautan Google Fonts dibuang; kalau ada skrin lain yang mahu Inter,
  pulangkan satu baris dalam `index.html`.

---

## Batch 6 — 1 Oktober 2026 — jadual statutori beredisi dan kiraan payslip (a, b)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master Batch 5 (`28ea34b`). Komit: komit yang menambah bahagian ini (hash
dalam laporan akhir). **Migrasi: satu** — diterapkan dengan *Migrate only
(manual)* sebelum merge.

| Migrasi | Apa | Risiko kepada bulan lepas |
|---|---|---|
| `20261001130000_statutory_table_versions` | jadual platform `statutory_table_versions` (tiada tenant, tiada RLS, grant `kuwick_app`), FK ke `platform_admins` | Tiada: tiada baris = jadual terbina dalam seperti sebelum ini; run diluluskan beku `[D]` |

### Apa yang berubah

- **3a — Jadual statutori beredisi.** Enjin (`contributions.ts`, `lindung-24-jam
  .ts`, `pcb-2026.ts`) kini menerima jadual sebagai parameter dengan jadual
  terbina dalam sebagai lalai — tanpa apa-apa diserahkan, angka sama seperti
  sebelum ini (ujian vektor rasmi tidak berubah) `[D]`. Modul baharu
  `statutory/editions.ts`: `editionsFor(tarikh, versi)` memilih edisi yang
  berkuat kuasa pada hari terakhir tempoh — terbina dalam atau edisi platform
  yang lebih kemudian; kandungan edisi disemak band demi band (bentuk,
  susunan menaik, sambungan tanpa jurang, siling) `[D]`. Run gaji memuatkan
  versi platform sekali setiap run dan menyerahkannya melalui
  `StatutoryContext.editions`; **cap** run (`stampFor`) menamakan edisi
  platform (`platform:<id>`, dokumen, hash) apabila ia yang menghargakan
  bulan `[D]`.
- **Hanya pemilik Kuwick menambah edisi:** `POST/GET/DELETE /platform/
  statutory-tables` dengan `PlatformAuthGuard`; token klinik ditolak (401);
  edisi mesti berkuat kuasa **selepas** edisi terbina dalam; edisi yang sudah
  berkuat kuasa tidak boleh ditarik balik (bulan mungkin sudah diharga
  dengannya); halaman konsol platform **Statutory Tables** (senarai edisi
  terbina dalam + platform setiap skim, borang *Add an edition* dengan JSON,
  masalah dinamakan baris demi baris, *Withdraw*) `[D]`.
- **Klinik membaca sahaja:** `GET /workforce/payroll/statutory-rates?period=
  YYYY-MM` mengembalikan edisi mengikut bulan, jadual penuh (EPF 4 bahagian
  band demi band, SOCSO, EIS, LINDUNG, PCB Jadual 1 + parameter, HRD) dan
  senarai versi platform; halaman *Statutory rates* mendapat pemilih bulan,
  baris edisi pada setiap panel, laci *View Third Schedule, band by band*
  (bahagian + carian gaji), laci *View Table 1 and the parameters*, panel
  *Editions on file* `[D]`.
- **3b — "How this was worked out" setiap baris statutori payslip.** Enjin
  melampirkan `working` pada setiap sumbangan (gaji yang dibaca, bahagian/
  kategori, baris jadual yang dipadankan, siling, edisi) dan baris PCB (P, M,
  R, B, n, K2, pelepasan, cukai tahun, MTD tahun) — dibekukan ke dalam
  snapshot payslip (`workings`) dan dipaparkan oleh butang **How this was
  worked out** pada halaman gaji pekerja `[D]`. Baris payslip lama (sebelum
  medan wujud) tidak mempunyainya.
- Ujian: `editions.spec.ts` (terbina dalam = pemalar mengikut rujukan;
  edisi platform terpakai dari tarikhnya dan bukan sebulan sebelumnya;
  LINDUNG mengikut edisi SOCSO; edisi rosak diabaikan; penolakan jurang/
  bahagian hilang), `statutory-table-versions.e2e-spec.ts` (guard, tambah,
  tolak, senarai, resolusi bulan klinik, tarik balik), `payslipWorkings
  .test.tsx`, `statutoryRatesEditions.test.tsx` `[D]`.

### Uji di staging (ikut urutan)

1. **Settings → Statutory rates**: pilih **Jun 2026**; setiap panel menyebut
   *Built-in edition … in force from …*. **View Third Schedule, band by
   band** → Part A → taip 3250 → tujuh baris sekitar band itu.
2. **View Table 1 and the parameters** → Jadual 1 PCB dan parameter
   (pelepasan individu RM9,000, had KWSP RM4,000, bukan pemastautin 30%).
3. **Konsol platform → Statutory Tables → Add an edition**: EIS, 2099,
   berkuat kuasa 2099-01-01, JSON contoh dalam senarai semak (1i). Cuba JSON
   berjurang → ditolak dengan sebab. Tersenarai dengan *Withdraw*.
4. Kembali ke klinik, *Statutory rates* → pilih **Feb 2099** → panel SOCSO &
   EIS menyebut *Platform edition 2099*; pilih **Jun 2026** → *Built-in*.
   **Withdraw** edisi itu di konsol platform.
5. **Payroll → baris pekerja → How this was worked out**: baris EPF/SOCSO/
   EIS/PCB dengan gaji, baris jadual dan edisi.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **Edisi platform dianggap *OFFICIAL_SOURCE_VERIFIED*** untuk cap run
  (memenuhi bar kelulusan): pemilik Kuwick merekod dokumen sumber; tiada
  vektor ujian rasmi dijalankan terhadapnya. Kalau anda mahu bar yang lebih
  tinggi (contoh: edisi platform perlu "disahkan" dahulu sebelum run boleh
  diluluskan), itu kerja lanjutan.
- `[A]` **Edisi platform mesti berkuat kuasa selepas edisi terbina dalam**
  — Kuwick tidak membenarkan angka yang ditaip menggantikan angka yang
  disahkan untuk bulan yang sama atau sebelumnya.
- `[A]` **Kandungan ialah JSON** dalam bentuk yang enjin baca (ditunjukkan
  pada borang); tiada penyunting band demi band — jadual KWSP ada ~1,000
  baris sebahagian dan lebih selamat ditampal dari fail yang disediakan.
- `[A]` PDF payslip **tidak** memuatkan kiraan (hanya halaman web); pekerja
  melihat angka, klinik melihat kiraan.
- `[A]` HRD: kadar beredisi; kelas pendaftaran majikan kekal pada majikan.
- `[D]` **Untuk disemak (tidak diubah):** pemalar enjin
  `DEDUCTION_SPOUSE_CENTS` dalam `apps/api/src/statutory/pcb-2026.ts` ialah
  **RM9,000** ("Exhibit 5"), kini dipaparkan dalam laci PCB sebagai *Spouse
  relief (category 2)*. `[A]` Spesifikasi MTD HASiL yang saya ingat menyebut
  S = RM4,000 untuk pasangan tanpa pendapatan. Saya **tidak** mengubahnya
  kerana ia akan mengubah PCB bulan sedia ada bagi pekerja kategori 2 —
  sila semak terhadap dokumen D1 dan beritahu saya; pembetulan ialah satu
  pemalar + satu edisi baharu, bukan kerja besar.
- `[D]` **Dibaiki sambil lalu:** halaman payslip yang dibuka terus dari
  penanda buku (sebelum baris pekerja tiba) ranap pada nama kosong
  (`initialsOf('')`); kini avatar kosong. Ujian `ui/who.test.ts`.
- `[D]` **Ditangguh ke batch polish:** pada 390px, halaman payslip pekerja
  (`PayrollEmployeePage`) melimpah ke kanan (panel 421px dalam skrin 390px)
  — sedia ada sebelum batch ini; dibaiki dalam Batch 7 (visual sahaja).

---

## Batch 5 — 1 Oktober 2026 — statutori dan payslip (c, d, e)

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master Batch 4 (`61ef48b`). Komit: komit yang menambah bahagian ini (hash
dalam laporan akhir). **Migrasi: satu** — diterapkan dengan *Migrate only
(manual)* sebelum merge.

| Migrasi | Apa | Risiko kepada bulan lepas |
|---|---|---|
| `20261001120000_pcb_additional_and_warning_acknowledgements` | 2 lajur pada `employee_statutory_classifications` (`additional_pcb_cents` lalai 0, `additional_pcb_note`); jadual `payroll_warning_acknowledgements` (RLS + grant `kuwick_app`) | Tiada: lalai 0 = tingkah laku lama; run diluluskan beku `[D]` |

### Apa yang berubah

- **3c — PCB tambahan setiap bulan**, pada kedudukan statutori bertarikh
  (`additionalPcbCents`, `additionalPcbNote`): ditambah **di atas MTD yang
  dikira**, dibawa dalam baris PCB (YTD bulan berikutnya mengiranya sebagai
  cukai dibayar), nota payslip menyebutnya; **tidak** ditambah pada angka
  PCB yang ditaip tangan. Borang *Statutory standing* ada dua medan baharu;
  sejarah versi menunjukkannya `[D]`.
- **3d — Baris tunggakan menamakan bulan ia diperoleh** pada label payslip
  dan register: *Locum fee (December 2025)*; baris bulan ini tanpa akhiran
  `[D]`.
- **3e — Amaran asas EPF diakui sekali setiap keputusan polisi.** Butang
  *Acknowledge* yang sedia ada pada Review kini juga merekod pengakuan
  (`payroll_warning_acknowledgements`, kunci: pilihan asas bertarikh + tahun).
  Bulan yang sama dikira semula dan bulan-bulan berikutnya menunjukkan satu
  baris INFO `EPF_BASIS_ACKNOWLEDGED` (*acknowledged for the year by … on …:
  “…”*), tidak boleh di-*override*; pilihan asas baharu (baris bertarikh
  baharu) atau tahun baharu menanyakannya semula. Dialog *Acknowledge*
  menyatakan liputan ini `[D]`. Audit: `payrollWarning.acknowledged` `[D]`.
- Ujian: `pcb-additional.e2e-spec.ts`, `epf-basis-acknowledgement
  .e2e-spec.ts`, label tunggakan dalam `payroll-input-lines.e2e-spec.ts`,
  fixture `statutory-classification.spec.ts` `[D]`.

### Uji di staging (ikut urutan)

1. **Rekod pekerja → Statutory → Record a statutory standing**: *Additional
   PCB each month* 100, nota *CP38 ref 2026/0001*, tarikh 1 bulan ujian.
   Kira semula bulan: PCB orang itu naik tepat RM100.00; payslip (dan laci
   *Statutory*) menyebut *Includes RM100.00 additional PCB each month*.
2. Orang yang PCB-nya **ditaip tangan** (tiada profil cukai): angka yang
   ditaip kekal — tiada +100.
3. **Prepare → Other income → Add a line** dengan *Earned in* bulan lepas:
   register dan payslip menunjukkan *Nama item (Bulan Tahun)*.
4. **Review**: pada pekerja dengan asas EPF pilihan majikan di bawah
   penilaian, **Acknowledge** dengan sebab. Kira semula: amaran bertukar
   satu baris INFO; mulakan bulan berikutnya: INFO sahaja, tiada amaran.
5. Rekod pilihan asas EPF **baharu** (tarikh bulan berikutnya) → amaran
   ditanya semula untuk bulan itu.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` **PCB tambahan dibawa dalam baris PCB** (bukan baris berasingan) dan
  dikira dalam *X* (MTD dibayar) bulan berikutnya — rawatan yang sama untuk
  arahan CP38 dan permintaan pekerja. Laporan CP39 Kuwick **tiada lajur CP38
  berasingan** (sebelum ini pun tiada); kalau LHDN memerlukan lajur CP38
  dalam fail CP39 anda, itu kerja lanjutan — nota pada kedudukan merekod
  rujukan CP38 untuk sementara.
- `[A]` **Pengakuan terikat pada tahun kalendar** (tahun tempoh gaji) dan pada
  baris pilihan asas bertarikh; pengakuan tidak dipindahkan ke pilihan yang
  disemak semula walaupun isinya sama — pilihan baharu, soalan baharu.
- `[A]` Kod amaran lain (bukan asas EPF) kekal diakui **setiap run** seperti
  sebelum ini; hanya `EPF_BASIS_DISCREPANCY` yang disebut dalam arahan.

---

## Batch 4 — 1 Oktober 2026 — tambah beberapa pekerja sekali gus

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master Batch 3 (`7a0a0d5`). Komit: komit yang menambah bahagian ini (hash dalam laporan akhir). **Migrasi: tiada** —
tiada jadual atau lajur baharu `[D]`.

### Apa yang berubah

- **Satu pintu masuk untuk pekerja baharu.** `POST /workforce/employees/intake`
  menerima 1–200 baris. `commit: false` menyemak sahaja; `commit: true`
  menulis **hanya jika setiap baris bersih**. Setiap baris disemak dengan DTO
  yang sama seperti empat endpoint rekod (`CreateEmployeeDto`,
  `RecordSalaryDto`, `RecordStatutoryClassificationDto`) ditambah apa yang
  endpoint tunggal tidak nampak: IC tidak sah, tarikh lahir bercanggah
  dengan IC, IC/nombor pekerja/e-mel login berganda dalam batch atau sudah
  ada pada rekod, syarikat diarkib, jawatan di-*retire*, cawangan di luar
  skop akaun. Masalah dinamakan pada `index` baris dan `field` sel `[D]`.
- **Penulisan melalui laluan sedia ada**, seorang demi seorang: rekod
  (`employees.create`), syarikat (`assignEmployee`), gaji bertarikh
  (`salaries.record`), kedudukan statutori bertarikh (`standings.record`) —
  jadi penolakan dan baris audit setiap pintu kekal; satu baris audit
  `employee.intake` untuk kumpulan itu `[D]`.
- **Kesediaan gaji** (`readiness.blocking` / `advisory`) dikira pada
  pelayan untuk setiap baris dalam susunan run gaji menolaknya — senarai
  yang dahulu disimpan tangan pada peringkat *Review* borang `[D]`.
- **Grid** `/admin/hr/employees/bulk` (butang **Add several** di
  *Employees*): lajur nama, *Account role*, cawangan, syarikat, tarikh
  mula, dokumen, nombor IC/pasport, tarikh lahir, jantina, gaji bulanan, EPF
  membership, tax residence, kategori PCB, hari rehat, LINDUNG. IC mengisi
  tarikh lahir dan jantina (masih boleh ditaip ganti). **Check rows** dan
  **Add N employees**; masalah di bawah selnya; lajur *Payroll* menyebut
  *Ready for payroll* atau senarai yang run masih akan halang `[D]`.
- **Templat CSV** (tajuk lajur yang sama + satu baris contoh yang diabaikan
  semasa dibaca) dan **Upload CSV** — cawangan dan syarikat dengan nama;
  perkataan biasa diterima (*Sunday*/*Ahad*, *Category 1*/*1*, *RM 2,500*,
  *IC*/*Passport*, *Nurse* → front desk / clinical staff); sel yang tidak
  dapat dibaca ditanda, lajur asing disebut, bukan dibuang senyap `[D]`.
- **Borang Add employee** menghantar satu baris ke endpoint yang sama
  (bukan lagi empat panggilan dari pelayar); penolakan diletak di bawah
  kotaknya pada peringkat yang ada kotak itu `[D]`.
- Keizinan: `hr.employee.manage` untuk masuk; sel gaji ditolak tanpa
  `hr.payroll.view`; login ditolak tanpa `users.manage`; cawangan mengikut
  skop akaun — sama seperti endpoint tunggal `[D]`.
- Ujian: `nric.spec.ts` (pembacaan IC pelayan = pelayar), `employee-intake
  .e2e-spec.ts` (4 ujian: semak tanpa tulis, batch ditolak keseluruhan,
  batch bersih ditulis melalui empat pintu + audit, skop pengurus dan kerani
  HR), `employeeIntake.test.ts`, `bulkEmployees.test.tsx`, borang tunggal
  dikemas kini; laluan `/admin/hr/employees/bulk` dalam jalan Playwright
  *Admin shell* `[D]`.

### Uji di staging (ikut urutan)

1. **Employees → Add several → Template (CSV).** Buka dalam Excel; baris
   contoh ada. Ganti dengan dua pekerja demo: cawangan dan syarikat ditulis
   dengan nama, IC `900101-14-5566` dan `850505-10-5571`, gaji 2500 dan
   2800, *Malaysian citizen*, *Resident*, *Category 1*, *Sunday*. Simpan
   sebagai CSV.
2. **Upload CSV** → dua baris muncul (baris contoh templat tidak); tarikh
   lahir dan jantina terisi dari IC. **Check rows** → kedua-dua *Ready for
   payroll*.
3. Tukar IC baris kedua kepada IC baris pertama → **Check rows** → *The same
   IC is on another row of this batch* di bawah sel itu; **Add 2 employees**
   enggan menulis (*Nothing was written*).
4. Betulkan IC → **Add 2 employees** → mesej *2 employees added*; di
   *Employees* kedua-duanya ada; rekod menunjukkan syarikat, gaji dan
   kedudukan statutori bertarikh dari tarikh mula.
5. **Add employee** (borang tunggal) masih berfungsi; cuba IC yang sama
   dengan pekerja sedia ada → ralat *An employee with this IC is already on
   record* di bawah kotak IC pada peringkat *Personal*.

### Keputusan terbuka / yang saya pilih bagi pihak anda

- `[A]` Grid membawa **Account role** dan **Start date** walaupun bukan
  dalam senarai "lajur yang gaji halang": API menolak rekod tanpa role, dan
  gaji serta kedudukan statutori tidak boleh ditarikhkan tanpa tarikh mula.
- `[A]` Baris yang **berhenti separuh jalan** semasa menulis (contoh: rekod
  dibuat, gaji ditolak oleh pelayan atas sebab yang semakan tidak jangka)
  dilaporkan (`failedAt`, `error`) dan tidak di-*rollback* — sama seperti
  borang tunggal sebelum ini; orang itu wujud dan rekodnya menyebut apa yang
  kurang. Pilihan yang lebih selamat berbanding memadam separuh rekod.
- `[A]` Had **200 baris** satu batch; **Excel `.xlsx` tidak dibaca** — templat
  ialah CSV (Excel membukanya); simpan semula sebagai *CSV UTF-8*.
- `[A]` Alamat dan hubungan kecemasan tidak di grid (ikut arahan); senarai
  kesediaan pada *Review* borang tunggal kekal dikira di pelayar dengan
  perkataan yang sama seperti pelayan (pelayan menyemak semula semasa simpan).

---

## Batch 3 — 1 Oktober 2026

**Cawangan:** `claude/malaysia-payroll-final-validation-h1h6xi`, dibina atas
master `41d7af3` (Batch 2). Komit utama: `0b44ed8` (27), `46e698a` (21),
`1b530b9` (LINDUNG), `26800d8` (5, 6, 7, 9b, 9e, 31, 32), dan komit yang
menambah bahagian ini (30, dokumen). Master dimajukan selepas migrasi
diterapkan — hash tip ada dalam laporan akhir.

**Migrasi (tiga, diterapkan dengan *Migrate only (manual)* sebelum merge):**

| Migrasi | Apa | Risiko kepada bulan lepas |
|---|---|---|
| `20261001090000_pay_component_audience` | enum + 2 lajur pada `pay_components` (lalai *everyone*) | Tiada: setiap item kekal untuk semua `[D]` |
| `20261001100000_festive_public_holidays` | `kind` pada `public_holidays` (lalai *ordinary*), 2 lajur nullable pada `payroll_policies` | Tiada: tiada hari ditanda, tiada angka ditetapkan `[D]` |
| `20261001110000_employee_record_set` | jadual `job_titles` (RLS + grant `kuwick_app`), 6 lajur nullable pada `employee_profiles`, `rest_day_varies` (lalai false) pada `employee_statutory_classifications` | Tiada `[D]` |

Tiada angka EPF, SOCSO, EIS, SKBBK atau PCB yang diluluskan berubah: run yang
diluluskan beku, dan setiap lajur baharu lalai kepada tingkah laku lama `[D]`.

### Apa yang berubah

- **27 — Item gaji menamakan untuk siapa ia.** *Applies to* pada *Payroll
  items*: *Everyone* atau senarai nama. Lajur sendiri, laci, baris yang
  ditaip dan *carry forward* membaca satu senarai yang sama. Baris orang lain
  yang sudah ditaip kekal dibayar dalam *Other income* `[D]`.
- **21 — Cuti umum boleh ditanda *Festive*.** Jenis pada kalendar (boleh
  ditukar kemudian, diaudit); *Festive holiday* multiplier dan *Per festive
  holiday shift* pada rule set, kosong = ikut cuti umum biasa. Hari itu
  sendiri kekal dua hari gaji Akta — tidak boleh ditetapkan (pilihan yang
  lebih selamat; soalan terbuka dalam `HR_HOLIDAY_TYPE_MARKER.md` dicatat
  di bawah, tidak diputuskan untuk anda) `[D]`.
- **LINDUNG — kosong bermaksud *Enrolled*** dan tidak lagi menyekat bulan;
  pengecualian `LINDUNG_PARTICIPATION_UNRECORDED` dibuang; fail-safe untuk
  gaji tanpa band kekal `[D]`.
- **5 — Jawatan klinik sendiri.** *Job* → *Account role*; *Job title* dari
  senarai klinik, tambah di tempat, urus dari butang *Job titles* di
  *Employees*. Senarai bermula dari jawatan yang sudah ditaip `[D]`.
- **6 — Days a week** (5, 5½, 6) direkod dan dipaparkan; pembahagi 26 kekal
  milik rule set (s.60I) `[D]`.
- **7 — Rest day *Varies week to week***: readiness terima, run tidak
  menyekat, baris INFO `REST_DAY_VARIES` menyebut bayaran hari rehat ditaip
  tangan `[D]`.
- **9b — Passport number** di samping IC untuk bukan warganegara; tulis
  sahaja, tidak dipaparkan semula `[D]`.
- **9e — Alamat dipecah**: jalan, poskod, bandar, negeri `[D]`.
- **30 — Company & statutory**: satu cawangan dipilih → syarikat tanpa
  pekerja aktif dilipat di bawah *Show other employers (no staff here) · N* `[D]`.
- **31 — IC mengisi tarikh lahir dan jantina** (Add employee, Complete
  profile); masih boleh ditaip ganti `[D]`.
- **32 — Placeholder** yang kelihatan seperti data sebenar berawalan *e.g.*
  (borang pekerja, PhoneField, borang klinik platform) `[D]`.
- **Dua pembetulan sebelah ujian, dijumpai semasa gate:** (i) `seed-admin-uat.ts`
  — senarai *reset* jadual tenant kini merangkumi `job_titles` (selepas
  `employee_profiles` yang menunjuk kepadanya); tanpa ini, seed UAT enggan
  berjalan kali kedua (semakan liputannya sendiri) — ini juga akan menimpa
  *HR UAT seed* di staging kalau dijalankan `[D]`; (ii) `me-self-service
  .e2e-spec.ts` — tetingkap kehadiran dilukis sekitar hari ini, bukan
  September yang ditaip (merah pada 1 Oktober tanpa apa-apa yang salah)
  `[D]`. Tiga kegagalan Playwright pada 1 Oktober (bulan yang di-seed,
  *Reversed* pada *Payments*, baris *Profitability*) berpunca dari data seed
  yang tinggal di September; selepas seed semula tempatan, kelima-lima spec
  (termasuk dua yang sebelum ini disangka kegagalan sedia ada) lulus `[D]`.

### Uji di staging (ikut urutan)

1. **Employees → Add employee.** Taip IC `900101-14-5567`: *Date of birth* jadi
   1 Jan 1990, *Gender* *Male*. Pilih *Account role*, kemudian *Job title*
   (tekan *Add a job title* kalau senarai kosong), *Days a week* 5½, alamat
   penuh. Pada *Pay & Statutory* pilih *Rest day* *Varies week to week*.
   *Review* tidak sebut *No rest day*. Simpan; rekod menunjukkan semuanya.
2. **Employees → Job titles.** Tukar nama satu jawatan → rekod pekerja ikut
   berubah. *Retire* satu → hilang dari borang, kekal pada pemegang.
3. **Settings → Payroll items.** *Applies to* pada *Director's fee* →
   *Selected employees only*, pilih seorang. Buka bulan: petak hanya pada
   orang itu, orang lain **—**. Laci *Other income* orang lain tidak
   menawarkan item itu.
4. **Settings → Public holidays.** *Mark festive* pada satu cuti bulan ujian;
   *Settings → Payroll policies* → rule set lalai → *Festive holiday* 4.
   Kira semula bulan yang ada hari itu dikerjakan: payslip ada *Festive
   holiday pay*; cuti umum biasa kekal 3×.
5. **Settings → Company & statutory.** Pilih satu cawangan: syarikat tanpa
   pekerja aktif di situ dilipat; tekan *Show other employers*.
   Juga: pekerja dengan LINDUNG kosong tidak lagi menyekat bulan (SKBBK
   dipotong seperti *Enrolled*).

### Keputusan terbuka / yang saya pilih bagi pihak anda

- **Hari festive — jam atau hari?** `[A]` Saya tafsirkan "Raya berbeza"
  sebagai angka klinik untuk **jam melebihi jam biasa** (dan shift dalam mod
  kadar klinik). Angka **hari** (dua hari gaji) kekal Akta, tidak boleh
  ditetapkan. Kalau anda mahu "tiga hari gaji untuk Raya", itu kerja
  seterusnya.
- **Rest day varies** `[A]` — run tidak mengharga hari rehat secara automatik
  untuk orang itu (tiada hari minggu yang boleh dipadankan); baris INFO
  setiap bulan. Alternatif: baca roster untuk menentukan hari rehat — belum
  dibina.
- **Days a week tidak mengubah kiraan** `[D]`: pembahagi ORP 26 ditetapkan
  s.60I(1A); hari kelima/keenam tidak bekerja diharga sebagai hari biasa
  (Akta tiada konsep "off day").
- **Audience mengikut kategori** (Doktor/Klinikal/…) tidak dibina; senarai
  nama sahaja. Pekerja baharu perlu ditambah ke senarai item secara manual.
- **Job titles tanpa kad Settings** — diurus dari butang *Job titles* di
  *Employees* supaya kad Settings kekal enam (ujian dan navigasi sedia ada).
- Dari Batch 2, masih terbuka: siapa memegang `order.fulfil` dan
  `procurement.manage`; kategori *Clinic manager*; run tenant-wide lama.
