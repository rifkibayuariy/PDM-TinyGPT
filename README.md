# Proyek Data Mining (ST167): Membangun Tiny GPT dengan Mini Corpus

Repositori ini berisi implementasi mandiri arsitektur Tiny GPT menggunakan pustaka PyTorch dan SentencePiece, dilatih dengan mini corpus kustom berbahasa Indonesia.

**Disusun Oleh:**
- **Nama:** Rifki Bayu Ariyanto
- **NIM:** 23.11.5702
- **Kelas:** ProyekD3

---

## 📂 Tentang Corpus
- **Topik:** Ekosistem Frontend Web Development Modern (Next.js, React, Tailwind CSS, dll).
- **Ukuran:** ~2.300 kata.
- **File:** `corpus.txt`

## ⚙️ Arsitektur & Hyperparameters
Model dilatih menggunakan arsitektur berbasis Transformer dengan parameter yang ditingkatkan untuk mengakomodasi kosakata teknis:
- **Tokenizer:** SentencePiece (BPE)
- **Vocab Size:** 500
- **Block Size (Context):** 32
- **Embedding Dimension:** 64
- **Attention Heads:** 4
- **Layers:** 4
- **Epochs:** 3000

## 📈 Hasil Pelatihan (Training Logs)
Pelatihan menunjukkan konvergensi yang sangat baik dan stabil:
```text
Vocab size yang digunakan: 500
Memulai pelatihan model...
Step 0, loss=6.4132
Step 300, loss=3.4220
Step 600, loss=1.7128
Step 900, loss=0.5896
Step 1200, loss=0.3540
Step 1500, loss=0.2727
Step 1800, loss=0.2805
Step 2100, loss=0.2247
Step 2400, loss=0.2003
Step 2700, loss=0.1885
```

## 🤖 Hasil Generasi Teks
Setelah dilatih, model diuji untuk menghasilkan kalimat baru berdasarkan *prompt* awal `"Next.js adalah"`. Berikut adalah keluaran mentah (*raw output*) dari model:

> **--- Teks Hasil Generasi TinyGPT ---**
> 
> Next.js adalah kerangka kerja frontend berbasis React yang secara fundamental mengubah arsitektur pengiriman aplikasi ke pengguna akhir. Inovasi penting penting yang dibawa oleh Next.js adalah kemampuannya satu pengembang di bawaan dari sehing dalam m komponen yang b tidak b aksa bisa menambahkan dari sk jika kita secara fustom. Pendekatan penentang pengiriman

**Catatan Analisis:** Paruh pertama kalimat menunjukkan model berhasil mempelajari dan menghafal tata bahasa dari corpus dengan sangat baik (*memorization*). Sementara itu, paruh akhir menunjukkan fenomena halusinasi karena model kehilangan pijakan konteks, yang mana adalah perilaku normal pada arsitektur Mini-GPT akibat keterbatasan dataset mini (~2.300 kata).