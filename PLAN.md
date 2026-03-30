# hyreMe — Agentic Hiring Platform PoC

## Context

Building a proof-of-concept frontend for an ideathon. hyreMe is a blockchain-based agentic hiring platform that helps Indonesian citizens find jobs more easily — whether through human recruiters or AI agents. Inspired by hyreagent.fun (concept) and Placed/Fuzu (design direction). Frontend-only, mock data, flow must be clear to judges. Target audience: Indonesian government / ideathon judges.

**Constraints:**
- No backend, no real wallet integration, no real blockchain transactions
- All data is mocked — the goal is to demonstrate the UX flow convincingly
- Must be demoable within 5-7 minutes (judges have limited attention)
- Bahasa Indonesia as primary UI language, code and docs in English

---

## Mengapa hyreMe Harus Ada Sekarang

### Ancaman: AI Menghilangkan Jutaan Pekerjaan

Dunia sedang menghadapi disrupsi tenaga kerja terbesar dalam sejarah modern. Data dan riset global menunjukkan:

**Data Global:**
- **92 juta pekerjaan** akan ter-displace secara global hingga 2030, sementara **170 juta pekerjaan baru** tercipta — net gain 78 juta, tapi yang terdampak belum tentu bisa mengisi yang baru (World Economic Forum, Future of Jobs Report 2025)
- **2 juta pekerja manufaktur** sudah digantikan robotics berbasis AI di 2026 (MIT & Boston University)
- **55.000 pemutusan kerja** di AS tahun 2025 secara eksplisit disebabkan AI (Challenger, Gray & Christmas)
- Goldman Sachs memproyeksikan **6-7% tenaga kerja AS** akan ter-displace selama transisi adopsi AI
- **86% bisnis** diperkirakan terdampak AI pada 2030 (WEF)
- Pada 2028, **50% posisi middle management** diprediksi dieliminasi oleh AI (Gartner)

**Sektor Paling Terdampak:**

| Sektor | Risiko Otomasi | Detail |
|--------|---------------|--------|
| **Customer Service & Call Center** | 80% | Chatbot & voice agent menggantikan tier-1 support |
| **Data Entry & Administrasi** | 95% | 7.5 juta pekerjaan terancam hilang 2027 |
| **Retail & Kasir** | 60-65% | Self-checkout, digital payment |
| **Perbankan & Keuangan** | 54% | Loan processing, analisis, trading otomatis |
| **Legal Support** | 80% | Paralegal & legal research terotomasi |
| **Manufacturing** | Tinggi | 20 juta pekerjaan manufaktur terancam 2030 (Oxford Economics) |
| **Healthcare (administratif)** | 40-99% | Medical transcription 99% otomatis, coding 40% |
| **Tech & Knowledge Workers** | Meningkat | Programmer, desainer, konsultan — sektor yang justru pertama terdampak |

**Dampak ke Pekerja Muda & Entry-Level:**
- Pekerja muda (20-30 tahun) di sektor teknologi mengalami kenaikan pengangguran **3 percentage points** lebih tinggi dari rata-rata sejak awal 2025 (Goldman Sachs)
- Fresh graduate dan entry-level paling terdampak karena AI menggantikan task-task dasar yang biasanya menjadi batu loncatan karir
- J.P. Morgan: sektor cloud, web search, dan computer systems design **berhenti tumbuh** sejak akhir 2022 (setelah rilis ChatGPT)

### Kondisi Indonesia: Bom Waktu yang Nyata

Indonesia menghadapi krisis ketenagakerjaan struktural yang bertemu dengan gelombang AI:

- **7,28 juta** warga Indonesia menganggur (BPS, Februari 2025), naik 80.000 dari tahun sebelumnya
- **Tingkat pengangguran muda (15-24 tahun): 16,26%** — tertinggi di Asia Tenggara, lebih dari 2x Thailand dan Vietnam
- **1,01 juta sarjana** menganggur di awal 2025 — fenomena "educated unemployment"
- **59,4% pekerja** berada di sektor informal tanpa perlindungan hukum/sosial
- Gen Z menjadi kelompok **paling terdampak** pengangguran
- Disparitas regional masif — peluang terkonsentrasi di Jawa, sementara 17.000+ pulau kekurangan akses
- Pertumbuhan ekonomi ~5% **tidak cukup menyerap** angkatan kerja baru (Jakarta Post: "Growth has not been a reliable absorber of youth labor")
- Pemerintah (Presiden Prabowo) sudah membentuk satgas pengangguran — hyreMe bisa menjadi bagian solusi

### Thesis hyreMe: Membalikkan Ancaman Menjadi Peluang

> **"AI mengambil pekerjaan? Kita gunakan AI untuk membantu manusia MENDAPATKAN pekerjaan."**

Daripada melawan AI, hyreMe memanfaatkan AI Agents sebagai **co-pilot** bagi pencari kerja DAN perekrut. Ini bukan platform job listing biasa — ini adalah **platform agentic** di mana setiap user punya AI agent yang bekerja 24/7 untuk kepentingan mereka.

---

## Core Concept

hyreMe menggabungkan tiga pilar:
- **AI Agents sebagai Co-Pilot** — Setiap pencari kerja dan rekruter punya AI agent yang bertindak atas nama mereka, 24/7
- **Verified Identity** (inspired by PopCard) — kredensial on-chain, skill badges, compatibility scoring
- **Blockchain Trust** — escrow pembayaran, reputasi Soulbound NFT, data immutable

### Peran AI Agents — Detail

#### 🧑‍💼 Agent untuk Pencari Kerja ("Job Agent")

AI agent yang bertindak sebagai **personal career assistant**, memaksimalkan potensi manusia mendapatkan pekerjaan:

| Kemampuan Agent | Apa yang Dilakukan | Kenapa Penting |
|----------------|-------------------|----------------|
| **Smart Job Matching** | Memindai ribuan lowongan dan merekomendasikan yang paling cocok berdasarkan skills, pengalaman, career goals, dan lokasi | Pencari kerja tidak perlu scroll ratusan listing — agent menemukan yang relevan |
| **Resume/CV Optimizer** | Menganalisis CV dan menyarankan perbaikan agar sesuai dengan lowongan target, ATS-friendly | 75% CV ditolak ATS sebelum dibaca manusia — agent memastikan CV lolos |
| **Auto-Apply (dengan persetujuan)** | Agent melamar pekerjaan atas nama user setelah user approve — mengisi form, customize cover letter | Hemat 80% waktu lamaran (referensi: Jobright, LazyApply) |
| **Interview Preparation** | Simulasi interview, latihan pertanyaan berdasarkan job description, feedback real-time | Meningkatkan confidence dan performa interview |
| **Career Path Advisor** | Menganalisis tren pasar kerja dan merekomendasikan skills yang perlu dikembangkan | Membantu user tetap relevan di era AI |
| **Application Tracker** | Melacak semua lamaran, status, dan follow-up secara otomatis | Tidak ada lamaran yang terlewat atau ghosted |
| **Salary Negotiation Insights** | Memberikan benchmark gaji berdasarkan role, lokasi, dan pengalaman | User tidak underpaid karena kurang informasi |

#### 🏢 Agent untuk HR/Rekruter ("HR Agent")

AI agent yang menjadi **asisten rekrutmen**, mempercepat proses tanpa menggantikan keputusan manusia:

| Kemampuan Agent | Apa yang Dilakukan | Kenapa Penting |
|----------------|-------------------|----------------|
| **Candidate Sourcing** | Memindai talent pool, profil kandidat, dan menemukan yang memenuhi kriteria | Mengurangi waktu sourcing dari minggu menjadi jam |
| **Resume Screening & Ranking** | Membaca ribuan CV dalam detik, ranking berdasarkan fit score | McKinsey: otomasi screening bisa kurangi biaya rekrutmen hingga 40% |
| **Pre-screening Chat** | Agent melakukan interview awal via chat — pertanyaan kualifikasi, ketersediaan, ekspektasi gaji | Recruiter hanya bicara dengan kandidat yang sudah tersaring |
| **Personalized Outreach** | Mengirim pesan personal ke kandidat pasif yang cocok | 75% kandidat terbaik adalah passive candidate (Moonhub) |
| **Interview Scheduling** | Otomatis cek ketersediaan recruiter & kandidat, jadwalkan interview | Menghilangkan back-and-forth email scheduling |
| **Candidate Analytics** | Memberikan insight: skills gap analysis, culture fit scoring, compatibility breakdown | Keputusan berbasis data, bukan gut feeling saja |
| **Pipeline Monitoring** | Tracking kandidat di setiap tahap hiring funnel, alert jika ada drop-off | Tidak ada kandidat bagus yang hilang karena lambat follow-up |

**Data Pendukung:**
- Moonhub AI: klien melakukan interview **80% kandidat** yang dipresentasikan, dengan **50% pengurangan time-to-hire**
- 93% Fortune 500 CHRO sudah menggunakan AI di operasi HR (Gallup)
- Deloitte: 25% perusahaan yang pakai AI akan pilot agentic AI di 2025, naik ke 50% di 2027
- AI bisa memotong **time-to-fill hingga 40%** (VBeyond Corporation)
- 97% perusahaan yang adopsi automated hiring melihat scheduling lebih cepat dan drop-off lebih sedikit (HBR)

### ⚖️ Prinsip Utama: Manusia Tetap Decision Maker

> **"AI mempercepat proses, manusia membuat keputusan."**

hyreMe didesain dengan prinsip bahwa **HR/rekruter tetap yang memilih pekerja**, bukan AI agent. Alasannya:

1. **Emotional Intelligence** — Rekrutmen melibatkan penilaian karakter, chemistry tim, motivasi personal — hal yang AI tidak bisa ukur dengan akurat
2. **Cultural Fit** — Kesesuaian budaya perusahaan butuh penilaian manusia yang nuanced
3. **Ethical Responsibility** — Keputusan hiring berdampak besar pada hidup seseorang — tanggung jawab ini harus di tangan manusia
4. **Bias Mitigation** — AI bisa melanggengkan bias dari data historis — manusia perlu menjadi check & balance terakhir
5. **Legal Compliance** — Banyak regulasi ketenagakerjaan yang mengharuskan human oversight dalam keputusan hiring

**Bagaimana ini bekerja di hyreMe:**
- AI agent melakukan **screening, ranking, dan rekomendasi** — menampilkan TOP 3-5 kandidat dengan penjelasan
- HR/rekruter **review, interview, dan memutuskan** — dengan data lengkap dari agent
- **Semua keputusan final ada di tangan manusia** — agent tidak pernah auto-hire
- Agent memberikan **reasoning transparan** ("Kenapa kandidat ini cocok") agar HR bisa evaluate dengan informasi lengkap

Ini sejalan dengan pendekatan global:
- Indeed: "Hiring is a fundamentally human process, and humans will always have vital roles to play"
- Phenom: AI agents "augment recruiter efficiency and candidate engagement" — bukan menggantikan
- Chicago Booth research: Dalam studi 70,000+ pelamar dengan AI interview, "the final hiring decision was made by a human recruiter"

---

### Model Perekrutan

Satu flow perekrutan dengan AI agent sebagai co-pilot (bukan decision maker):

**Rekruter:**
1. Posting lowongan (full-time / part-time / project)
2. **HR Agent** otomatis screening & ranking kandidat dari talent pool
3. HR review hasil screening + verified credentials — **HR yang memutuskan, bukan AI**
4. Interview kandidat terpilih
5. Pilih kandidat → buat kontrak

**Job Seeker:**
1. Daftar, buat profil, verifikasi credentials (PopCard optional)
2. **Job Agent** otomatis memindai lowongan & merekomendasikan yang cocok
3. **Job Agent** bisa auto-apply (dengan persetujuan user) — optimize CV, customize cover letter
4. Browse lowongan sendiri / terekspos ke rekruter via talent pool
5. Terpilih → interview dengan HR (manusia) → kontrak

---

## Problem Statement — Untuk Deck & Presentasi

### 5 Masalah Utama yang hyreMe Selesaikan

#### Problem 1: Pengangguran Muda Indonesia adalah Krisis Struktural
- **7,28 juta** menganggur, **16,26%** pengangguran muda (tertinggi di ASEAN)
- **1,01 juta** sarjana menganggur — pendidikan tinggi tidak menjamin pekerjaan
- Skill mismatch masif: kurikulum universitas tidak sesuai kebutuhan industri
- Disparitas regional: peluang terkonsentrasi di Jawa, 17.000+ pulau tertinggal
- **hyreMe solve:** AI agent mempertemukan talent dengan peluang secara proaktif — tidak perlu di Jakarta untuk mendapat akses ke job market nasional. Agent merekomendasikan reskilling path berdasarkan tren market.

#### Problem 2: Proses Rekrutmen Lambat, Mahal, dan Manual
- Recruiter menghabiskan **60-70% waktu** untuk task manual: screening CV, scheduling, email follow-up
- Average time-to-hire di Indonesia: **30-45 hari** — kandidat bagus sudah diambil kompetitor
- Biaya per-hire tinggi: agency fee 15-25% gaji tahunan
- 52% kandidat menolak offer jika proses rekrutmen lambat
- **hyreMe solve:** HR Agent mengotomasi screening ribuan CV dalam detik, menjadwalkan interview otomatis, dan melakukan pre-screening chat. Time-to-hire turun hingga **40%**, biaya turun signifikan karena 5% platform fee vs 20% agency fee.

#### Problem 3: Tidak Ada Trust & Verifikasi di Pasar Kerja
- CV bisa dipalsukan — **85% HR manager** pernah menemukan informasi tidak benar di CV
- Sertifikasi sulit diverifikasi secara real-time
- Freelancer/pekerja kontrak sering di-ghosting atau dibayar telat
- Reputasi pekerja terkunci di satu platform (LinkedIn, Upwork) — pindah platform = mulai dari nol
- **hyreMe solve:** Kredensial terverifikasi on-chain via PopCard, Soulbound NFT reputation yang portable dan immutable. Escrow IDRX (stablecoin Rupiah) untuk project-based menjamin pembayaran dalam mata uang lokal.

#### Problem 4: AI Menghilangkan Pekerjaan, Tapi Tidak Ada Yang Membantu Transisi
- 92 juta pekerjaan global terdisplace, 14% pekerja harus ganti karir (McKinsey)
- Fresh graduate entry-level paling terdampak — AI menggantikan task-task pemula
- Pekerja yang terdisplace tidak tahu harus belajar apa untuk tetap relevan
- **hyreMe solve:** Job Agent tidak hanya carikan kerja, tapi juga jadi **Career Advisor** — rekomendasi skill yang harus dipelajari berdasarkan tren AI & market, reskilling pathway, dan job matching ke pekerjaan baru yang tercipta oleh AI.

#### Problem 5: Platform Hiring Tradisional Tidak Siap untuk Era Agentic
- LinkedIn, JobStreet, Glints = job listing statis — user harus cari sendiri
- Tidak ada personalisasi mendalam — rekomendasi berdasarkan keyword, bukan pemahaman karir
- Platform fees mahal (Upwork/Fiverr: 20%)
- Data & reputasi terkunci di platform — lock-in effect
- **hyreMe solve:** Platform pertama di Indonesia yang menggabungkan **AI agents + blockchain + verified credentials**. Agents yang benar-benar bertindak (auto-apply, outreach, scheduling), bukan hanya filter. Reputasi portable via Soulbound NFT.

### Pitch One-Liner Options (pilih salah satu untuk presentasi):

1. *"9,9 juta warga Indonesia menganggur. AI akan menghilangkan jutaan pekerjaan lagi. hyreMe membalikkan ancaman ini — menggunakan AI agents untuk membantu manusia MENDAPATKAN pekerjaan, bukan kehilangannya."*

2. *"Di era di mana AI mengancam pekerjaan, hyreMe menjadikan AI sebagai sekutu pencari kerja — agent personal yang bekerja 24/7 mempersiapkan, melamarkan, dan mencocokkan Anda dengan pekerjaan yang tepat."*

3. *"Rekrutmen di Indonesia masih manual, lambat, dan penuh ketidakpercayaan. hyreMe menggabungkan AI agents dan blockchain untuk membuat proses hiring 40% lebih cepat, 75% lebih murah, dan 100% lebih transparan."*

---

## Business Revenue Model — Untuk Presentasi & Scale-up

### Posisi hyreMe: Platform Teknologi, BUKAN Recruitment Agency

> **Antisipasi pertanyaan juri: "Kalau begitu hyreMe ini agency dong?"**

**TIDAK.** hyreMe adalah **technology platform (marketplace + AI tools)** — bukan recruitment agency. Perbedaan fundamental:

| | Recruitment Agency | hyreMe (Tech Platform) |
|---|---|---|
| **Siapa yang cari kandidat?** | Karyawan agency (headhunter manusia) | AI agents + user sendiri |
| **Siapa yang interview?** | Agency lalu rekomendasikan ke klien | HR perusahaan langsung |
| **Model bisnis** | Fee per-placement (15-25% gaji tahunan) | Subscription + escrow fee (5%) |
| **Scalability** | Linear — tambah headhunter = tambah biaya | Exponential — 1 AI agent melayani ribuan user |
| **Hubungan** | Agency ↔ Company (pencari kerja = inventory) | Pencari Kerja ↔ Company (hyreMe = enabler) |
| **Analogi** | Agen properti yang carikan rumah | Tokopedia/Shopee — marketplace yang mempertemukan |
| **Kontrol** | Agency memilih siapa yang direkomendasikan | User (seeker & recruiter) punya kontrol penuh |

**Analogi paling tepat untuk juri:**
- hyreMe itu seperti **Tokopedia untuk tenaga kerja** — kami tidak menjual talent, kami menyediakan platform + AI tools agar kedua sisi bisa bertemu secara efisien
- Sama seperti Gojek bukan perusahaan transportasi tapi tech platform — hyreMe bukan agency tapi **AI-powered hiring infrastructure**
- Agency menjual jasa rekrutmen. hyreMe menjual **teknologi dan tools** yang membuat rekrutmen 10x lebih efisien

---

### Ekosistem Platform: Dari Mana Job Agent Cari Kerja?

> **Antisipasi pertanyaan juri: "Agent mencari kerja dari mana?"**

hyreMe adalah **two-sided marketplace** — kedua sisi saling membutuhkan:

```
┌─────────────────────────────────────────────────────────────┐
│                    EKOSISTEM hyreMe                          │
│                                                             │
│  ┌──────────────┐          ┌──────────────────┐             │
│  │  PERUSAHAAN  │          │   PENCARI KERJA  │             │
│  │              │          │                  │             │
│  │  Company     │◄────────►│  Talent Profile  │             │
│  │  Profile     │  MATCH   │  + CV + Portfolio│             │
│  │  + Job Posts │          │  + Credentials   │             │
│  │              │          │                  │             │
│  │  HR Agent ───┤          ├──► Job Agent     │             │
│  │  (screening) │          │  (auto-apply,    │             │
│  │              │          │   recommending)  │             │
│  └──────────────┘          └──────────────────┘             │
│                                                             │
│              ┌──────────────────────┐                       │
│              │    hyreMe PLATFORM   │                       │
│              │  - Job Board (semua  │                       │
│              │    lowongan aktif)   │                       │
│              │  - Talent Pool       │                       │
│              │  - AI Matching       │                       │
│              │  - Escrow & Contract │                       │
│              │  - Verified Creds    │                       │
│              └──────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

**Setiap perusahaan/rekruter di hyreMe memiliki:**

1. **Company Profile Page** (bisa dilihat oleh semua seeker)
   - Nama, logo, deskripsi, industri, ukuran perusahaan
   - Lokasi & work arrangement (on-site/remote/hybrid)
   - Company culture & values
   - Rating & review dari karyawan/pekerja sebelumnya
   - Lowongan aktif yang sedang dibuka
   - Verified company badge (jika terverifikasi on-chain)

2. **Job Listings** (visible di Job Board)
   - Setiap lowongan yang dipost perusahaan masuk ke **public Job Board**
   - Job Agent seeker memindai **seluruh Job Board** untuk menemukan match
   - Lowongan juga bisa di-browse manual oleh seeker

**Flow lengkap — dari mana agent seeker cari kerja:**

```
Perusahaan post lowongan di hyreMe
        ↓
Lowongan masuk ke Job Board (public, searchable)
        ↓
Job Agent seeker memindai SEMUA lowongan aktif
        ↓
Agent mencocokkan: skills seeker ↔ requirements lowongan
        ↓
Agent memberikan rekomendasi ranked ke seeker
        ↓
Seeker review → approve → Agent auto-apply (atau manual apply)
        ↓
HR Agent perusahaan menerima lamaran → screening → ranking
        ↓
HR (manusia) review top candidates → interview → hire
```

---

### Bagaimana Agent Menentukan CV Bagus? (Matching Intelligence)

> **Antisipasi pertanyaan juri: "Setiap company punya kriteria berbeda, bagaimana agent tahu CV mana yang bagus?"**

Agent TIDAK menggunakan satu standar universal. Agent belajar dari **konteks spesifik setiap lowongan dan perusahaan:**

#### Sisi HR Agent (Screening untuk Perusahaan)

```
INPUT yang digunakan HR Agent:
│
├── 1. JOB DESCRIPTION (dari recruiter)
│   ├── Required skills & experience level
│   ├── Nice-to-have skills
│   ├── Job type, salary range, location
│   └── Custom requirements (e.g. "harus bisa Bahasa Mandarin")
│
├── 2. COMPANY CONTEXT
│   ├── Industri & ukuran perusahaan
│   ├── Culture values (dari company profile)
│   ├── Hiring history — pola siapa yang pernah dihire & berhasil
│   └── Feedback loop — recruiter bisa "thumbs up/down" rekomendasi agent
│
├── 3. RECRUITER PREFERENCES (bisa dikustomisasi)
│   ├── Prioritas: skill vs pengalaman vs culture fit
│   ├── Bobot scoring yang bisa diatur (e.g. skill 40%, exp 30%, fit 30%)
│   ├── Dealbreakers (e.g. "minimal 3 tahun pengalaman")
│   └── Preferred certifications atau background
│
└── OUTPUT: Ranked candidates + penjelasan per kandidat
    ├── Match score (0-100%)
    ├── Breakdown: skills %, experience %, availability %, culture fit %
    ├── "Kenapa cocok" narrative
    └── Red flags (jika ada)
```

**Kuncinya: HR Agent itu CUSTOMIZABLE per lowongan.** Recruiter bisa:
- Set bobot scoring sendiri (company A prioritaskan skill, company B prioritaskan cultural fit)
- Tambahkan dealbreaker rules ("harus punya sertifikasi X")
- Berikan feedback ke agent setiap kali approve/reject kandidat → agent belajar preferensi recruiter
- Ini sama seperti cara Indeed Talent Scout bekerja: "learns from intake notes or a sample resume you provide"

#### Sisi Job Agent (Rekomendasi untuk Seeker)

```
INPUT yang digunakan Job Agent:
│
├── 1. PROFIL SEEKER
│   ├── Skills (self-reported + verified via PopCard)
│   ├── Pengalaman kerja & portfolio
│   ├── Pendidikan & sertifikasi
│   └── Lokasi & work preference (remote/on-site/hybrid)
│
├── 2. CAREER GOALS (diset seeker)
│   ├── Target role / posisi
│   ├── Target industri
│   ├── Salary expectation
│   └── Growth direction ("mau jadi tech lead", "mau pindah ke PM")
│
├── 3. BEHAVIORAL SIGNALS
│   ├── Lowongan apa yang pernah di-klik/apply
│   ├── Lowongan apa yang di-skip
│   └── Feedback: "not relevant" / "interested"
│
└── OUTPUT: Ranked job recommendations + penjelasan
    ├── Match score (0-100%)
    ├── "Kenapa cocok untuk kamu"
    ├── Skills gap alert ("kamu kurang skill X untuk lowongan ini")
    └── "Tips melamar" per lowongan
```

---

### Skill Verification Framework — Bagaimana Agent Tahu Skill Itu Asli?

> **Masalah: 85% HR manager pernah menemukan informasi tidak benar di CV. Kalau agent tidak bisa bedakan skill asli vs overclaim, platform tidak ada bedanya dengan LinkedIn yang self-reported.**

hyreMe menggunakan **5-Layer Verification System** — tidak semua skill bisa diverifikasi dengan cara yang sama, jadi butuh multi-layer:

#### Layer 1: AI-Powered Skill Assessment (Platform-Native Test)

Yang paling bisa dikontrol hyreMe — test langsung di platform:

```
Seeker claim: "Expert di React"
                │
                ▼
   ┌─── AI SKILL ASSESSMENT ─────────────────────┐
   │                                              │
   │  📝 Adaptive Test (AI-generated, anti-cheat) │
   │  ├── Level 1: Multiple choice (basic)        │
   │  ├── Level 2: Code challenge (intermediate)  │
   │  ├── Level 3: Live debugging / build task     │
   │  └── Level 4: System design (expert)         │
   │                                              │
   │  Test adaptif — kalau jawab benar, soal makin │
   │  sulit. Kalau salah, turun level. Hasil akhir │
   │  menentukan level: beginner/intermediate/expert│
   │                                              │
   │  Anti-cheat:                                  │
   │  ├── Timer ketat per soal                     │
   │  ├── AI detect copy-paste dari ChatGPT        │
   │  │   (analyze typing pattern, response time)  │
   │  ├── Randomized soal dari pool besar           │
   │  ├── Proctoring opsional (webcam + screen)    │
   │  └── Follow-up oral question dari AI agent    │
   │      "Jelaskan kenapa kamu pilih useEffect     │
   │       di sini, bukan useMemo?"                │
   │                                              │
   │  Output: Verified Skill Badge on-chain        │
   │  "React — Intermediate ✓ (Score: 78/100)"    │
   │  Badge ini di-mint sebagai cNFT               │
   └──────────────────────────────────────────────┘
```

**Kategori test yang tersedia:**

| Kategori | Contoh Skill | Metode Test |
|----------|-------------|-------------|
| **Programming** | React, Python, Solidity, SQL | Coding challenge + live debugging |
| **Bahasa** | English, Mandarin, Japanese | Reading + writing + AI conversation test |
| **Design** | Figma, UI/UX | Design challenge: "Redesign halaman ini dalam 30 menit" |
| **Data** | Excel, SQL, Analytics | Dataset challenge: "Analisis data ini, buat insight" |
| **Marketing** | SEO, Copywriting, Ads | Case study: "Buat strategi untuk brand X" |
| **Soft Skills** | Communication, Problem Solving | AI behavioral interview + scenario-based |

#### Layer 2: Portfolio & Work Sample Verification (AI Agent Review)

Bukan cuma lihat portfolio ada — tapi **AI agent analisis kualitas:**

```
Seeker upload portfolio: "Saya buat website e-commerce"
                │
                ▼
   ┌─── AI PORTFOLIO ANALYZER ───────────────────┐
   │                                              │
   │  🔎 Yang dicek AI:                           │
   │                                              │
   │  1. Code Quality (jika ada GitHub link)       │
   │     → Analyze: clean code, best practices,   │
   │       commit history (apakah memang dia yang  │
   │       code, atau fork orang lain?)            │
   │     → Red flag: repo di-fork, commit cuma 1,  │
   │       code quality tidak konsisten            │
   │                                              │
   │  2. Design Quality (jika ada Figma/Dribbble)  │
   │     → Analyze: consistency, UX patterns,      │
   │       responsiveness, accessibility           │
   │     → Red flag: semua project mirip template  │
   │                                              │
   │  3. Live Project Check                        │
   │     → Cek apakah URL masih live               │
   │     → Analyze: performance, teknologi yang    │
   │       dipakai (cocok dengan claim?)           │
   │     → Red flag: website pakai WordPress tapi  │
   │       claim "Expert React Developer"          │
   │                                              │
   │  4. Cross-reference                           │
   │     → Cocokkan skill di CV dengan portfolio   │
   │     → "Claim expert Python tapi semua project │
   │       pakai JavaScript" → flag mismatch       │
   │                                              │
   │  Output: Portfolio Credibility Score (0-100)  │
   │  + Detail breakdown per project               │
   └──────────────────────────────────────────────┘
```

#### Layer 3: Credential Verification (On-Chain via Program 3)

Verifikasi formal dari institusi penerbit:

```
Tipe Credential:
│
├── 🎓 Pendidikan
│   ├── Ijazah universitas → verified via API kampus / PopCard
│   ├── Transkrip nilai → hash on-chain, detail off-chain
│   └── Sertifikat bootcamp (Hacktiv8, Binar, dll)
│       → Issuer register di hyreMe → issue credential on-chain
│
├── 📜 Sertifikasi Profesional
│   ├── Google Certificates, AWS, Azure → API verification
│   ├── TOEFL/IELTS → Score verified via issuer API
│   └── Sertifikasi industri (PMP, CFA, dll)
│       → Manual verify + hash on-chain
│
├── 🏆 Platform Credentials (Earned di hyreMe)
│   ├── Skill assessment results → otomatis on-chain
│   ├── Completed contracts → otomatis dari Program 5
│   └── Endorsements dari employer → otomatis dari Program 2
│
└── 🔗 External Platform Import
    ├── GitHub stats (contributions, stars, languages)
    ├── LeetCode / HackerRank ranking
    ├── Kaggle competitions
    └── Stack Overflow reputation
```

#### Layer 4: Proof of Work History (On-Chain Track Record)

Skill dibuktikan oleh **riwayat kerja nyata di hyreMe** — ini yang paling powerful:

```
Seeker selesaikan 5 project React di hyreMe
                │
                ▼
   Otomatis tercatat on-chain (Program 5):
   ├── Project 1: E-commerce (React) — Rating 4.8 ⭐
   ├── Project 2: Dashboard (React + TypeScript) — Rating 4.5 ⭐
   ├── Project 3: Mobile app (React Native) — Rating 5.0 ⭐
   ├── Project 4: Landing page (React) — Rating 4.7 ⭐
   └── Project 5: SaaS platform (React) — Rating 4.9 ⭐
                │
                ▼
   AI agent calculate:
   ├── "5 completed React projects, avg rating 4.78"
   ├── "Consistent delivery, on-time rate 100%"
   └── Conclusion: "React — Expert ✓ (Proven by Work)"
                │
                ▼
   Ini TIDAK BISA di-fake karena:
   ├── Setiap project = real contract + real employer
   ├── Rating dari employer (bukan self-reported)
   ├── Record immutable on-chain
   └── AI cross-check: deliverables vs skills used
```

**Ini adalah moat terbesar hyreMe:** Semakin lama seeker di platform, semakin kuat proof of skill mereka.

#### Layer 5: Peer & Employer Endorsement (On-Chain Social Proof)

Seperti LinkedIn endorsement, tapi **on-chain dan weighted:**

```
Endorsement System:
│
├── Employer Endorsement (Bobot: Tinggi)
│   → Recruiter/HR yang pernah hire seeker bisa endorse skill
│   → "Saya confirm: [Nama] excellent di React"
│   → Di-sign dengan wallet employer → on-chain, immutable
│   → Bobot lebih tinggi karena employer = orang yang kerja langsung
│
├── Peer Endorsement (Bobot: Sedang)
│   → Sesama pekerja yang pernah 1 project bisa endorse
│   → Hanya bisa endorse orang yang pernah 1 kontrak
│   → Mencegah endorsement palsu antar teman
│
└── Skill Staking (Bobot: Validasi)
    → Seeker "stake" reputasi mereka di skill tertentu
    → Jika employer rate rendah di skill yang di-stake
      → Reputation score turun lebih banyak
    → Ini membuat seeker hanya claim skill yang benar-benar dikuasai
    → "Berani stake reputasi = berani dibuktikan"
```

#### Bagaimana 5 Layer Bekerja Bersama — Skill Confidence Score

```
Profil Seeker: Budi — "React Expert"

┌─────────────────────────────────────────────────────────┐
│  SKILL: React                                            │
│                                                          │
│  ✅ Layer 1: Skill Assessment — Score 85/100 (Expert)    │
│  ✅ Layer 2: Portfolio — 3 live projects analyzed by AI  │
│              GitHub: 200+ commits, clean code pattern    │
│  ✅ Layer 3: Credential — Google Frontend Certificate    │
│              Hacktiv8 Bootcamp Graduate (verified)       │
│  ✅ Layer 4: Work History — 5 completed React contracts  │
│              Avg rating 4.78, 100% on-time               │
│  ✅ Layer 5: Endorsements — 3 employer, 5 peer           │
│                                                          │
│  ═══════════════════════════════════════════              │
│  SKILL CONFIDENCE SCORE: 94/100 ████████████████░░ 94%  │
│  VERIFICATION LEVEL: ⭐⭐⭐⭐⭐ PROVEN EXPERT              │
│  ═══════════════════════════════════════════              │
│                                                          │
│  Badge: "React Expert — Verified & Proven ✓"             │
│  (Soulbound cNFT on-chain)                               │
└─────────────────────────────────────────────────────────┘

vs.

┌─────────────────────────────────────────────────────────┐
│  SKILL: React                                            │
│                                                          │
│  ❌ Layer 1: Belum test                                  │
│  ❌ Layer 2: Tidak ada portfolio                         │
│  ❌ Layer 3: Tidak ada sertifikasi                       │
│  ❌ Layer 4: Belum ada kontrak di hyreMe                 │
│  ❌ Layer 5: Tidak ada endorsement                       │
│                                                          │
│  ═══════════════════════════════════════════              │
│  SKILL CONFIDENCE SCORE: 5/100 █░░░░░░░░░░░░░░░░░ 5%   │
│  VERIFICATION LEVEL: ⚠️ SELF-REPORTED (Unverified)       │
│  ═══════════════════════════════════════════              │
│                                                          │
│  Badge: "React — Self-Reported ⚠️"                       │
│  (No on-chain proof)                                     │
└─────────────────────────────────────────────────────────┘
```

**HR Agent akan prioritaskan kandidat dengan Confidence Score tinggi.** Self-reported skill tidak di-reject, tapi ranking-nya lebih rendah.

#### Confidence Score Formula

```
Skill Confidence Score (0-100) =

  Assessment Score (0-30)    → max 30 poin dari skill test
+ Portfolio Score (0-15)     → max 15 poin dari AI portfolio review
+ Credential Score (0-15)   → max 15 poin dari verified certificates
+ Work History Score (0-25)  → max 25 poin dari completed contracts
+ Endorsement Score (0-15)  → max 15 poin dari employer/peer endorsements
─────────────────────────────
= Total: 0-100

Tier:
  90-100 → ⭐⭐⭐⭐⭐ Proven Expert (semua layer verified)
  70-89  → ⭐⭐⭐⭐  Verified Professional
  50-69  → ⭐⭐⭐   Assessed (test passed, building track record)
  20-49  → ⭐⭐    Partially Verified (some proof)
  0-19   → ⭐     Self-Reported (no verification)
```

#### Pitch: Jawaban untuk Pertanyaan Juri

> **Juri: "Bagaimana kalian tahu skill di CV itu benar? Orang bisa bohong."**

**Jawaban:**
*"Di platform lain, skill itu self-reported — siapa pun bisa tulis 'Expert React' tanpa bukti. Di hyreMe, setiap skill punya Confidence Score 0-100 yang dihitung dari 5 layer verifikasi: AI skill test adaptif, analisis portfolio oleh AI, sertifikasi on-chain yang terverifikasi, riwayat kerja nyata di platform, dan endorsement dari employer sebelumnya. Kandidat dengan score 94 jelas berbeda dari yang score 5. HR Agent otomatis prioritaskan yang sudah proven — bukan yang paling bagus mengarang CV."*

---

### Revenue Streams

| # | Revenue Stream | Model | Target Customer | Est. Revenue Potential |
|---|---------------|-------|----------------|----------------------|
| 1 | **Escrow Fee** | 5% dari nilai kontrak project-based | Rekruter & Freelancer | Core revenue — grows with GMV |
| 2 | **Premium Job Listing** | Rp 500K - 2M / listing / 30 hari | Perusahaan | Featured placement, highlighted, priority di search |
| 3 | **Recruiter Subscription** | Rp 1.5-15M / bulan / seat | HR team perusahaan | Akses ke HR Agent, analytics, pipeline management |
| 4 | **Job Seeker Premium** | Earn-to-unlock + optional Rp 49-149K/bulan | Job Seeker | Lihat detail di Pricing Tiers bawah |
| 5 | **Enterprise API** | Custom pricing per-call atau annual | Korporasi besar | Integrasi matching hyreMe ke HRIS/ATS internal mereka |
| 6 | **Credential Verification** | Per-verification fee | Perusahaan/Institusi | Verifikasi on-chain credentials melalui API |
| 7 | **Career Services Marketplace** | Komisi 15-20% | Career coach, resume writer, trainer | Platform menghubungkan user dengan profesional karir |
| 8 | **Data Insights & Reports** | Subscription / per-report | HR leader, policymaker | Tren pasar kerja, salary benchmarking, skill demand forecasting |
| 9 | **Success Fee (Full-time/Part-time)** | 1-2% gaji bulan pertama | Perusahaan | One-time fee saat hiring berhasil melalui platform |

### Pricing Tiers

**Untuk Job Seeker — "Earn Your Way Up" Model**

> **Filosofi: Pencari kerja yang belum punya penghasilan TIDAK BOLEH dipaksa bayar. Mereka harus bisa "unlock" fitur premium melalui usaha, bukan uang.**

| Tier | Harga | Cara Mendapatkan | Fitur |
|------|-------|-----------------|-------|
| **Free** | Gratis selamanya | Daftar | Profil, browse lowongan, basic AI recommendations, **3 apply/hari** (90/bulan) |
| **Verified** | Gratis (earn-to-unlock) | Verifikasi identitas via PopCard ATAU selesaikan 3 skill assessments di platform | Semua Free + **10 apply/hari**, AI resume review (1x/minggu), badge "Verified" yang meningkatkan visibility |
| **Pro** | **Rp 49K/bulan** ATAU earn via misi | Bayar ATAU selesaikan **learning missions** (kursus singkat, quiz skill, sertifikasi partner) untuk dapat Pro gratis 1 bulan | Semua Verified + **unlimited apply**, AI resume optimizer, interview prep AI, auto-apply (10/hari), salary insights |
| **Premium** | **Rp 149K/bulan** | Subscribe (cocok untuk yang sudah bekerja & ingin pindah karir) | Semua Pro + unlimited auto-apply, **"Featured Candidate"** badge, priority matching, career advisor AI, analytics dashboard |

**Learning Missions — Cara Unlock Pro Gratis:**

| Misi | Reward |
|------|--------|
| Selesaikan profil 100% + upload CV | +5 apply credits |
| Lulus skill assessment (coding test, bahasa Inggris, dll) | +10 apply credits |
| Selesaikan mini-course dari partner (Google, Microsoft, dll) | Pro gratis 2 minggu |
| Dapatkan sertifikasi on-chain pertama | Pro gratis 1 bulan |
| Refer 3 teman yang aktif | Pro gratis 1 bulan |
| Tulis review perusahaan tempat interview | +3 apply credits |

**Kenapa model ini kuat di presentasi:**
- Juri kementerian akan suka: *"Platform ini tidak membebankan pencari kerja yang belum punya penghasilan"*
- Sebaliknya: *"Platform ini memotivasi mereka untuk meningkatkan skill agar lebih siap kerja"*
- Revenue tetap ada dari yang sudah bekerja (career switcher) dan dari sisi perusahaan

**Untuk Rekruter/Perusahaan — Semua Berbayar (No Free Tier)**

> **Filosofi: Perusahaan yang hiring berarti punya budget. Platform yang gratis tidak dianggap serius oleh company.**

| Tier | Harga | Fitur |
|------|-------|-------|
| **Starter** | **Rp 1.5M/bulan** | 3 job postings, basic talent search, manual screening, company profile page, 50 CV views/bulan |
| **Business** | **Rp 5M/bulan** | 15 job postings, **HR Agent** screening & ranking, candidate analytics, pipeline tracking, unlimited CV views, interview scheduling, pre-screening chat agent |
| **Enterprise** | **Rp 15M+/bulan** | Unlimited posting, full HR Agent suite, API access, custom matching criteria, dedicated account manager, advanced analytics dashboard, multi-seat |

**Add-on untuk semua tier:**
- Featured Job Listing: +Rp 500K/listing (prioritas di search & rekomendasi agent seeker)
- Urgent Hiring Boost: +Rp 1M (AI agent proaktif push ke kandidat yang cocok)
- Bulk Hiring Package: Custom pricing untuk >20 posisi

**Kenapa tidak ada free tier untuk recruiter:**
- Perusahaan yang serius hiring punya budget rekrutmen
- Free tier menarik spam postings dan lowongan tidak serius — menurunkan kualitas platform
- Starter Rp 1.5M/bulan << biaya 1x pasang iklan di JobStreet (Rp 3-5M) << agency fee (15-25% gaji)
- Dengan berbayar, perusahaan lebih accountable — lowongan yang dipost genuine

---

### Scale-up Strategy — Indonesia First, Then Global

> **Visi: Membuka akses SDM Indonesia ke pasar kerja GLOBAL melalui remote work**

**Phase 1: Foundation — Indonesia-Wide Launch (sekarang - Q3 2026)**
- **Langsung seluruh Indonesia** — platform digital, tidak perlu hadir fisik. Talent di Makassar, Medan, atau Papua punya akses yang sama dengan talent di Jakarta
- Focus pada **2 sektor** awal: **Tech/Startup** + **Creative/Freelance** (paling cepat adopt, project-based = revenue dari hari pertama)
- Validate product-market fit dengan early adopters dari seluruh Indonesia
- Kerjasama awal dengan **BLK** pemerintah + **kampus** nasional untuk seeder user
- Build critical mass: perusahaan post lowongan → seeker join → agent mulai bekerja
- Target: 5,000 job seekers (seluruh Indonesia), 50 perusahaan, 50 kontrak/hire

**Phase 2: Deepening + Remote Global Jobs (Q4 2026 - Q2 2027)**
- Deepening penetrasi ke **semua sektor industri** — manufacturing, F&B, healthcare, education, dll
- **🌍 Launch "Remote Global Jobs" section** — lowongan remote dari company luar negeri
- Kerjasama lebih dalam dengan **BLK** di seluruh provinsi + **PopCard** untuk verified credentials
- Mulai partner dengan **global companies** yang hire remote talent di Indonesia (Deel, Remote.com model)
- **Kampus partnership nasional** — 50+ universitas seluruh Indonesia
- Target: 50,000 job seekers, 500 perusahaan (400 lokal + 100 global remote)

**Phase 3: Global Remote Talent Hub (2027)**
- hyreMe menjadi **"the go-to platform for hiring Indonesian remote talent"**
- **Global Company onboarding** — perusahaan dari US, EU, APAC bisa posting remote jobs khusus untuk talent Indonesia
- Talent di mana pun di Indonesia bisa kerja remote untuk startup Silicon Valley
- Enterprise API — integrasi ke HRIS global (Workday, BambooHR, Greenhouse)
- Agent Marketplace — third-party specialized agents
- Career Services Marketplace — coach, trainer, resume writer
- Mobile app (React Native)
- Target: 500,000 job seekers, 5,000 perusahaan (3,000 lokal + 2,000 global), ARR $3M+

**Phase 4: Multi-Country Expansion (2028+)**
- **Expand ke negara lain dengan problem serupa:** Vietnam, Philippines, India, Nigeria, Brazil
- Multi-language support
- **Cross-border hiring network** — talent dari Indonesia bisa di-hire company di Vietnam dan sebaliknya
- **hyreMe becomes the "Shopify for hiring"** — infrastructure yang bisa digunakan siapa saja, di mana saja
- Target: 5M+ users across 10+ countries

**Kenapa Langsung Indonesia-Wide, Bukan Jakarta Dulu:**
- hyreMe adalah **platform digital** — tidak perlu buka kantor fisik di setiap kota
- Masalah pengangguran terbesar justru **di luar Jawa** — di sanalah impact terbesar
- AI agent dan remote matching bekerja tanpa batas geografis
- **Disparitas regional** adalah masalah yang hyreMe solve — membatasi ke Jakarta justru bertentangan dengan misi
- Indonesia punya **155 juta angkatan kerja** tersebar di 17.000+ pulau — platform harus inklusif dari hari pertama
- Biaya hidup rendah di luar Jakarta = talent sangat kompetitif untuk remote work global
- Platform seperti Deel sudah membuktikan model "hire global talent" berhasil
- hyreMe menambahkan **AI agents + verified credentials** di atas model remote hiring

---

### Financial Model — Investor-Grade Analysis

#### Key Metrics Overview

```
╔══════════════════════════════════════════════════════════════╗
║                    hyreMe — FINANCIAL SNAPSHOT               ║
║                   Projected Year 1 → Year 3                  ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║   TAM (Total Addressable Market)                             ║
║   ├── Indonesia hiring market: $4.2B                         ║
║   ├── SEA remote talent market: $8.5B                        ║
║   └── Global remote hiring (Indonesia talent): $15B+         ║
║                                                              ║
║   SAM (Serviceable Addressable Market)                       ║
║   └── Digital-first companies hiring in Indonesia: $850M     ║
║                                                              ║
║   SOM (Serviceable Obtainable Market) — Year 3               ║
║   └── 0.5% of SAM = $4.25M ARR                              ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

#### Revenue Projection (3-Year)

```
                         Year 1        Year 2        Year 3
                        (MVP)        (Growth)     (Scale)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
USERS
  Registered Seekers     10,000        75,000       500,000
  Active Seekers (MAU)    3,000        25,000       175,000
  Paying Seekers            150         3,750        25,000
  Seeker Conversion        1.5%           5%            5%

  Registered Companies      100           750         5,000
  Active Companies           50           500         3,500
  Paying Companies           50           500         3,500
  Company Conversion       100%          100%          100%
                                    (no free tier)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REVENUE STREAMS (Monthly)

  Recruiter Sub          $2,500       $37,500      $262,500
  (avg $50/co/mo)     (50×$50)    (500×$75)   (3500×$75)

  Job Seeker Premium        $225        $7,500       $50,000
  (avg $1.50/user/mo) (150×$1.5)  (3750×$2)   (25K×$2)

  Escrow Fees (5%)          $500       $12,500       $75,000
  (project-based GMV)  ($10K GMV)  ($250K GMV) ($1.5M GMV)

  Success Fee (FT/PT)       $250        $5,000       $37,500
  (1% first-month)

  Premium Listings          $250        $3,750       $18,750

  Enterprise API              $0        $2,500       $25,000

  Other (marketplace,          $0        $1,250       $12,500
   data, verification)
─────────────────────────────────────────────────────────────
  TOTAL MRR              $3,725       $70,000      $481,250
  TOTAL ARR             $44,700      $840,000    $5,775,000
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GROWTH METRICS
  MRR Growth (MoM)           —           15%           10%
  Revenue Mix:
    B2B (recruiter side)    74%           65%           67%
    B2C (seeker side)        6%           11%           10%
    Transactional           20%           24%           23%

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
UNIT ECONOMICS (Year 2 steady-state)

  Customer Acquisition Cost (CAC)
    Seeker CAC                                    $2-5
    Company CAC                                  $50-100

  Lifetime Value (LTV)
    Seeker LTV (avg 8 months × $2)                $16
    Company LTV (avg 18 months × $75)           $1,350

  LTV:CAC Ratio
    Seeker                                       3.2:1  ✓
    Company                                     13.5:1  ✓✓✓
    (Healthy = >3:1)

  Gross Margin                                   85-90%
    (Software platform, minimal COGS)

  Net Revenue Retention (NRR)                     120%
    (Companies upgrade tiers + add seats)

  Payback Period
    Seeker                                     2-3 months
    Company                                    1-2 months

  Monthly Churn Rate
    Seeker                                      10-12%
    Company                                       3-5%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### Why This Business is Attractive (Untuk Investor/Juri)

```
╔══════════════════════════════════════════════════════════════╗
║                 INVESTMENT HIGHLIGHTS                        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  ✅ HIGH MARGIN         Platform model = 85-90% gross margin   ║
║  ✅ RECURRING REVENUE   Subscriptions, not one-time           ║
║  ✅ DUAL-SIDED MOAT     More seekers → more companies → loop  ║
║  ✅ AI ADVANTAGE        Agents improve with more data          ║
║  ✅ MASSIVE TAM         155M workforce × $4.2B market          ║
║  ✅ TIMING              AI disruption + youth unemployment     ║
║  ✅ LOW CAC             Organic + government partnership       ║
║  ✅ GLOBAL POTENTIAL    Indonesian talent → worldwide demand    ║
║                                                              ║
║  Revenue Model Comparison:                                   ║
║  ┌─────────────┬──────────┬──────────┬──────────┐           ║
║  │             │  Upwork  │  Glints  │  hyreMe  │           ║
║  ├─────────────┼──────────┼──────────┼──────────┤           ║
║  │ Take Rate   │   20%    │  15-20%  │    5%    │           ║
║  │ Sub Rev    │   Yes    │   Some   │   Core   │           ║
║  │ AI Agents   │    No    │    No    │   Yes    │           ║
║  │ Blockchain  │    No    │    No    │   Yes    │           ║
║  │ Gross Margin│  ~75%    │  ~70%    │  ~87%    │           ║
║  └─────────────┴──────────┴──────────┴──────────┘           ║
║                                                              ║
║  Path to Profitability:                                      ║
║  Year 1: Invest in growth (-$200K burn)                      ║
║  Year 2: Approach breakeven ($840K ARR)                      ║
║  Year 3: Profitable ($5.7M ARR, ~60% margin)                ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### Competitive Advantage (Kenapa Kompetitor Tidak Bisa Copy)

| hyreMe | LinkedIn/Glints/JobStreet | Upwork/Fiverr |
|--------|--------------------------|--------------|
| AI Agents yang bertindak otonom | Rekomendasi pasif | Tidak ada AI matching |
| 5% fee (project) / Subscription (FT/PT) | Free listing / premium | 20% fee |
| Reputasi portable (Soulbound NFT) | Terkunci di platform | Terkunci di platform |
| Kredensial on-chain verified | Self-reported | Self-reported |
| Escrow trustless (smart contract) | Tidak ada | Escrow tradisional (14 hari) |
| Global remote hiring ready | Mostly local | Global tapi mahal |
| Indonesian talent → global market | Fokus lokal | Kompetisi global (talent mahal) |

---

## Go-to-Market Strategy — Akuisisi Seeker & Company

### Chicken-and-Egg Problem

hyreMe adalah **two-sided marketplace** — seeker datang kalau ada lowongan, company datang kalau ada talent. Ini masalah klasik setiap marketplace. Strategi: **mulai dari sisi Company (Supply-First)** karena:

- 1 company = banyak lowongan = menarik banyak seeker sekaligus
- Lebih mudah approach 50 company daripada 10,000 seeker satu-satu
- Company yang sudah listing = social proof untuk seeker datang

---

### Strategi Akuisisi Company

| # | Strategi | Detail | Target Impact |
|---|----------|--------|---------------|
| 1 | **🤝 BLK Partnership** | Kerja sama dengan Balai Latihan Kerja pemerintah — mereka punya database perusahaan yang hiring, dan ini align dengan program pengangguran Presiden Prabowo. 1 MOU = akses ke ratusan perusahaan mitra BLK. | 100+ perusahaan via 1 partnership |
| 2 | **🎁 "Free 3 Month" Launch Offer** | Company tier Starter gratis 3 bulan pertama — hilangkan friction, biarkan mereka rasakan value. Setelah 3 bulan: konversi ke paid atau downgrade. | 50 early adopter companies |
| 3 | **🏢 HR Community Infiltration** | Masuk ke komunitas HR Indonesia (PMSM, HR Forum Indonesia, LinkedIn HR groups). Presentasi di meetup HR, jadi speaker di HR conference. HR manager = decision maker hiring tools. | Viral di kalangan HR, warm leads |
| 4 | **🎯 Vertical Focus: Tech + Creative** | Fokus 2 industri dulu: **Tech/Startup** (paling butuh hiring cepat, paling cepat adopt AI tools) + **Creative/Freelance** (project-based = langsung pakai escrow, revenue dari hari pertama). Jangan coba semua industri sekaligus. | Product-market fit cepat |
| 5 | **📊 Content Lead Gen** | Buat laporan gratis "Tren Hiring Tech Indonesia 2026" — company download = lead capture. Publish salary benchmark, AI impact data. Posisikan hyreMe sebagai thought leader. | Inbound marketing pipeline |
| 6 | **🔄 Agency Conversion** | Tawarkan ke recruitment agency kecil: "Gunakan HR Agent kami sebagai tools, biaya 10x lebih murah dari hire headhunter baru." Mereka jadi channel distribution. | Leverage existing network |

**Objection Handling untuk Company:**

| Keberatan Company | Jawaban hyreMe |
|-------------------|----------------|
| "Kami sudah pakai JobStreet/Glints" | "Kami bukan replacement — kami complement. HR Agent screening kandidat 40% lebih cepat. Coba gratis 3 bulan, compare hasilnya." |
| "Kami tidak percaya AI untuk hiring" | "AI hanya screening dan ranking — HR kamu tetap yang memutuskan. Anggap seperti punya asisten yang baca 1000 CV dan kasih shortlist." |
| "Budget terbatas" | "Starter Rp 1.5M/bulan vs agency fee Rp 20-50juta per hire. ROI dari 1 hire saja sudah positif." |
| "Data kami aman?" | "Data tersimpan di Indonesia, encrypted, dan company punya kontrol penuh siapa yang bisa lihat profil mereka." |

---

### Strategi Akuisisi Seeker

| # | Strategi | Detail | Target Impact |
|---|----------|--------|---------------|
| 1 | **🎓 Kampus Partnership** | Masuk ke career center universitas top (UI, ITB, UGM, Binus, Telkom University). Demo di job fair kampus: "AI agent yang melamarkan kerja untuk kamu." Kampus senang karena meningkatkan employability alumni. | 5,000+ seeker dari 10 kampus |
| 2 | **📱 Viral Content: "AI Carikan Kerja"** | Buat konten TikTok/Reels/YouTube Shorts: "AI agent melamarkan 10 kerja untuk kamu saat kamu tidur" — ini clickbait tapi real feature. Seeker demographic (20-30 tahun) ada di platform ini. | Organic viral growth |
| 3 | **🆓 "AI Resume Review" Free Tool** | Buat standalone tool gratis yang bisa diakses tanpa signup: upload CV → AI kasih feedback & skor. Di akhir: "Mau AI carikan kerja yang cocok? Daftar hyreMe." Funnel ke signup. | Lead magnet masif, 10K+ leads |
| 4 | **🔗 Referral Loop Agresif** | "Refer 1 teman yang dapat kerja via hyreMe = Premium gratis 3 bulan." Bukan refer biasa — reward diberikan saat outcome nyata (hiring). Ini membuat user actively promote. | Viral coefficient > 1 |
| 5 | **🏆 Gamification (Learning Missions)** | Sudah ada di pricing model — seeker bisa unlock Pro gratis dengan selesaikan skill assessment, mini-course, dll. Ini sekaligus meningkatkan kualitas talent pool. | Retention + skill upgrade |
| 6 | **💼 Success Stories** | Setiap seeker yang dapat kerja via hyreMe → interview, buat testimonial video. "Dimas, 23 tahun, dapat kerja di Gojek dalam 2 minggu pakai hyreMe." Social proof paling kuat. | Trust + conversion |
| 7 | **🏛️ Dinas Tenaga Kerja** | Kerjasama dengan Disnaker kota-kota besar — mereka punya program penempatan kerja tapi tools-nya primitif. hyreMe bisa jadi partner teknologi. | Government-backed credibility |

---

### Cold Start Execution Plan (Phase 1 — 12 Minggu)

> **Prinsip: Jangan launch ke publik sebelum ada minimal 100 lowongan aktif. Seeker yang datang ke platform kosong = churn permanen.**

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    COLD START — 12 WEEK PLAN                         ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  MINGGU 1-2: SEEDING (Stealth)                                       ║
║  ├── Approach 20 startup & company di seluruh Indonesia secara online ║
║  ├── Offer: "Gratis 3 bulan + kami bantu posting 5 lowongan pertama" ║
║  ├── Target: 20 company, 100 lowongan aktif (remote & on-site)       ║
║  └── Belum buka untuk seeker — build supply dulu                     ║
║                                                                       ║
║  MINGGU 3-4: CAMPUS BLITZ (NASIONAL)                                 ║
║  ├── Demo online di career center kampus nasional                     ║
║  │   (UI, ITB, UGM, Binus, Unhas, USU, Undip, ITS — 8+ kampus)     ║
║  ├── "AI Resume Review" free tool launch di social media             ║
║  ├── Target: 3,000 registered seekers dari seluruh Indonesia         ║
║  └── Mulai buka platform untuk seeker — sudah ada 100+ lowongan     ║
║                                                                       ║
║  MINGGU 5-6: FIRST MATCHES                                           ║
║  ├── AI agent mulai matching seeker ↔ lowongan                       ║
║  ├── Monitor closely: apakah matching akurat? UX smooth?             ║
║  ├── Collect feedback dari kedua sisi                                 ║
║  └── Target: 50 applications submitted, 10 interviews scheduled      ║
║                                                                       ║
║  MINGGU 7-8: FIRST HIRES 🎉                                          ║
║  ├── Target: 5-10 successful hires/contracts                         ║
║  ├── Interview setiap success story → buat testimonial               ║
║  ├── Approach 20 company lagi (sekarang punya proof: "5 hire!")      ║
║  └── Start referral program untuk seeker                              ║
║                                                                       ║
║  MINGGU 9-10: CONTENT + PR                                           ║
║  ├── Publish success stories di LinkedIn, TikTok, Instagram          ║
║  ├── "Tren Hiring Tech 2026" report → lead gen untuk company         ║
║  ├── HR community outreach: presentasi di 2 HR meetup online         ║
║  ├── BLK partnership outreach — akses ke database perusahaan nasional║
║  └── Target: 30 companies, 4,000 seekers, organic growth mulai      ║
║                                                                       ║
║  MINGGU 11-12: SCALE TRIGGER                                         ║
║  ├── Evaluate: conversion rate, retention, NPS                        ║
║  ├── Jika metrics positif → trigger paid marketing                   ║
║  ├── Jika metrics lemah → pivot strategi sebelum burn cash           ║
║  └── Target akhir 12 minggu:                                          ║
║      ├── 50 companies (30 aktif posting)                              ║
║      ├── 200+ lowongan aktif                                          ║
║      ├── 5,000 registered seekers                                     ║
║      ├── 500 MAU                                                      ║
║      ├── 20+ successful hires/contracts                               ║
║      └── 30% company free→paid conversion                             ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

### Flywheel Effect — Setelah Cold Start

Setelah critical mass tercapai, marketplace mulai self-reinforcing:

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    ▼                                             │
  Company post lowongan                           │
    │                                             │
    ▼                                             │
  Lebih banyak lowongan di platform               │
    │                                             │
    ▼                                             │
  Seeker datang karena banyak pilihan             │
    │                                             │
    ▼                                             │
  Lebih banyak talent pool berkualitas            │
    │                                             │
    ▼                                             │
  Company lihat banyak talent → post lebih banyak │
    │                                             │
    └─────────────────────────────────────────────┘
                   FLYWHEEL 🔄
    
    Dipercepat oleh:
    ├── AI Agent matching → higher success rate → kedua sisi happy
    ├── Verified credentials → trust meningkat → lebih banyak hire
    ├── Success stories → social proof → organic growth
    └── Lower cost (5% vs 20%) → company prefer hyreMe vs kompetitor
```

---

### KPI & Metrics per Phase

| Metric | Phase 1 (6 bulan) | Phase 2 (12 bulan) | Phase 3 (24 bulan) |
|--------|-------------------|--------------------|--------------------|
| Registered Seekers | 5,000 | 50,000 | 500,000 |
| MAU (Monthly Active Users) | 500 | 15,000 | 175,000 |
| Registered Companies | 50 | 500 | 5,000 |
| Active Job Listings | 200 | 3,000 | 30,000 |
| Successful Hires/Contracts | 50 | 1,000 | 15,000 |
| Platform Revenue (MRR) | $3,725 | $70,000 | $481,250 |
| Seeker→Company Ratio | 100:1 | 100:1 | 100:1 |
| Time-to-First-Hire (company) | < 14 hari | < 7 hari | < 5 hari |
| NPS (Net Promoter Score) | > 30 | > 50 | > 60 |

---

### Pitch: Jawaban untuk Pertanyaan Juri

> **Juri: "Bagaimana cara kalian mendapatkan user pertama? Ini kan chicken-and-egg problem."**

**Jawaban:**
*"Kami mulai dari sisi company dulu — supply first. Kami approach 20 startup dan perusahaan di seluruh Indonesia secara online, offering gratis 3 bulan. Dalam 2 minggu kami punya 100+ lowongan aktif. Baru setelah itu kami buka ke seeker melalui kampus partnership nasional dan viral content 'AI yang melamarkan kerja untuk kamu.' Karena hyreMe adalah platform digital, kami langsung seluruh Indonesia dari hari pertama — talent di Makassar punya akses yang sama dengan talent di Jakarta. Setelah critical mass tercapai, flywheel marketplace mulai berputar sendiri."*

> **Juri: "Kenapa seeker mau pakai hyreMe dibanding JobStreet/Glints?"**

**Jawaban:**
*"Di platform lain, kamu harus scroll ratusan lowongan dan apply satu-satu. Di hyreMe, AI agent yang melakukan itu untuk kamu — merekomendasikan yang cocok, optimize CV kamu untuk setiap lowongan, bahkan auto-apply dengan persetujuan kamu. Selain itu, credential verified on-chain membuat profil kamu lebih dipercaya recruiter. Dan fitur premium bisa di-unlock gratis melalui learning missions — pencari kerja yang belum punya penghasilan tidak perlu bayar."*

> **Juri: "Kenapa company mau bayar kalau ada platform gratis?"**

**Jawaban:**
*"Starter kami Rp 1.5M/bulan — itu lebih murah dari 1x pasang iklan di JobStreet (Rp 3-5M) dan jauh lebih murah dari agency fee (15-25% gaji tahunan). Plus, HR Agent kami bisa screening ribuan CV dalam detik dan ranking kandidat berdasarkan kriteria spesifik mereka — sesuatu yang tidak ada di platform lain. Time-to-hire turun 40%, biaya turun 75%. ROI dari 1 hire saja sudah positif."*

---

## Tech Stack — Full Architecture

### PoC Stack (Sekarang — Ideathon Demo)

- **Next.js 15** (App Router) + **TypeScript**
- **Tailwind CSS v4** for styling
- **Framer Motion** for animations
- **React Context** for client-side state (auth, role, PopCard status)
- No backend, no real wallet integration — semua mock data

### Production Architecture (Post-Ideathon — MVP & Beyond)

```
╔══════════════════════════════════════════════════════════════╗
║                  hyreMe TECH ARCHITECTURE                    ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  ┌─── FRONTEND (Apa yang user lihat) ────────────────────┐  ║
║  │  Next.js 15 + TypeScript + Tailwind CSS               │  ║
║  │  → Website & dashboard yang cepat dan responsif       │  ║
║  │  → SSR untuk SEO (lowongan bisa ditemukan Google)     │  ║
║  │  → PWA-ready untuk mobile experience                  │  ║
║  └───────────────────────────────────────────────────────┘  ║
║                          ↕                                   ║
║  ┌─── AI LAYER (Otak pintar platform) ───────────────────┐  ║
║  │  LLM API (GPT/Claude) → Memahami kebutuhan user      │  ║
║  │                         natural language job posting   │  ║
║  │                         interview prep, career advice │  ║
║  │  Vector DB (Pinecone)  → Matching skills & lowongan   │  ║
║  │                         semantic search, bukan keyword│  ║
║  │  Agent Framework       → Auto-apply, screening, chat  │  ║
║  │                         background tasks 24/7         │  ║
║  └───────────────────────────────────────────────────────┘  ║
║                          ↕                                   ║
║  ┌─── BACKEND (Server & Logic) ──────────────────────────┐  ║
║  │  Node.js/Hono API      → Business logic & REST/tRPC   │  ║
║  │  PostgreSQL (Supabase) → User data, jobs, contracts   │  ║
║  │  Redis (Upstash)       → Caching, rate limiting       │  ║
║  │  S3/R2 (Cloudflare)    → CV uploads, portfolio files  │  ║
║  └───────────────────────────────────────────────────────┘  ║
║                          ↕                                   ║
║  ┌─── SOLANA BLOCKCHAIN (5 On-Chain Programs) ────────────────┐  ║
║  │                                                       │  ║
║  │  💰 Program 1: Escrow (Anchor)                       │  ║
║  │     → Multi-milestone escrow IDRX + dispute flow     │  ║
║  │     → Auto-release, deadline enforcement, partial pay│  ║
║  │                                                       │  ║
║  │  🏅 Program 2: Reputation (Anchor + Bubblegum v2)    │  ║
║  │     → Soulbound cNFTs — mint 1 juta badge = ~$5      │  ║
║  │     → Dynamic score, achievement badges, endorsements│  ║
║  │                                                       │  ║
║  │  ✅ Program 3: Credential Registry (Anchor)           │  ║
║  │     → Issue/verify/revoke credentials on-chain       │  ║
║  │     → ZK proofs via Light Protocol (privacy layer)   │  ║
║  │                                                       │  ║
║  │  ⚖️ Program 4: Dispute Resolution (Anchor + Squads)  │  ║
║  │     → Decentralized arbitration, evidence on-chain   │  ║
║  │     → Multi-sig treasury via Squads v4               │  ║
║  │                                                       │  ║
║  │  📋 Program 5: Job & Contract Registry (Anchor)      │  ║
║  │     → Immutable hire records, job listing proofs     │  ║
║  │     → Analytics oracle, Blinks for social sharing    │  ║
║  │                                                       │  ║
║  └───────────────────────────────────────────────────────┘  ║
║                          ↕                                   ║
║  ┌─── WALLET & AUTH ─────────────────────────────────────┐  ║
║  │  Privy SDK    → Login pakai email (user gak perlu    │  ║
║  │                 paham crypto, wallet dibuat otomatis) │  ║
║  │  Phantom      → Opsional, untuk power user Web3      │  ║
║  └───────────────────────────────────────────────────────┘  ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

### Kenapa Solana? (3 Alasan Utama)

| Kriteria | Solana | Ethereum | Kenapa Penting untuk hyreMe |
|----------|--------|----------|----------------------------|
| **Biaya transaksi** | <$0.01 | $5-50 | Escrow Rp 500K harus feasible — bukan cuma yang jutaan. Kalau biaya tx $5, escrow kecil jadi tidak masuk akal. |
| **Kecepatan** | ~400ms finality | 12-15 detik | UX terasa instan, user tidak perlu "tunggu blockchain konfirmasi." Hiring butuh kecepatan. |
| **Ekosistem Indonesia** | Kuat (komunitas developer besar, hackathon aktif) | Ada tapi lebih niche & mahal | Lebih mudah hire Solana developer & cari partner lokal. |

### Solana Stack Detail — Beyond Just Escrow

> **Prinsip: Blockchain bukan hanya untuk bayar-bayaran. hyreMe menggunakan Solana untuk 5 sistem on-chain yang saling terintegrasi.**

#### 5 On-Chain Programs (Smart Contracts) hyreMe

```
╔══════════════════════════════════════════════════════════════════╗
║              hyreMe ON-CHAIN ARCHITECTURE                        ║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────────┐║
║  │  Program 1: ESCROW PROGRAM (Anchor)                         │║
║  │  ─────────────────────────────────────                      │║
║  │  Bukan escrow sederhana — multi-milestone dengan            │║
║  │  dispute resolution built-in:                               │║
║  │                                                             │║
║  │  • Multi-milestone escrow (project dibagi fase)             │║
║  │  • Auto-release saat kedua pihak approve milestone          │║
║  │  • Dispute flow: jika satu pihak tidak setuju →             │║
║  │    masuk ke arbitration (Program 4)                         │║
║  │  • Platform fee 5% otomatis terpotong saat release          │║
║  │  • Deadline enforcement — auto-refund jika melewati batas   │║
║  │  • Partial release — bisa release sebagian jika deliverable │║
║  │    sebagian selesai                                         │║
║  │                                                             │║
║  │  Accounts:                                                  │║
║  │  ├── EscrowAccount (PDA per contract)                       │║
║  │  ├── MilestoneAccount (PDA per milestone)                   │║
║  │  ├── VaultTokenAccount (holds IDRX)                         │║
║  │  └── PlatformFeeAccount (collects 5%)                       │║
║  └─────────────────────────────────────────────────────────────┘║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────────┐║
║  │  Program 2: REPUTATION PROGRAM (Anchor + Bubblegum v2)      │║
║  │  ─────────────────────────────────────────                  │║
║  │  Dynamic reputation system menggunakan compressed NFTs      │║
║  │  (cNFTs) — bisa mint jutaan badge hanya dengan              │║
║  │  beberapa dollar:                                           │║
║  │                                                             │║
║  │  • Soulbound Reputation Card (non-transferable cNFT)        │║
║  │    → 1 per user, metadata di-update setiap kontrak selesai  │║
║  │    → Contains: total jobs, rating, on-time %, tier          │║
║  │  • Achievement Badges (cNFTs)                               │║
║  │    → "First Job ✓", "10 Jobs Completed", "Top Rated"        │║
║  │    → Mint otomatis saat user mencapai milestone karir       │║
║  │  • Skill Endorsements (cNFTs)                               │║
║  │    → Recruiter/employer bisa endorse skill pekerja on-chain │║
║  │    → Berbeda dari self-reported — ini verified endorsement  │║
║  │  • Reputation Score Algorithm (on-chain)                    │║
║  │    → Score 0-100 dihitung dari: completion rate, rating,    │║
║  │      on-time delivery, dispute history, endorsements        │║
║  │    → Transparent — siapa pun bisa verify bagaimana score    │║
║  │      dihitung                                               │║
║  │                                                             │║
║  │  Kenapa Compressed NFT (cNFT)?                              │║
║  │  ├── Regular NFT: mint 1 juta = ~24,000 SOL ($3.3M)        │║
║  │  ├── Compressed NFT: mint 1 juta = ~5 SOL ($700)            │║
║  │  └── hyreMe bisa mint badges untuk SEMUA user tanpa         │║
║  │      khawatir biaya — ini kunci scalability                 │║
║  └─────────────────────────────────────────────────────────────┘║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────────┐║
║  │  Program 3: CREDENTIAL REGISTRY (Anchor)                    │║
║  │  ─────────────────────────────────                          │║
║  │  On-chain registry untuk verifikasi kredensial — bukan      │║
║  │  hanya PopCard, tapi ecosystem credential terbuka:          │║
║  │                                                             │║
║  │  • Credential Issuance — institusi (universitas, BLK,       │║
║  │    platform kursus) bisa issue sertifikat on-chain          │║
║  │  • Credential Verification — siapa pun bisa verify tanpa   │║
║  │    menghubungi issuer: cek on-chain, valid/invalid          │║
║  │  • Credential Revocation — issuer bisa revoke jika perlu   │║
║  │    (contoh: sertifikasi expired, fraud detected)            │║
║  │  • Credential Types:                                        │║
║  │    ├── Education (ijazah, transkrip)                        │║
║  │    ├── Professional (sertifikasi, lisensi)                  │║
║  │    ├── Skill Assessment (hasil test di platform)            │║
║  │    └── Work History (verified employment records)           │║
║  │  • Privacy Layer — credential hash on-chain, detail         │║
║  │    off-chain. User kontrol siapa yang bisa lihat detail.    │║
║  │                                                             │║
║  │  Accounts:                                                  │║
║  │  ├── IssuerAccount (PDA per institution)                    │║
║  │  ├── CredentialAccount (PDA per credential)                 │║
║  │  └── RevocationList (bitmap per issuer)                     │║
║  └─────────────────────────────────────────────────────────────┘║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────────┐║
║  │  Program 4: DISPUTE RESOLUTION (Anchor + Squads v4)         │║
║  │  ─────────────────────────────────                          │║
║  │  Mekanisme penyelesaian sengketa terdesentralisasi:         │║
║  │                                                             │║
║  │  • Dispute Initiation — salah satu pihak bisa open dispute  │║
║  │    jika tidak setuju dengan milestone completion             │║
║  │  • Evidence Submission — kedua pihak submit bukti on-chain  │║
║  │    (hash of evidence, timestamped)                          │║
║  │  • Arbitration Panel — panel arbitrator yang di-stake        │║
║  │    (community members yang lock token untuk jadi arbiter)   │║
║  │  • Voting Mechanism — arbitrator vote berdasarkan evidence  │║
║  │    → Majority wins, funds released sesuai keputusan         │║
║  │  • Slash/Reward — arbiter yang vote sejalan majority        │║
║  │    mendapat reward, yang vote melawan majority di-slash     │║
║  │  • Appeal Process — pihak yang kalah bisa appeal 1x         │║
║  │    dengan stake tambahan                                    │║
║  │                                                             │║
║  │  Multi-sig via Squads v4:                                   │║
║  │  ├── Platform treasury dikelola via multi-sig               │║
║  │  ├── Fee collection otomatis ke treasury                    │║
║  │  └── Withdrawal membutuhkan approval dari multiple signers  │║
║  └─────────────────────────────────────────────────────────────┘║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────────┐║
║  │  Program 5: JOB & CONTRACT REGISTRY (Anchor)                │║
║  │  ─────────────────────────────────                          │║
║  │  On-chain proof bahwa lowongan dan kontrak itu real:        │║
║  │                                                             │║
║  │  • Job Listing Hash — setiap lowongan yang dipost,          │║
║  │    hash-nya disimpan on-chain (proof of existence)          │║
║  │  • Contract Record — setiap kontrak kerja tercatat:         │║
║  │    ├── Parties involved (wallet addresses)                  │║
║  │    ├── Contract terms hash                                  │║
║  │    ├── Start date, end date                                 │║
║  │    ├── Completion status                                    │║
║  │    └── Linked escrow (if project-based)                     │║
║  │  • Hire Event — setiap successful hire di-emit sebagai      │║
║  │    on-chain event → bisa diverifikasi kapan pun             │║
║  │  • Analytics Oracle — aggregated data (total hires,         │║
║  │    avg salary, popular skills) readable on-chain            │║
║  │                                                             │║
║  │  Kenapa ini penting:                                        │║
║  │  ├── Perusahaan tidak bisa claim "kami sudah hire 1000      │║
║  │  │   orang" tanpa bukti on-chain                            │║
║  │  ├── Pekerja punya proof of employment yang immutable       │║
║  │  └── Regulator/pemerintah bisa audit hiring data secara     │║
║  │      transparan                                             │║
║  └─────────────────────────────────────────────────────────────┘║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

#### Framework & Tools Ecosystem (Bukan Hanya Anchor)

```
Solana Development Stack hyreMe:
│
├── 🔧 SMART CONTRACT LAYER
│   │
│   ├── Anchor Framework (Rust)
│   │   → Framework utama untuk menulis 5 program di atas
│   │   → Handles: account management, serialization, security checks
│   │   → De facto standard, 4.4K+ GitHub stars, community support kuat
│   │
│   ├── Pinocchio (Rust, lightweight)
│   │   → Alternative ringan untuk program performance-critical
│   │   → Dipakai untuk: hot-path di Escrow (transfer funds)
│   │   → Keunggulan: lower compute units = cheaper transactions
│   │
│   └── Kinobi (Code Generation)
│       → Auto-generate TypeScript SDK dari Anchor IDL
│       → Frontend developer tidak perlu manual serialize/deserialize
│       → Type-safe client code, langsung bisa dipanggil dari Next.js
│
├── 🎨 NFT & CREDENTIAL LAYER
│   │
│   ├── Metaplex Bubblegum v2 (Compressed NFTs)
│   │   → Mint jutaan credential badges & reputation NFTs
│   │   → Biaya: ~5 SOL untuk 1 juta cNFTs (vs 24,000 SOL regular)
│   │   → Fitur v2: Soulbound NFTs, freeze/thaw, enforced royalties
│   │   → Pakai Merkle tree — data di-compress, hanya root on-chain
│   │
│   ├── Metaplex Core
│   │   → Untuk premium Soulbound Reputation Card (1 per user)
│   │   → Richer metadata: dynamic attributes yang update otomatis
│   │   → Non-transferable enforcement built-in
│   │
│   └── Umi (Client SDK)
│       → Unified client library dari Metaplex
│       → Simplify mint, transfer, update cNFTs dari frontend
│       → Compatible dengan semua Metaplex programs
│
├── 💰 PAYMENT & TOKEN LAYER
│   │
│   ├── SPL Token (IDRX — Stablecoin Rupiah)
│   │   → IDRX: stablecoin pegged 1:1 ke Rupiah Indonesia
│   │   → Diaudit CertiK, fully regulated, 40K+ pengguna
│   │   → Sudah MoU dengan Solana Superteam Indonesia
│   │   → Pekerja Indonesia terima bayaran dalam Rupiah digital
│   │     — tidak terpapar volatilitas crypto atau kurs USD
│   │   → Kenapa IDRX bukan USDC:
│   │     ├── Seeker/pekerja Indonesia berpikir dalam Rupiah
│   │     ├── Tidak perlu konversi USD→IDR (hemat biaya & waktu)
│   │     ├── Align dengan kedaulatan Rupiah & regulasi BI
│   │     └── IDRX bisa langsung redeem ke IDR di bank lokal
│   │
│   ├── SPL Token (USDC — Untuk Global Payments)
│   │   → Dipakai saat company luar negeri hire talent Indonesia
│   │   → Auto-swap USDC→IDRX via DEX on-chain (Jupiter/Raydium)
│   │   → Seeker tetap terima dalam IDRX (Rupiah), company bayar USD
│   │
│   ├── Token Extensions (Token-2022)
│   │   → Advanced IDRX handling:
│   │   → Transfer Hook — auto-potong platform fee 5% setiap transfer
│   │   → Confidential Transfers — privacy untuk jumlah pembayaran
│   │   → Memo requirement — setiap transfer harus punya reason
│   │
│   └── Squads v4 (Multi-sig)
│       → Platform treasury management via multi-signature wallet
│       → Withdrawal butuh approval multiple signers
│       → Governance untuk platform fee changes
│
├── 🔗 INFRASTRUCTURE LAYER
│   │
│   ├── Helius (RPC + DAS API)
│   │   → High-performance RPC untuk read/write blockchain
│   │   → DAS (Digital Asset Standard) API — unified interface untuk
│   │     query semua NFTs (compressed & regular) + credentials
│   │   → Webhook — real-time notification saat on-chain event terjadi
│   │
│   ├── Solana Actions / Blinks
│   │   → Shareable transaction links — embed job listing sebagai
│   │     "Blink" di Twitter, WhatsApp, email
│   │   → Recruiter share link → seeker klik → langsung apply
│   │     tanpa buka website (transaction dari social media!)
│   │   → Contoh: "Apply sebagai Frontend Dev di Gojek" [Blink URL]
│   │
│   ├── Clockwork (Automated Transactions)
│   │   → Scheduled on-chain actions tanpa manual trigger:
│   │   → Auto-release escrow saat deadline tercapai
│   │   → Auto-update reputation score setiap X kontrak selesai
│   │   → Auto-reminder jika milestone mendekati deadline
│   │
│   └── Light Protocol (ZK Compression)
│       → Privacy-preserving credential verification:
│       → "Buktikan kamu punya gelar S1 tanpa reveal universitas mana"
│       → "Buktikan gaji kamu di atas Rp X tanpa reveal exact amount"
│       → Zero-knowledge proofs di Solana — cutting edge tech
│       → Reduces on-chain storage cost 99% via ZK state compression
│
├── 🔑 AUTH & WALLET LAYER
│   │
│   ├── Privy SDK
│   │   → Login pakai email → wallet Solana dibuat otomatis
│   │   → Embedded wallet — user tidak perlu install apa pun
│   │   → Supports: email, Google, Apple login → semua dapat wallet
│   │
│   ├── Phantom (Optional)
│   │   → Untuk power user Web3 yang sudah punya wallet
│   │   → Connect existing wallet → import reputation & credentials
│   │
│   └── @solana/kit (Client SDK)
│       → Next-gen JavaScript SDK untuk Solana (pengganti web3.js)
│       → Tree-shakeable, type-safe, modern API
│       → Dipakai di frontend untuk semua blockchain interactions
│
└── 🧪 TESTING & DEVELOPMENT
    │
    ├── Surfpool (Local Mainnet Simulation)
    │   → Test dengan data mainnet real tanpa biaya
    │   → Simulate escrow, credential minting, dispute di local
    │
    ├── Anchor Test Framework
    │   → Unit test setiap program instruction
    │   → Integration test cross-program calls
    │
    └── Program-Test (Solana BPF)
        → Low-level test runtime Solana programs
        → Verify security: overflow, unauthorized access, re-entrancy
```

#### Interaksi Antar Program — Composability

```
Contoh Flow: Seeker menyelesaikan project → pembayaran → reputasi update

   Recruiter approve milestone
            │
            ▼
   ┌─── ESCROW PROGRAM ───────────────────────┐
   │  1. Verify milestone completion           │
   │  2. Calculate: amount - 5% fee            │
   │  3. Transfer IDRX ke seeker wallet        │
   │  4. Transfer 5% ke platform treasury      │
   │  5. Emit event: MilestoneCompleted        │
   └───────────┬───────────────────────────────┘
               │ CPI (Cross-Program Invocation)
               ▼
   ┌─── REPUTATION PROGRAM ───────────────────┐
   │  6. Update seeker's Soulbound card:       │
   │     → jobs_completed += 1                 │
   │     → update rating & on-time %           │
   │  7. Check achievements:                   │
   │     → If 10th job → mint "10 Jobs" badge  │
   │     → If avg rating > 4.8 → "Top Rated"  │
   │  8. Recalculate reputation score          │
   └───────────┬───────────────────────────────┘
               │ CPI
               ▼
   ┌─── JOB REGISTRY ────────────────────────┐
   │  9. Update contract status: "completed"   │
   │  10. Record hire event on-chain           │
   │  11. Update platform analytics            │
   └──────────────────────────────────────────┘

   Semua ini terjadi dalam 1 transaksi Solana (~400ms, <$0.01)
```

#### Credential Verification Flow

```
Contoh: Universitas issue ijazah → Recruiter verify → Seeker apply

   ┌─── ISSUER (Universitas/BLK) ─────────────┐
   │  1. Register sebagai verified issuer       │
   │  2. Issue credential:                      │
   │     → Hash(nama, gelar, tahun, IPK)       │
   │     → Simpan hash on-chain                │
   │     → Mint credential cNFT ke seeker      │
   └───────────────────────────────────────────┘
               │
               ▼
   ┌─── SEEKER ────────────────────────────────┐
   │  3. Credential muncul di profil:           │
   │     "S1 Informatika — Verified ✓"         │
   │  4. Saat apply job, credential otomatis    │
   │     di-attach                              │
   └───────────────────────────────────────────┘
               │
               ▼
   ┌─── RECRUITER ─────────────────────────────┐
   │  5. Lihat profil seeker:                   │
   │     → "Credential verified on-chain"      │
   │     → Klik → lihat issuer, tanggal, hash  │
   │  6. Tidak perlu telpon universitas         │
   │  7. Trust level: on-chain verified         │
   └───────────────────────────────────────────┘

   Dengan ZK Compression (Light Protocol):
   → Seeker bisa buktikan "punya S1" tanpa reveal universitas mana
   → Berguna untuk blind hiring / mengurangi bias
```

#### Blinks — Job Listing di Social Media

```
Recruiter post lowongan di hyreMe
        │
        ▼
Platform generate Solana Blink URL:
  https://hyreme.xyz/blink/apply/frontend-dev-gojek
        │
        ▼
Recruiter share di Twitter/LinkedIn/WhatsApp:
  "🔥 Hiring Frontend Dev! Apply langsung: [Blink URL]"
        │
        ▼
Seeker klik Blink → pop-up transaction preview:
  ┌─────────────────────────────────┐
  │  Apply: Frontend Developer       │
  │  Company: Gojek                  │
  │  Salary: Rp 15-25M/bulan        │
  │                                  │
  │  [✅ Apply Now]  [View Details]  │
  └─────────────────────────────────┘
        │
        ▼
Satu klik → signed transaction → application submitted on-chain
  → Tidak perlu buka website
  → Tidak perlu login ulang (Privy embedded wallet)
  → Proof of application tersimpan on-chain
```

#### Cost Comparison — Kenapa Solana Stack Ini Feasible

| Operasi | Biaya di Solana | Biaya di Ethereum | Biaya Tradisional |
|---------|----------------|-------------------|-------------------|
| Mint 1 credential badge (cNFT) | ~$0.000005 | $5-50 | N/A (database) |
| Mint 1 juta badges | ~$5 (5 SOL) | $5-50 juta | N/A |
| Escrow creation | <$0.01 | $20-100 | Rekening bersama (gratis tapi lambat) |
| Escrow release | <$0.01 | $10-50 | Transfer bank ($0 tapi 1-3 hari) |
| Credential verification | <$0.01 | $5-20 | Manual (call/email issuer, berhari-hari) |
| Dispute resolution vote | <$0.01 | $10-30 | Mediator manusia ($100-500) |
| Reputation update | <$0.01 | $5-20 | Platform database (free tapi terkunci) |
| **Total per hire cycle** | **<$0.10** | **$50-300** | **$0 tapi slow & unverifiable** |

#### Kenapa IDRX, Bukan USDC?

> **Prinsip: Pekerja Indonesia berpikir dalam Rupiah. Bayar mereka dalam Rupiah digital.**

**Apa itu IDRX?**
- Stablecoin yang di-peg 1:1 ke Rupiah Indonesia (1 IDRX = Rp 1)
- Fully regulated, di-audit oleh CertiK, reserves di bank lokal
- Sudah MoU dengan **Solana Superteam Indonesia** untuk tokenisasi aset berbasis Rupiah
- 40,000+ pengguna aktif, tersedia di exchange berlisensi Indonesia

**Kenapa bukan USDC/USDT?**

| Aspek | IDRX (Rupiah) | USDC (Dollar) |
|-------|---------------|---------------|
| **Denominasi** | Rupiah — bahasa uang pekerja Indonesia | Dollar — asing, perlu konversi mental |
| **Volatilitas kurs** | Tidak ada — 1 IDRX = Rp 1 selalu | Terpapar fluktuasi USD/IDR (bisa rugi 5-10%) |
| **Redeem ke bank** | Langsung redeem ke IDR di bank lokal | Perlu konversi USDC→IDR dulu (biaya + waktu) |
| **Regulasi** | Selaras dengan kedaulatan Rupiah & kebijakan BI | BI secara historis ketat soal transaksi USD domestik |
| **Presentasi ke juri** | "Kami pakai Rupiah digital — menjaga kedaulatan mata uang" | "Kami pakai Dollar digital" (bisa jadi red flag) |
| **UX** | "Gaji Rp 15.000.000" — langsung paham | "Gaji 900 USDC" — perlu hitung kurs |

**Payment Flow:**

```
┌────────────────────────────────────────────────────────────┐
│  FLOW A: Company Indonesia → Pekerja Indonesia             │
│                                                            │
│  Company bayar IDRX → Escrow IDRX → Pekerja terima IDRX  │
│  → Redeem ke IDR di bank lokal                             │
│  Semua dalam Rupiah. Simple.                               │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  FLOW B: Company Luar Negeri → Pekerja Indonesia           │
│  (Phase 2+: Remote Global Jobs)                            │
│                                                            │
│  Company bayar USDC → Auto-swap USDC→IDRX via DEX         │
│  (Jupiter/Raydium) → Escrow IDRX → Pekerja terima IDRX   │
│  → Redeem ke IDR di bank lokal                             │
│                                                            │
│  Company bayar dalam Dollar, pekerja terima dalam Rupiah.  │
│  Swap otomatis, tidak perlu manual convert.                │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  FLOW C: Pekerja mau terima USDC langsung                  │
│  (Opsional, untuk yang prefer USD)                         │
│                                                            │
│  Pekerja set preference: "Terima dalam USDC"              │
│  → Escrow USDC → Pekerja terima USDC langsung             │
│  Flexibility untuk digital nomad / pekerja remote global   │
└────────────────────────────────────────────────────────────┘
```

**Pitch ke juri:**
*"Kami menggunakan IDRX — stablecoin Rupiah Indonesia yang sudah diaudit CertiK dan bekerja sama dengan Solana Superteam Indonesia. Pekerja Indonesia terima bayaran dalam Rupiah digital, bukan Dollar. Ini menjaga kedaulatan mata uang nasional sekaligus memberikan kecepatan blockchain — transfer instan, biaya hampir nol, 24/7. Kalau company luar negeri hire talent Indonesia, mereka bayar USDC yang otomatis di-swap ke IDRX — pekerja kita tetap terima Rupiah."*

### Prinsip UX: Blockchain Harus "Invisible"

> **"User tidak perlu tahu mereka pakai blockchain. Mereka login pakai email, apply kerja, terima pembayaran — 5 program Solana bekerja di belakang layar."**

| Yang User Lihat | Yang Terjadi di Belakang |
|-----------------|--------------------------|
| Login pakai email | Privy membuat wallet Solana otomatis |
| Badge "Verified ✓" di profil | Credential tersertifikasi on-chain via Program 3 (Credential Registry) |
| Progress bar escrow "Dana Terkunci → Dirilis" | Program 1 (Escrow) mengelola multi-milestone IDRX |
| Kartu reputasi dengan bintang & stats | Program 2 (Reputation) mint Soulbound cNFT, score update otomatis |
| "Ajukan Dispute" button | Program 4 (Dispute Resolution) buat case, arbitrator di-assign |
| Riwayat kontrak di dashboard | Program 5 (Job Registry) menyimpan semua hire records immutable |
| Share lowongan di WhatsApp/Twitter | Solana Blink URL — seeker bisa apply langsung dari link |
| "Bayar Rp 500.000" button | SPL Token transfer IDRX via Program 1, fee auto-potong 5% |

**Saat demo ke juri, sampaikan:**
1. **Login pakai email** → *"Semudah login Instagram — tidak perlu paham crypto"*
2. **Badge Verified** → *"Ini tersertifikasi on-chain, tapi user cuma lihat centang hijau"*
3. **Escrow progress** → *"Dana terkunci otomatis, dirilis saat milestone selesai — smart contract menjamin, bukan manusia"*
4. **Soulbound NFT card** → *"Ini CV digital permanen yang tidak bisa dipalsukan — ikut kamu selamanya, gratis"*
5. **Blink sharing** → *"Recruiter share link lowongan di WhatsApp, seeker klik dan langsung apply — satu klik, on-chain"*

### Demo Talking Points — Antisipasi Pertanyaan Teknis Juri

> **Juri: "Kenapa harus pakai blockchain? Bisa saja pakai database biasa."**

**Jawaban:**
*"Database biasa bisa handle escrow dan profil. Tapi ada 3 hal yang database tidak bisa: (1) Portabilitas — kalau hyreMe tutup, reputasi dan credential user tetap ada di Solana, bisa dipakai di platform lain. (2) Verifikasi tanpa perantara — credential on-chain bisa diverifikasi siapa pun tanpa tanya issuer, kapan pun. (3) Composability — 5 program on-chain kami saling bicara dalam 1 transaksi: escrow release → reputation update → contract record, semua dalam 400ms. Dengan database, kita butuh message queue, saga pattern, dan banyak boilerplate untuk achieve hal yang sama."*

> **Juri: "Apakah user Indonesia siap pakai blockchain?"**

**Jawaban:**
*"User tidak perlu tahu mereka pakai blockchain — kami sengaja buat invisible. Login pakai email, bukan connect wallet. Yang mereka rasakan: proses lebih transparan, credential lebih dipercaya, pembayaran lebih aman. 20 juta lebih warga Indonesia sudah terdaftar di platform crypto — awareness sudah ada, tinggal buat UX-nya semudah mungkin."*

> **Juri: "Kok banyak program? Kenapa tidak 1 smart contract saja?"**

**Jawaban:**
*"Separation of concerns — sama seperti microservices di backend tradisional. Escrow Program hanya urus pembayaran, Reputation Program hanya urus badges. Kalau kami perlu upgrade logic dispute, kami hanya redeploy Program 4 tanpa ganggu escrow. Di Solana ini disebut composability — program saling panggil via CPI (Cross-Program Invocation) dalam 1 transaksi atomik. Ini best practice di Solana development."*

> **Juri: "Compressed NFT itu apa? Kenapa tidak NFT biasa?"**

**Jawaban:**
*"NFT biasa di Solana itu menyimpan data per-account — mint 1 juta reputasi badge biayanya sekitar 24,000 SOL atau $3.3 juta. Compressed NFT pakai Merkle tree — hanya root hash yang disimpan on-chain, data di-index off-chain. Hasilnya: mint 1 juta badge hanya ~5 SOL, sekitar $700. Ini memungkinkan kami kasih badge gratis ke semua user tanpa khawatir biaya. Teknologinya dari Metaplex Bubblegum v2 — sudah production-ready di Solana."*

## Design System

### Theme: Clean Modern Light

Inspired by Placed & Fuzu — clean, professional, approachable. Not dark/glassmorphism.

### Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `bg-primary` | `#FFFFFF` | Main background |
| `bg-subtle` | `#F8FAFC` | Alternating sections, card backgrounds |
| `brand-blue` | `#2563EB` | Buttons, links, active states |
| `brand-purple` | `#7C3AED` | Agent/AI-related accents |
| `success` | `#10B981` | Verified badges, completed, "Applied" |
| `warning` | `#F59E0B` | Pending states, attention needed |
| `error` | `#EF4444` | Error states, destructive actions |
| `accent-stat` | `#D4E157` / `#E8F5E9` | Stat card backgrounds |
| `text-primary` | `#1E293B` | Headings, primary text |
| `text-secondary` | `#64748B` | Body text, descriptions |
| `border` | `#E2E8F0` | Card borders, dividers |

### Responsive Breakpoints

| Breakpoint | Width | Target |
|------------|-------|--------|
| `sm` | 640px | Large phones (landscape) |
| `md` | 768px | Tablets |
| `lg` | 1024px | Small laptops |
| `xl` | 1280px | Desktops |

Primary test widths: **375px** (mobile), **768px** (tablet), **1280px** (desktop).

### Cards & Surfaces

- White cards with subtle shadow (`shadow-sm` or `shadow-md`)
- Rounded corners (`rounded-xl` or `rounded-2xl`)
- Light border (`border border-gray-100`)
- No glassmorphism — clean solid backgrounds

### Typography

- **Font**: Inter (sans-serif), loaded via `next/font/google`
- **Headings**: Bold, dark, large — confident and clear
- **Body**: Regular weight, secondary gray
- **Stats/Numbers**: Extra bold, large, colored background cards (like Placed's 68%, 80% cards)

### Components Style

- **Buttons**: Rounded-full, solid fill primary (blue) + outline secondary. Minimum touch target 44×44px.
- **Badges/Pills**: Small rounded-full with colored bg (green for verified, purple for agent, blue for human)
- **Stat Cards**: Colored soft background (green/yellow tint) with large bold number + small label below
- **Step Flow**: Horizontal icons with connecting lines, numbered or icon-based (like Placed's "Get started in a few steps"). Stacks vertically on mobile.
- **Dashboard Cards**: 2×2 grid with illustrations or icons, each card has title + count/description + arrow
- **Profile Sidebar**: Avatar, name, progress bar, quick actions (like Fuzu). Collapses to top section on mobile.
- **Quick Action Pills**: Row of rounded pill buttons with icon + label (like Fuzu's bottom section)

### Layout Patterns

- **Landing**: Full-width hero → trust bar (company logos) → features grid → stats section → steps → CTA
- **Dashboard**: Sidebar (profile + actions) + main content area (cards grid + activity list)
- **Marketplace**: Top filter bar → card grid (3 cols desktop → 2 tablet → 1 mobile)

### Social Proof Elements (Landing)

- Avatar stack with "+2K Users" count
- Trusted by logos row
- Trustpilot-style rating badge
- Bullet points with checkmarks (Set up in minutes, No training required, etc.)

### Animations

- Subtle fade-in on scroll (framer-motion `whileInView`)
- Hover lift on cards (`hover:shadow-lg hover:-translate-y-1`)
- Smooth transitions on state changes
- Stat number count-up animation on landing page
- Use `prefers-reduced-motion` to disable animations for accessibility

### Loading & Empty States

Even as a PoC, these states are needed for polish:
- **Loading**: Skeleton cards (pulsing gray rectangles) for marketplace pages
- **Empty**: Friendly illustration + "Belum ada data" message
- **AI Processing**: Multi-step progress indicator with animated dots (used in `/match`)

## Authentication Flow (Mock Privy)

- **Primary login**: Email via mock Privy (familiar for Indonesian users)
- **Optional wallet connect**: If wallet has PopCard on-chain certificate, credentials auto-import
- After login, user has a basic profile (unverified)
- **"Connect PopCard" button** on profile — simulates verifying credentials:
  - Click → mock loading → verified badges appear on profile
  - Shows "Verified via PopCard" indicator
- PopCard is **optional** — an identity/trust layer, not a gatekeeper
- Users without PopCard can still use the platform, just without "verified" status

### Role Switching

The PoC supports two roles: **Job Seeker** and **Rekruter**. Role is selected after login (toggle in navbar or onboarding step). Dashboard, navigation items, and available actions change based on role.

> Note: PopCard claims "sertifikat on-chain" but doesn't publicly specify blockchain or NFT details. For the PoC we treat it as an on-chain certificate concept that can be visualized as verified badges.

## Data Model (Mock)

All data lives in `lib/mock-data.ts`. TypeScript interfaces define the shape:

```typescript
interface User {
  id: string
  name: string
  email: string
  role: 'job-seeker' | 'recruiter'
  avatar: string
  isPopCardVerified: boolean
  walletAddress?: string
  profileCompletion: number // 0-100
}

interface Job {
  id: string
  title: string
  company: string
  companyLogo: string
  type: 'full-time' | 'part-time' | 'project'
  location: string // e.g. "Jakarta" | "Remote"
  salary: { min: number; max: number; currency: string } // IDRX for project, IDR for FT/PT
  skills: string[]
  description: string
  postedAt: string // ISO date
  applicants: number
  isUrgent?: boolean
}

interface Talent {
  id: string
  name: string
  avatar: string
  title: string // e.g. "Frontend Developer"
  skills: Skill[]
  hourlyRate: number // IDRX
  rating: number // 0-5
  completedJobs: number
  onTimeRate: number // 0-100%
  isPopCardVerified: boolean
  bio: string
  portfolio: PortfolioItem[]
  memberSince: string
  availability: 'available' | 'busy' | 'unavailable'
}

interface Skill {
  name: string
  level: 'beginner' | 'intermediate' | 'expert'
  isVerified: boolean // via PopCard or on-chain
}

interface PortfolioItem {
  title: string
  description: string
  rating: number
  completedAt: string
}

interface Contract {
  id: string
  jobTitle: string
  talentName: string
  talentAvatar: string
  type: 'full-time' | 'part-time' | 'project'
  amount?: number // IDRX, only for project-based
  platformFee?: number // 5%, only for project-based
  status: 'funded' | 'in-progress' | 'delivered' | 'released' | 'hired' | 'active' | 'ended'
  createdAt: string
  milestones?: Milestone[] // only for project-based
}

interface Milestone {
  title: string
  amount: number
  status: 'pending' | 'in-progress' | 'completed' | 'released'
}

interface MatchResult {
  talent: Talent
  matchScore: number // 0-100
  compatibilityBreakdown: {
    skills: number
    experience: number
    availability: number
    cultureFit: number
  }
  whyMatch: string // e.g. "3 tahun pengalaman React, portfolio fintech"
}

interface AIRecommendation {
  job: Job
  matchScore: number
  reason: string // e.g. "Cocok karena pengalaman React 3 tahun dan minat di fintech"
}
```

## State Management

Client-side state via React Context — no external state library needed for a PoC:

| Context | State | Used By |
|---------|-------|---------|
| `AuthContext` | `user`, `isLoggedIn`, `login()`, `logout()` | Navbar, Dashboard, all protected pages |
| `RoleContext` | `role`, `switchRole()` | Navbar toggle, Dashboard, conditional nav items |
| `PopCardContext` | `isVerified`, `connectPopCard()` | Profile, TalentProfile, VerifiedBadges |

Contexts are composed in `app/layout.tsx` via a `<Providers>` wrapper.

## File Structure

```
src/
  app/
    layout.tsx              # Root layout: Providers, Inter font, Navbar, Footer
    page.tsx                # Landing page
    globals.css             # Tailwind config + custom utilities
    jobs/
      page.tsx              # Job board — job seekers browse lowongan
      [id]/page.tsx         # Job detail + "Lamar" button
    talent/
      page.tsx              # Talent pool — rekruter browse kandidat
      [id]/page.tsx         # Talent detail profile with verified badges
    post-job/page.tsx       # Rekruter posting lowongan (prompt-style)
    match/page.tsx          # AI screening & matching flow
    contract/page.tsx       # Contract creation (escrow / kontrak)
    dashboard/page.tsx      # Dashboard (role-based: job seeker / rekruter)
  components/
    providers/Providers.tsx         # Composed context providers
    layout/Navbar.tsx               # Top nav with role toggle + auth
    layout/Footer.tsx               # Site footer
    landing/
      Hero.tsx                      # Hero section with CTAs + social proof
      TrustBar.tsx                  # Company logos row
      StatsSection.tsx              # Stat cards with count-up animation
      HowItWorks.tsx                # Step flow for both roles
      Features.tsx                  # Feature grid
      UseCases.tsx                  # Use case cards
      CTASection.tsx                # Final call-to-action
    jobs/
      JobCard.tsx                   # Single job listing card
      JobDetail.tsx                 # Full job detail view
      FilterBar.tsx                 # Filter controls
      AIRecommendations.tsx         # "Rekomendasi Untukmu" section
    talent/
      TalentCard.tsx                # Single talent card in grid
      TalentProfile.tsx             # Full talent profile
      VerifiedBadges.tsx            # On-chain credential badges
      CompatibilityScore.tsx        # Visual match percentage
    match/
      MatchingAnimation.tsx         # Multi-phase AI screening animation
      MatchResult.tsx               # Single match result card
    contract/
      ContractCard.tsx              # Contract details
      EscrowCard.tsx                # Escrow status + timeline
      MilestoneTracker.tsx          # Project milestone progress
    dashboard/
      JobSeekerDashboard.tsx        # Job seeker view
      RecruiterDashboard.tsx        # Recruiter view
      ProfileSidebar.tsx            # Sidebar with avatar + progress
      ContractRow.tsx               # Contract list item
      ReputationBadge.tsx           # Soulbound NFT display
      StatsGrid.tsx                 # Stats overview cards
    ui/
      Card.tsx                      # Reusable card wrapper
      Button.tsx                    # Primary / outline / ghost variants
      Badge.tsx                     # Status badge / pill
      StatCard.tsx                  # Colored stat display
      AuthButton.tsx                # Login / logout toggle
      PageHeader.tsx                # Page title + breadcrumb
      Skeleton.tsx                  # Loading skeleton
      EmptyState.tsx                # Empty state with illustration
  lib/
    mock-data.ts            # All mock data: jobs, talents, contracts, recommendations
    constants.ts            # Colors, enums, config values
    utils.ts                # Formatting helpers (currency, date, percentage)
  hooks/
    useAuth.ts              # Mock Privy auth state (email login + optional wallet)
    usePopCard.ts           # Mock PopCard verification state
    useRole.ts              # Role switching logic
  types/
    index.ts                # All TypeScript interfaces (User, Job, Talent, etc.)
```

## Pages

### 1. Landing Page (`/`)

- **Hero**: "Rekrut Lebih Cepat, Lamar Lebih Mudah" + CTAs (Cari Lowongan / Pasang Lowongan) + avatar stack social proof ("2K+ Users")
- **Trust Bar**: "Dipercaya 100+ perusahaan" with logo row
- **Stats Section**: Colored stat cards — "68% Lebih Cepat", "5% Biaya Platform", "92% Akurasi Matching", "10K+ Talent Pool"
- **How It Works (Rekruter)**: Posting Lowongan → AI Screening → Review Kandidat → Kontrak
- **How It Works (Job Seeker)**: Buat Profil → Verifikasi Skills → Lamar/Di-match AI → Dapat Kerja
- **Features**: AI Screening, Verified Credentials, Escrow Payment, Soulbound Reputation
- **Use Cases**: Job seekers finding work faster, companies hiring verified talent, AI screening ribuan CV dalam detik
- **CTA Section**: Final call to action — "Mulai Sekarang"

### 2. Job Board (`/jobs`)

- **Untuk Job Seeker**: browse lowongan yang tersedia
- **"Rekomendasi Untukmu"** section di atas — AI agent menyarankan lowongan & perusahaan yang cocok berdasarkan profil, skills, dan career goals. Setiap rekomendasi ada penjelasan singkat kenapa cocok (e.g., "Cocok karena pengalaman React 3 tahun dan minat di fintech")
- Filter bar: job type (Full-time / Part-time / Project) + kategori + lokasi + search
- Grid of job cards: company, title, job type, salary range, skills needed, posted date
- Clicking a card → job detail page
- 8-10 mock lowongan dari berbagai perusahaan

### 3. Job Detail (`/jobs/[id]`)

- Full job description, requirements, salary range
- Company info sidebar
- Skills required with match indicator (if logged in)
- "Lamar Sekarang" button (job seeker) or "Edit Lowongan" (if own job)
- Related jobs section at bottom

### 4. Talent Pool (`/talent`) — Rekruter View

- **Untuk Rekruter**: browse kandidat yang tersedia
- Filter bar: skills, availability, verified status, search
- Grid of talent cards: avatar, name, skills, rate, rating, verified badges
- Clicking a card → talent detail profile

### 5. Talent Profile (`/talent/[id]`)

- Full profile page for a candidate
- **Verified Credentials Section**: on-chain verified skill badges with proof indicator (e.g., "Verified via PopCard" or "On-chain Certified")
- **Compatibility Score**: visual percentage showing match with job requirements
- **Portfolio/Past Work**: mock list of completed jobs with ratings
- **Stats**: completed jobs, on-time rate, avg rating, member since
- **CTA**: "Rekrut" button → navigates to `/contract`

### 6. Post a Job (`/post-job`) — Rekruter

- **Prompt-style input** at the top: pre-filled dengan *"Saya butuh Frontend Developer dengan pengalaman React dan Solana, part-time, budget Rp 30.000.000/bulan"*
- Below: auto-filled structured fields — title, job type (FT/PT/Project), skills, budget/salary, deadline
- All fields **pre-filled with mock data** — demo bisa langsung klik tanpa typing
- "Cari Kandidat" button → navigates to `/match`

### 7. AI Screening & Matching (`/match`) — Demo Highlight

This is the showpiece page for the ideathon demo. Multi-phase animation:

1. "Menganalisis kebutuhan..." (2s) — parse job requirements
2. "Scanning 10,247 kandidat..." (2s) — searching talent pool
3. "AI screening & ranking..." (1.5s) — scoring candidates
4. Results reveal — 3 kandidat terbaik dengan match scores (97%, 92%, 87%)

Each result shows:
- Candidate card with avatar, name, title
- Match score (large, colored)
- **Compatibility breakdown**: skills, experience, availability, culture fit (radar chart or bar breakdown)
- "Kenapa cocok" explanation text
- Verified badge count
- "Buat Kontrak" button per candidate

### 8. Contract & Payment (`/contract`)

- **Escrow** is only for **project-based** jobs — IDRX locked upfront, released on delivery, 5% platform fee
- **Full-time / Part-time** jobs — platform handles matching and contract creation only, salary payments are handled outside the platform
- Contract details card: talent, job, job type, amount, fee (project only)
- Mock Solana tx preview (for escrow)
- "Fund Escrow" button for project jobs / "Buat Kontrak" button for FT/PT
- **Milestone tracker** for project-based: visual progress through milestones
- Timeline (project): Funded → In Progress → Delivered → Released
- Timeline (FT/PT): Hired → Active → Ended

### 9. Dashboard (`/dashboard`)

Tampilan berbeda berdasarkan role:

**Job Seeker Dashboard:**
- **Sidebar**: Profile avatar, name, profile completion progress bar, "Connect PopCard" button (if not verified)
- **Main area**: 2×2 card grid — Lowongan Untukmu, Lamaran Saya, Reputasi Saya, Kontrak Aktif
- **Stats row**: Total Earned, Completed Jobs, Reputation Score
- **Soulbound NFT Identity Card**: verified credentials, reputation tier, on-chain proof
- **Shareable Profile Link**: URL profil yang bisa dibagikan (Web3 resume)

**Rekruter Dashboard:**
- **Sidebar**: Company profile, "Connect PopCard" button
- **Main area**: 2×2 card grid — Lowongan Saya, Kandidat Baru, Kontrak Aktif, AI Screening Results
- **Stats row**: Total Hired, Active Jobs, Avg Time-to-Hire

## Navigation Flow

```
Landing (/)
  ├─ [Login] → role selection
  │
  ├─ "Cari Lowongan" → /jobs (Job Board)
  │   └─ Click card → /jobs/[id] (Job Detail)
  │       └─ "Lamar" → /dashboard (with application confirmation)
  │
  ├─ "Pasang Lowongan" → /post-job (Post Job)
  │   └─ "Cari Kandidat" → /match (AI Matching)
  │       └─ "Buat Kontrak" → /contract
  │           └─ "Fund Escrow" / "Buat Kontrak" → /dashboard
  │
  ├─ Navbar: Browse Talent → /talent (Talent Pool, recruiter only)
  │   └─ Click card → /talent/[id] (Talent Profile)
  │       └─ "Rekrut" → /contract
  │
  └─ Navbar: Dashboard → /dashboard (role-based)
```

## Implementation Order

Build in flow order so that each step is demoable:

| Phase | What | Pages / Components | Est. |
|-------|------|--------------------|------|
| 1. Scaffold | `create-next-app`, install deps, layout, globals, providers | `layout.tsx`, `globals.css`, Providers | 1-2 hr |
| 2. UI Primitives | Reusable components | Card, Button, Badge, StatCard, Skeleton, EmptyState, PageHeader, Navbar, Footer | 2-3 hr |
| 3. Data Layer | Mock data, types, hooks | `types/`, `mock-data.ts`, `constants.ts`, `utils.ts`, auth/role/PopCard hooks | 1-2 hr |
| 4. Landing | Full landing page | Hero, TrustBar, Stats, HowItWorks, Features, UseCases, CTA | 3-4 hr |
| 5. Job Board | Browse + detail | `/jobs`, `/jobs/[id]`, FilterBar, JobCard, JobDetail, AIRecommendations | 2-3 hr |
| 6. Talent Pool | Browse + profile | `/talent`, `/talent/[id]`, TalentCard, TalentProfile, VerifiedBadges, CompatibilityScore | 2-3 hr |
| 7. Post Job | Job creation form | `/post-job` | 1-2 hr |
| 8. AI Matching | Screening animation + results | `/match`, MatchingAnimation, MatchResult | 2-3 hr |
| 9. Contract | Escrow + contract creation | `/contract`, ContractCard, EscrowCard, MilestoneTracker | 2-3 hr |
| 10. Dashboard | Role-based dashboard | `/dashboard`, both role views, all dashboard components | 3-4 hr |
| 11. Polish | Animations, responsive, a11y | All pages | 2-3 hr |

**Total estimate: ~22-32 hours**

Dependencies: Phase 1-3 must complete first. Phases 4-10 are mostly independent but best built in order for demo flow continuity.

## E2E Demo Flow

Dua jalur demo — bisa pilih salah satu atau keduanya:

### Demo A: Rekruter Flow (recommended for judges)

1. **Landing** → Pahami konsep, lihat stats & social proof
2. **Login** → Email via mock Privy → pilih role Rekruter
3. **Post Lowongan** → Prompt pre-filled, klik "Cari Kandidat"
4. **AI Screening** → Animasi AI screening → 3 kandidat terbaik muncul
5. **Lihat Profil Kandidat** → Verified credentials + compatibility score
6. **Buat Kontrak** → Escrow (project) atau kontrak (FT/PT)
7. **Dashboard Rekruter** → Lowongan aktif, kandidat, kontrak

### Demo B: Job Seeker Flow

1. **Landing** → Pahami konsep
2. **Login** → Email via mock Privy → pilih role Job Seeker
3. **Browse Lowongan** → Lihat AI recommendations + job board, filter by type
4. **Lihat Detail & Lamar** → Klik lowongan, lihat detail, klik "Lamar"
5. **Dashboard Job Seeker** → Lamaran saya, kontrak aktif, Soulbound NFT identity card

## Accessibility

Minimum a11y for a credible PoC:
- Semantic HTML (`nav`, `main`, `article`, `section`, `button` — not divs for everything)
- `alt` text on all images
- Keyboard navigable (focus visible, tab order)
- Color contrast ratio ≥ 4.5:1 for text
- `aria-label` on icon-only buttons
- `prefers-reduced-motion` respected for animations

## Verification

- [ ] `npm run build` completes without errors
- [ ] `npm run dev` and walk through Demo A (Rekruter Flow) end-to-end
- [ ] `npm run dev` and walk through Demo B (Job Seeker Flow) end-to-end
- [ ] Role switching works and shows correct dashboard/nav items
- [ ] PopCard connect flow works (mock) and badges appear
- [ ] AI matching animation plays smoothly with results
- [ ] Mobile responsive at 375px — all pages usable
- [ ] Tablet responsive at 768px — layout adapts correctly
- [ ] Desktop at 1280px — full layout as designed
- [ ] All navigation links work, no dead ends
- [ ] No console errors in browser dev tools
