# 🎧 Whisper Transcription – Google Colab Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/WashingtonKE/Whisper_Transcription_Colab/blob/main/Whisper_Transcription_Colab.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Powered by Whisper](https://img.shields.io/badge/AI-Whisper-orange.svg)](https://github.com/openai/whisper)

This repository contains a ready-to-run **Google Colab notebook** for audio transcription using [OpenAI Whisper](https://github.com/openai/whisper).  
It allows users to upload audio files (`.aac`, `.mp3`, `.wav`, `.m4a`, etc.) and automatically generate transcripts and subtitles (`.txt` and `.srt`).

---

## 🚀 Features
- Run directly in **Google Colab**
- Supports multiple Whisper models (`tiny`, `base`, `small`, `medium`, `large`)
- Transcribes audio into text and optionally generates **SRT subtitles**
- Auto-download of transcription results
- Optional language detection or manual language setting

---

## ⚙️ Usage in Google Colab
1. Open the notebook in **Google Colab**:
   ```bash
   https://colab.research.google.com/github/WashingtonKE/Whisper_Transcription_Colab/blob/main/Whisper_Transcription_Colab.ipynb
   ```
2. Run all cells in order.
3. Upload your audio file when prompted.
4. View and download your transcript (`transcript.txt`) and subtitles (`transcript.srt`).

---

## 💻 Usage Example (Run Locally)
If you prefer running Whisper locally instead of Colab:

1. Clone the repository:
   ```bash
   git clone https://github.com/WashingtonKE/Whisper_Transcription_Colab.git
   cd Whisper_Transcription_Colab
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run a simple Python script:
   ```python
   import whisper

   model = whisper.load_model("base")
   result = model.transcribe("your_audio_file.mp3")
   print(result["text"])
   ```

4. Your transcript will be printed in the terminal or can be saved to a `.txt` file.

---

## 🗂️ Project Structure
```
Whisper_Transcription_Colab/
│
├── Whisper_Transcription_Colab.ipynb    # Main Colab notebook
├── README.md                            # Project documentation
├── LICENSE                              # MIT License (Washington Ochieng’ Anyango)
├── requirements.txt                     # Python dependencies
└── .gitignore                           # Files and folders to ignore in Git
```

**Optional Output Files (after running the notebook):**
```
├── transcript.txt     # Text transcript of your audio
└── transcript.srt     # Subtitle file (optional)
```

---

## 📦 Requirements
- `openai-whisper`
- `torch`
- `ffmpeg-python`
- `numpy`
- `tqdm`

To install all dependencies:
```bash
pip install -r requirements.txt
```

---

## 📄 License
This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 🤝 Contributing
Pull requests are welcome!  
If you find bugs or have ideas for improvement, please open an issue.

---

## 🧩 Acknowledgments
- [OpenAI Whisper](https://github.com/openai/whisper)
- [Google Colab](https://colab.research.google.com/)
