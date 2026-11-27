Menggunakan knowledge base FAQ (59 entri, 8 kategori) sebagai sumber kebenaran.

## 1. Problem Statement

**Objective.** Membangun sistem yang dapat menemukan entri FAQ paling relevan
terhadap pertanyaan pelanggan — bahkan saat pengguna memakai kata/frasa berbeda —
dan menyusun jawaban natural dari FAQ tersebut via LLM.

**Sumber data.** `data/ecommerce_faq_knowledge_base.csv` — 59 entri FAQ e-commerce
Indonesia, kolom: `faq_id`, `category`, `question`, `answer`.

**Batasan & Asumsi.**

- LLM **hanya** boleh menjawab dari FAQ yang ditemukan (no external knowledge).
- Dataset statis (tidak real-time), cukup kecil (59 entri).
- Bahasa: Indonesia informal & formal.

## 2. Hasil Pengujian

1. Berapa lama estimasi waktu pengiriman barang? - 0.4701925218105316
2. Metode pembayaran apa saja yang tersedia? - 0.4365009665489197
3. Pesanan saya nggak sampai-sampai padahal udah lama banget, gimana dong? - 0.4592543840408325
4. Bisa gak saya beli barang ini dengan cara dicicil aja? - 0.4232068955898285
5. Saya mau balikin barang karena gak sesuai deskripsi, prosedurnya gimana? - 0.35053449869155884
6. Apakah platform ini menyediakan layanan investasi saham? - 0.6469857692718506
7. Bagaimana cara saya jadi affiliate atau mitra resmi platform? - 0.7534933090209961
