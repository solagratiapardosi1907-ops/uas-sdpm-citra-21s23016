# Analisis Sentimen Ulasan Produk Berbahasa Indonesia (PRDECT-ID)

Proyek UAS Sains Data dan Pembelajaran Mesin, jalur Digital/Jasa.
Citra Pardosi (21S23016), Manajemen Rekayasa, Institut Teknologi Del.

## Tujuan
Mengklasifikasikan ulasan produk menjadi **Negative** atau **Positive** untuk membantu
memprioritaskan ulasan yang perlu diperiksa petugas layanan pelanggan.

## Hasil pada data uji (732 ulasan)
| Metrik | Nilai |
|---|---|
| Accuracy | 95,77% |
| Macro F1 | 95,76% |
| Recall Negative | 95,28% |
| Precision Negative | 96,54% |
| ROC-AUC | 98,87% |

Model final: TF-IDF (unigram dan bigram) + MLP (128, 64), threshold 0,30.

## Struktur folder
| Folder | Isi |
|---|---|
| `notebook/` | Notebook Google Colab |
| `src/` | Kode Python (`pipeline_lengkap.py`, `predict.py`) |
| `models/` | Artefak model |
| `dashboard/` | Dashboard HTML (unduh lalu buka di browser) |
| `docs/` | Dokumentasi teknis dan laporan |

## Menjalankan
1. Unggah notebook di `notebook/` ke Google Colab.
2. Siapkan `PRDECT-ID Dataset.csv`, lalu jalankan cell secara berurutan dan unggah file saat diminta.
3. Untuk mencoba model: `pip install -r requirements.txt`, lalu
   `python src/predict.py "barang rusak, kecewa"`.

## Data
Dataset PRDECT-ID tidak disertakan dalam repository ini. Unduh dari sumber aslinya.

- Sumber: [https://data.mendeley.com/datasets/574v66hf2v/1]
