# AI Customer Service — UMKM Bahari Kenjeran Surabaya

Chatbot layanan pelanggan berbasis **RAG (*Retrieval-Augmented Generation*)** yang dibangun menggunakan **Langflow v1.8.2**, **Google Gemini**, dan **Astra DB** untuk menjawab pertanyaan pelanggan seputar profil UMKM Bahari Kenjeran Surabaya secara otomatis berdasarkan dokumen referensi PDF.

Proyek ini dibuat sebagai bagian dari program **IT - AI Agent for Programming** (**IBM SkillsBuild × Hacktiv8 Indonesia**) dengan skor akhir proyek **91.40/100**.

## Masalah (Problem)
UMKM membutuhkan layanan pelanggan yang responsif untuk menjawab pertanyaan berulang seputar produk, harga, pemesanan, pembayaran, dan jam operasional tanpa harus membalas manual setiap saat. Chatbot AI biasa rentan mengarang jawaban (*halusinasi*) jika tidak dibekali sumber data spesifik usaha.

## Arsitektur & Alur Kerja (Process)
Workflow dibagi menjadi dua pipeline di dalam Langflow:

### Flow 1 — Data Ingestion (Penyimpanan Dokumen ke Vector DB)
1. **Read File (`Raw Content`):** Membaca isi dokumen PDF referensi profil usaha.
2. **Split Text:** Memecah teks menjadi potongan (*chunks*) dengan `Chunk Size: 1000`, `Chunk Overlap: 200`, dan `Separator: \n`.
3. **Google Generative AI Embeddings (`models/gemini-embedding-001`):** Mengubah potongan teks menjadi vektor (`output_dimensionality: 768`).
4. **Astra DB:** Menyimpan vektor dokumen ke dalam *vector database*.

### Flow 2 — RAG Query & Response (Sistem Tanya Jawab)
1. **Chat Input:** Menerima pertanyaan dari pelanggan.
2. **Astra DB (`Vector Search`, top `k = 4`) + Google Generative AI Embeddings:** Mencari 4 potongan dokumen paling relevan berdasarkan pertanyaan pengguna.
3. **Parser (`Stringify`):** Mengonversi hasil pencarian menjadi teks terstruktur.
4. **Prompt Template:** Menggabungkan konteks (`{context}`) dan pertanyaan (`{question}`) dengan instruksi peran sebagai *AI Customer Service UMKM Bahari Kenjeran Surabaya* (termasuk *guardrail* agar tidak mengarang informasi di luar *knowledge base*).
5. **Language Model (`gemini-3-flash-preview`, `temperature: 0.24`):** Menghasilkan jawaban faktual dan ramah dalam bahasa Indonesia.
6. **Chat Output:** Menampilkan respons akhir ke pengguna.

## Teknologi yang Digunakan
- **Langflow v1.8.2** — Orkestrasi alur kerja RAG
- **Google Gemini (`gemini-3-flash-preview`)** — *Language Model* (LLM)
- **Google Generative AI Embeddings (`models/gemini-embedding-001`)** — Model vektor (768 dimensi)
- **Astra DB** — *Vector database* untuk penyimpanan dan pencarian semantik

## Hasil (Result)
- Berhasil merancang alur RAG *end-to-end* mulai dari pembacaan PDF hingga respons percakapan kontekstual dengan *guardrail* anti-halusinasi.
- Meraih skor akhir proyek **91.40/100** pada program **IBM SkillsBuild × Hacktiv8 Indonesia**.

## Preview Workflow
![Workflow RAG Langflow](screenshot-workflow.png)

## Cara Menjalankan
1. Buka **Langflow** (v1.8.2 atau lebih baru, lokal atau cloud).
2. Pilih **Import** lalu unggah file `ai-cs-umkm-maritim.json`.
3. Siapkan database & collection di **Astra DB** dengan dimensi vektor **768** (agar cocok dengan `models/gemini-embedding-001`), lalu arahkan pengaturan **Database**, **Collection**, dan **API Endpoint** pada kedua node Astra DB ke akun milikmu (nilai default pada file ini masih berupa placeholder/nama contoh).
4. Atur kredensial milikmu di pengaturan Langflow (tidak disertakan di repositori ini demi keamanan):
   - `GOOGLE_API_KEY` (Google AI Studio / Gemini API key) — gunakan sebagai Global Variable / Environment Variable
   - **Astra DB Application Token** — isi pada kedua node Astra DB
5. *(Opsional)* Jika muncul error validasi `max_tokens`, pastikan nilainya diisi angka valid (mis. `2048`).
6. Unggah file PDF profil usaha milikmu pada node **Read File** (pastikan output memakai **`Raw Content`**), lalu jalankan **Flow 1** terlebih dahulu untuk mengindeks dokumen ke Astra DB.
7. Uji tanya jawab pelanggan pada **Flow 2** melalui menu **Playground**.

---
**Pembuat:** Finnan Ardinata — Politeknik Perkapalan Negeri Surabaya
