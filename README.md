# EduComic Pro

An AI-powered educational tool that transforms complex topics or YouTube lectures into age-appropriate, visually consistent comic strips using **FastAPI, React, Tailwind CSS, OpenAI Whisper, and Google Gemini**.

---

## Key Features

- **Multi-Source Input:** Generate comics directly from a topic prompt or a YouTube lecture URL.
- **Local Video Intelligence:** Downloads audio via `yt-dlp` + `ffmpeg`, transcribes locally with OpenAI **Whisper (`base`)**, and distills core educational concepts with **Gemini 3 Pro**.
- **Age Adaptation Engine:** Dynamically adjusts vocabulary, panel density, and art style across three target groups:
  - **Toddlers (2–5):** Simple words, bright flat vector art, 1–2 large panels/page.
  - **Kids (6–10):** Energetic cartoon style, fun facts, 3–4 panels/page.
  - **Teens (11+):** Manga/anime aesthetic, witty dialogue, 4–6 panels/page.
- **Iterative Visual Consistency:** Passes each previously generated page back into a stateful multimodal Gemini image session (`gemini-3-pro-image-preview`) to maintain character and style continuity across pages, then stitches panels vertically with Pillow for PNG export.
- **Studio UI:** Dark-mode React + Tailwind interface (`comic-frontend/`) with a real-time status console.

---

## Tech Stack

- **Backend:** FastAPI, Uvicorn, Python 3.10+, Google GenAI SDK (`gemini-3-pro-preview`, `gemini-3-pro-image-preview`), OpenAI Whisper, `yt-dlp`, FFmpeg, Pillow
- **Frontend:** React, Tailwind CSS, Lucide React

---

## Setup & Usage

### Prerequisites

- Python 3.10+
- Node.js & npm
- `ffmpeg` installed on PATH (`brew install ffmpeg` on macOS)

### 1. Backend Setup (Repository Root)

```bash
git clone https://github.com/vexter16/comic-strip-summarizer.git
cd comic-strip-summarizer

python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the repository root:

```env
GOOGLE_API_KEY=your_gemini_api_key
```

Start the FastAPI server (`http://localhost:8000`):

```bash
python server.py
```

### 2. Frontend Setup

In a second terminal:

```bash
cd comic-frontend
npm install
npm start
```

Open `http://localhost:3000`, pick **Topic** or **YouTube**, select an age group and page count (1–5), generate, and export the final comic strip as PNG.

---

## License

MIT License.
