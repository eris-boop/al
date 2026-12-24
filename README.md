# AI Language Experiments

Kumpulan eksperimen Python untuk chatbot, pencarian web, dan alur pengenalan serta penerjemahan suara.

## Arsitektur

Eksperimen berdiri sendiri dan memakai pustaka sesuai fungsinya.

```mermaid
flowchart TD
  T[Text input] --> N[NLTK experiment]
  Q[Search query] --> S[Search chatbot]
  S --> W[Web search and parsing]
  V[Microphone] --> R[Speech recognition]
  R --> M[Translation model]
  M --> A[Audio output]
```

## Struktur

| File | Tujuan |
| --- | --- |
| `AL/ChatBot/CB_v1.py` | Eksperimen pemrosesan teks dengan NLTK |
| `AL/ChatBot/CB_v2.py` | Pencarian web dan pemrosesan halaman |
| `AL/Voice/voice_v1.py` | Pengenalan suara, penerjemahan, dan keluaran audio |

## Persiapan

Buat virtual environment Python dan pasang dependensi sesuai eksperimen. Contoh untuk pemrosesan teks

```sh
python -m venv .venv
```

Aktifkan environment sesuai sistem operasi, lalu pasang pustaka yang diimpor skrip. Eksperimen menggunakan antara lain `requests`, `nltk`, `beautifulsoup4`, dan `transformers`. Eksperimen suara juga memerlukan `SpeechRecognition`, `gTTS`, `pygame`, backend audio, dan akses mikrofon.

```sh
python AL/Voice/voice_v1.py
```

Model dan layanan pengenalan suara dapat memerlukan koneksi jaringan. Tinjau kebijakan layanan sebelum mengirim audio atau teks.

## Keamanan

Skrip pencarian memerlukan konfigurasi API dan search engine. Jangan commit kredensial. Beberapa skrip merupakan eksperimen awal dan memerlukan penyesuaian sebelum dijalankan.

## Lisensi

Lihat [LICENSE](LICENSE) untuk ketentuan Apache 2.0.
