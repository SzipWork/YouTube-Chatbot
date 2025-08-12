# YouTube-Chatbot
YouTube Chatbot using Google Generative AI &amp; FAISS

## Overview
This project builds an intelligent chatbot that can answer questions about a specific YouTube video by analyzing its transcript.
It uses:

- YouTube Transcript API to fetch subtitles

- LangChain for text processing

- Google Generative AI (Gemini) for embeddings & natural language answers

- FAISS for efficient similarity search


## Features
- Fetches English transcripts from any YouTube video.

- Splits transcripts into manageable chunks for processing.

- Generates semantic embeddings for transcript chunks.

- Stores and retrieves transcript data using FAISS vector database.

- Answers user questions only from the video’s transcript context.


## Installation
Make sure you have Python 3.8+ installed.
Install dependencies:

```pip install youtube-transcript-api langchain-community faiss-cpu tiktoken python-dotenv langchain-google-genai```


## API Key Setup
This project uses **Google Generative AI.**

Set your API key as an environment variable:
```export GOOGLE_API_KEY="YOUR_GOOGLE_API_KEY"```

Or directly in the code

```import os```

```os.environ["GOOGLE_API_KEY"] = "YOUR_GOOGLE_API_KEY"```

## How It Works
1. Transcript Fetching – Retrieves the transcript for a YouTube video by its ID.

2. Text Splitting – Breaks large transcripts into smaller chunks for embedding.

3. Embedding & Storage – Creates embeddings with GoogleGenerativeAIEmbeddings and stores them in FAISS.

4. Retrieval – Finds the most relevant transcript segments for a user’s question.

5. Answer Generation – Passes retrieved context to Gemini LLM to produce concise, context-aware answers.

## Dependencies
- ```youtube-transcript-api```

- ```langchain```

- ```langchain-google-genai```

- ```faiss-cpu```

- ```tiktoken```

- ```python-dotenv```

## Notes
- Works only for videos with available transcripts in the specified language.

- Ensure you have sufficient API quota for Google Generative AI.

- For large transcripts, FAISS helps speed up retrieval significantly.
