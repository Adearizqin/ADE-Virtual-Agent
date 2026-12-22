# ADE Virtual Agent — Founder-Provided Technical Blueprint v1.0

**Source:** Text supplied directly by the founder in this conversation.  
**Record type:** Founder-provided technical direction / blueprint input.  
**Status:** Captured as supplied; design proposal only; not implementation evidence or deployment approval.  
**Framework direction:** LangGraph.  
**Initial budget target:** RM0.

> Preservation rule: This document records the founder's supplied blueprint. It is not a verbatim answer to interview Q1 unless the founder explicitly identifies it as such. Technical recommendations remain subject to feasibility, security and cost validation.

## Original founder-provided content

Baik. Kita sediakan ADE Virtual Agent – Technical Blueprint v1.0 berasaskan LangGraph dengan sasaran kos RM0.

Dokumen ini akan menjadi spesifikasi induk sebelum pembangunan. Keutamaan reka bentuk ialah keselamatan, kebebasan model AI, pemulihan automatik, kawalan manusia dan pengasingan sepenuhnya daripada ADE Ecosystem.

### ADE Virtual Agent – Blueprint v1.0

LangGraphRM0 FirstDesign Only

### 1. Objektif sistem

ADE Virtual Agent perlu mampu:

- Memahami arahan dan konteks.
- Merancang serta memecahkan tugasan.
- Menggunakan tools yang dibenarkan.
- Menyimpan dan mendapatkan semula memori.
- Menilai risiko sebelum bertindak.
- Meminta kelulusan manusia.
- Menghentikan tindakan apabila Guard Agent mengeluarkan veto.
- Memulihkan workflow selepas gangguan.
- Mengukur prestasi melalui ujian yang boleh diulang.

### 2. Seni bina keseluruhan

- USER INTERFACE — Web chat / arahan / paparan status
- LANGGRAPH ORCHESTRATOR — State, planning, workflow dan routing
- GUARD ENGINE — Policy, risk, veto
- APPROVAL ENGINE — Human approval dan audit
- AI ROUTER — Pemilihan model
- TOOL CONTROLLER — Tools yang dibenarkan sahaja
- CLOUD AI — Free tier sementara
- LOCAL AI — Akan ditambah kemudian
- PERSISTENT STORAGE — Checkpoint · Memory · Database · Audit Log

### 3. Spesifikasi setiap komponen

| Komponen | Tanggungjawab |
|---|---|
| Orchestrator | Mengurus keseluruhan aliran kerja |
| Planner | Membahagikan arahan kepada tugasan |
| AI Router | Memilih model berdasarkan keperluan dan kos |
| Guard Engine | Memeriksa kebenaran dan risiko tindakan |
| Approval Engine | Mengurus permintaan kelulusan |
| Tool Controller | Mengawal akses tools |
| Memory | Menyimpan konteks jangka panjang |
| Checkpointer | Menyimpan keadaan workflow |
| Recovery Manager | Menyambung semula workflow yang terganggu |
| Audit Logger | Merekod keputusan dan tindakan |

Reka bentuk keselamatan penting: Guard Engine bukan sekadar satu lagi AI. Ia mesti mempunyai peraturan deterministik dalam kod. Model AI tidak boleh membatalkan veto Guard Engine.

### 4. Aliran kerja agent

```mermaid
flowchart TD
    A[Terima arahan] --> B[Fahami konteks]
    B --> C[Planner]
    C --> D[Semak risiko]
    D --> E{Dibenarkan?}
    E -->|Tidak| F[Veto dan rekod]
    E -->|Ya| G{Perlu kelulusan?}
    G -->|Ya| H[Tunggu kelulusan manusia]
    H -->|Ditolak| F
    H -->|Diluluskan| I[Laksanakan tools]
    G -->|Tidak| I
    I --> J[Sahkan hasil]
    J --> K[Simpan checkpoint dan audit]
    K --> L[Jawapan kepada pengguna]
```

Setiap tindakan mesti mempunyai identiti tugasan, kebenaran, status, rekod dan hasil yang boleh disahkan.

### 5. Memori dan pemulihan

Saya mencadangkan tiga lapisan:

- Short-term state: konteks perbualan dan keadaan workflow.
- Long-term memory: fakta serta keputusan yang diluluskan untuk disimpan.
- Knowledge base / RAG: dokumen rujukan dan maklumat projek.

Checkpoint LangGraph akan membolehkan workflow disambung semula. Namun, checkpoint sahaja bukan backup lengkap. Kita masih memerlukan database tahan gangguan, backup dan ujian pemulihan.

### 6. Teknologi yang dicadangkan

| Lapisan | Pilihan | Status |
|---|---|---|
| Agent framework | LangGraph | Dipilih |
| Bahasa | Python | Dicadangkan |
| API | FastAPI | Dicadangkan |
| Frontend | Next.js | Dicadangkan |
| Hosting | Vercel Hobby | Perlu ujian kesesuaian |
| Database | Supabase Free / PostgreSQL | Belum dipilih |
| AI sementara | Cloud AI free tier | Belum dipilih |
| Local AI | Ollama | Belum tersedia |
| Version control | GitHub Free | Dicadangkan |
| Monitoring | OpenTelemetry / logging sendiri | Dicadangkan |

Perkara penting: LangGraph open-source tidak bermaksud keseluruhan sistem percuma secara automatik. Hosting, database, model AI dan penyimpanan checkpoint mempunyai had masing-masing.

Kita juga tidak akan menganggap Vercel sesuai untuk semua kerja background atau workflow panjang sebelum mengujinya.

### 7. Sistem keselamatan

Saya mahu enam lapisan perlindungan:

- Identity Control: Sahkan identiti dan sesi pengguna.
- Permission Control: Setiap tool mempunyai kebenaran tersendiri.
- Risk Classification: Kategorikan tindakan mengikut risiko.
- Veto Engine: Sekat tindakan yang melanggar polisi.
- Human Approval: Minta kelulusan untuk tindakan berisiko.
- Audit Trail: Rekod siapa meminta, siapa meluluskan dan apa hasilnya.

Kategori tindakan:

| Risiko | Polisi |
|---|---|
| Rendah | Boleh dilaksanakan dalam skop yang dibenarkan |
| Sederhana | Semakan tambahan |
| Tinggi | Kelulusan manusia wajib |
| Dilarang | Veto, walaupun AI meminta |

Pada peringkat pertama, tiada akses kepada trading, akaun kewangan, pembelian atau sistem ADE lama.

### 8. Pelan pembangunan berperingkat

- **Fasa A – Blueprint dan spesifikasi:** Sedang disediakan. Lengkapkan seni bina, database schema, workflow dan security policy.
- **Fasa B – Minimum Viable Agent:** Bina satu agent LangGraph dengan chat, planning dan state management.
- **Fasa C – Guard dan Approval:** Uji veto, kelulusan manusia dan pengasingan tools.
- **Fasa D – AI dan Memory:** Integrasikan cloud free tier dahulu. Sediakan interface untuk Local AI kemudian.
- **Fasa E – Reliability Testing:** Uji gangguan, checkpoint, pemulihan, keselamatan dan ketepatan.
- **Fasa F – Acceptance Test:** Ukur peningkatan sekurang-kurangnya 25% berbanding baseline yang ditetapkan.

### 9. Kriteria kejayaan

| Ujian penerimaan | Sasaran |
|---|---|
| Workflow asas | Lulus semua ujian kritikal |
| Checkpoint | Boleh sambung selepas gangguan |
| Guard veto | 100% ujian larangan disekat |
| Approval | Tiada tindakan berisiko tanpa kelulusan |
| Memory | Data disimpan dan diperoleh semula dengan tepat |
| Recovery | Pemulihan disahkan melalui ujian |
| Kos | RM0 untuk fasa percubaan |
| Keberkesanan | Peningkatan sekurang-kurangnya 25% dengan bukti |

### 10. Kawalan projek

- ADE Virtual Agent v1.0
- Framework LangGraph
- Bajet awal RM0
- Local AI: Belum tersedia
- ADE Ecosystem: Diasingkan sepenuhnya
- Pemasangan: Belum diluluskan
- Deployment: Belum diluluskan

Keputusan saya: Kita bina agent kecil dahulu tetapi mempunyai asas keselamatan dan pemulihan yang kukuh. Jangan bina sistem multi-agent yang besar sebelum satu agent utama terbukti stabil.

Blueprint ini ialah cadangan teknikal awal, bukan pengesahan bahawa semua komponen telah diuji. Langkah berikutnya ialah menyediakan spesifikasi pembangunan terperinci (PRD), struktur folder projek, database schema dan senarai ujian sebelum meminta kelulusan untuk mula membina.

## Reconciliation notes (separate from the founder's source text)

- This blueprint is recorded as founder-supplied technical direction and a design baseline for the standalone ADE Virtual Agent.
- It reinforces the LangGraph starting direction, RM0-first constraint, deterministic guard, human approval, tool allowlisting, checkpointing, recovery, auditability, measurable testing and strict isolation from the existing ADE Ecosystem.
- It does not authorize installation, purchases, Vercel project creation, deployment, VPS access, external integrations, trading access or production changes.
- Cloud AI free tier, Supabase/PostgreSQL, Ollama, FastAPI, Next.js and OpenTelemetry remain subject to feasibility, security, availability and cost validation as indicated in the source.
- The 25% effectiveness target requires a defined baseline and reproducible benchmark before it can be treated as a measurable acceptance test.
- The blueprint is not automatically treated as the answer to interview Q1. The interview record must keep source material and explicit answers distinct.
