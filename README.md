# AI Video Analysis Tool: Multilingual Transcription, Summarization and RAG Chat

A generative AI application that turns any video or meeting recording into structured knowledge. Paste a YouTube link or upload an audio or video file, and the app transcribes it, summarizes it, pulls out action items, key decisions, and open questions, and then lets you **chat with the video** to ask your own questions using Retrieval-Augmented Generation (RAG).

---

## Table of Contents

- [Highlights](#highlights)
- [What You Get](#what-you-get)
- [How It Works](#how-it-works)
- [RAG Pipeline](#rag-pipeline)
- [Multilingual Support](#multilingual-support)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Usage](#usage)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Highlights

- Works with **YouTube links** and **uploaded audio or video files**
- **Multilingual transcription:** OpenAI Whisper for English, Sarvam AI for Hindi and Hinglish meetings
- Structured extraction of **summaries, action items, key decisions, and open questions**
- **RAG-based chat** that answers questions using only the content of the video, with Qdrant for semantic retrieval
- Modular **LangChain LCEL** pipeline powered by Mistral AI
- **Streamlit** interface with session-isolated state, so multiple users do not see each other's data
- One-click **PDF and TXT report export**

---

## What You Get

| Output | Description |
|---|---|
| **Transcript** | Full text of everything said in the video |
| **Summary** | A concise overview of the video or meeting |
| **Action items** | Tasks and follow-ups mentioned |
| **Key decisions** | Decisions that were made |
| **Open questions** | Topics left unresolved |
| **Chat with the video** | Ask any question and get an answer grounded in the transcript |
| **Report export** | Download everything as PDF or TXT |

---

## How It Works

```mermaid
flowchart TD
    IN[YouTube URL or uploaded file] --> EX[Extract audio]
    EX --> LANG{Language}
    LANG -->|English| WH[OpenAI Whisper]
    LANG -->|Hindi or Hinglish| SA[Sarvam AI]
    WH --> TR[Transcript]
    SA --> TR

    TR --> CH[LangChain LCEL pipeline<br/>Mistral AI]
    CH --> OUT[Summary, action items,<br/>key decisions, open questions]

    TR --> SPLIT[Split into chunks]
    SPLIT --> EMB[Create embeddings]
    EMB --> QD[(Qdrant<br/>vector database)]

    OUT --> UI[Streamlit interface]
    QD --> UI
    UI --> EXP[PDF or TXT report]
```

1. **Input:** the user provides a video link or file
2. **Audio extraction:** the audio track is pulled from the video
3. **Transcription:** Whisper handles English, and Sarvam AI handles Hindi and Hinglish
4. **Analysis:** a LangChain LCEL pipeline with Mistral AI generates the structured outputs
5. **Indexing:** the transcript is chunked, embedded, and stored in Qdrant
6. **Chat:** questions are answered by retrieving relevant chunks and passing them to the LLM
7. **Export:** results can be downloaded as a report

---

## RAG Pipeline

The chat feature uses RAG so answers come from the video itself instead of the model's general knowledge.

```mermaid
flowchart LR
    T[Transcript] --> C[Chunking]
    C --> E[Embeddings]
    E --> Q[(Qdrant)]

    U[User question] --> QE[Embed question]
    QE --> Q
    Q --> R[Top matching chunks]
    R --> L[Mistral AI]
    L --> A[Grounded answer]
```

- **Indexing:** the transcript is split into chunks and converted into vector embeddings stored in Qdrant
- **Retrieval:** a user question is embedded, and Qdrant returns the most semantically similar chunks
- **Generation:** the LLM answers using those chunks as context, which keeps responses accurate and reduces made-up answers

---

## Multilingual Support

Meetings in India often mix languages, so transcription is split by language.

| Language | Speech-to-text |
|---|---|
| English | OpenAI Whisper |
| Hindi | Sarvam AI |
| Hinglish (Hindi and English mixed) | Sarvam AI |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Language | Python |
| Speech-to-text | OpenAI Whisper, Sarvam AI |
| LLM | Mistral AI |
| Orchestration | LangChain (LCEL) |
| Retrieval | RAG, Qdrant, HuggingFace embeddings |
| Interface | Streamlit |
| Export | PDF and TXT generation |

---

## Project Structure

```
video-analysis-tool/
  app.py                  Streamlit entry point
  transcription/          Whisper and Sarvam AI integration
  chains/                 LangChain LCEL pipelines (summary, extraction)
  rag/                    Chunking, embeddings, Qdrant retrieval
  utils/                  Audio extraction, report export
  requirements.txt
  README.md
```

Update this tree to match your actual folders.

---

## Getting Started

### Prerequisites
- Python 3.10 or later
- FFmpeg installed (needed by Whisper for audio processing)
- A running Qdrant instance (local Docker or Qdrant Cloud)
- API keys for Mistral AI and Sarvam AI

### 1. Clone the repository

```bash
git clone https://github.com/Roshani-Rai/video-analysis-tool.git
cd video-analysis-tool
```

### 2. Create a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac or Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start Qdrant (local option)

```bash
docker run -p 6333:6333 qdrant/qdrant
```

### 5. Run the app

```bash
streamlit run app.py
```

Open the local URL shown in the terminal, usually `http://localhost:8501`.

---

## Environment Variables

Create a `.env` file in the project root. Rename the keys to match your code.

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=your_qdrant_api_key_if_using_cloud
```

---

## Usage

1. Open the app in your browser
2. Paste a YouTube URL or upload an audio or video file
3. Choose the language of the recording
4. Wait for transcription and analysis to finish
5. Read the summary, action items, key decisions, and open questions
6. Use the chat box to ask questions about the video
7. Download the full report as PDF or TXT

---

## Future Improvements

- Speaker identification
- Timestamped answers that link back to the exact moment in the video
- Support for more Indian languages
- Saving past analyses per user

---

## Author
**Roshani Rai**
email : **roshaniray2626@gmail.com**

**Roshani Rai**
[LinkedIn](https://www.linkedin.com/in/roshani-rai-3a42b6332) | [GitHub](https://github.com/Roshani-Rai)
