# Personal AI Journalist

A personal AI-powered news briefing application that collects headlines
and community discussions for a selected topic, synthesizes the
collected content into a podcast-style script using a Groq-hosted
language model, and converts the script into downloadable audio.

The project combines a **Streamlit frontend** with a **FastAPI
backend**. Users can choose Google News, Reddit, or both as information
sources and listen to or download the generated MP3 briefing.

## Features

-   **Topic-based briefings:** Enter a topic to collect related news and
    discussions.
-   **Multiple source modes:** Choose `news`, `reddit`, or `both`.
-   **Google News RSS collection:** Retrieves recent article titles,
    links, and publication dates from Google News RSS feeds.
-   **Reddit discussion collection:** Fetches topic-related Reddit post
    titles, with a Google News discussion-search fallback when Reddit
    does not return results.
-   **LLM-powered synthesis:** Uses Groq's chat completion API to turn
    collected headlines into a continuous, professional English podcast
    script.
-   **Text-to-speech:** Converts the generated script into MP3 audio
    using gTTS.
-   **Audio playback:** Plays the generated audio directly in the
    Streamlit interface.
-   **Downloadable briefing:** Lets users download the generated MP3.
-   **REST API backend:** Exposes the generation workflow through
    FastAPI.
-   **Input schema:** Uses a Pydantic model for the request payload.

## Tech Stack

  -----------------------------------------------------------------------
  Technology                          Role
  ----------------------------------- -----------------------------------
  Python                              Application logic

  Streamlit                           Interactive user interface

  FastAPI                             Backend REST API

  Pydantic                            Request data model

  Requests                            HTTP requests to external sources
                                      and backend

  BeautifulSoup4                      Parsing Google News RSS/XML
                                      responses

  lxml                                XML parsing support

  Groq API                            LLM-based news-script generation

  LangChain Groq                      Groq model integration available in
                                      the utility module

  gTTS                                Text-to-speech audio generation

  python-dotenv                       Loading environment variables

  Pipenv                              Dependency and virtual-environment
                                      management
  -----------------------------------------------------------------------

## Application Workflow

``` mermaid
flowchart TD
    A([User selects a topic]) --> B[Streamlit frontend]
    B --> C[Select source: News, Reddit, or Both]
    C --> D[POST /generate-news-audio]
    D --> E{Selected source}
    E -- News --> F[Google News RSS]
    E -- Reddit --> G[Reddit search endpoint]
    E -- Both --> F
    E -- Both --> G
    F --> H[Collect headlines]
    G --> H
    H --> I[Prepare source-specific text]
    I --> J[Groq LLM generates podcast script]
    J --> K[gTTS converts script to MP3]
    K --> L[FastAPI returns audio/mpeg]
    L --> M[Streamlit audio player]
    M --> N([Download MP3])
```

## How It Works

1.  **Topic selection:** The user enters a topic in the Streamlit
    sidebar and chooses the source mode.
2.  **API request:** The frontend sends the topic list and selected
    source mode to the FastAPI endpoint.
3.  **News collection:** For `news` or `both`, the backend creates
    Google News RSS search URLs and extracts up to five article
    headlines per topic.
4.  **Reddit collection:** For `reddit` or `both`, the backend requests
    Reddit search results and collects post titles. If Reddit does not
    provide results, the scraper attempts a Google News RSS search for
    discussion/community content.
5.  **Source formatting:** The backend prepares the collected headlines
    according to the selected source mode.
6.  **AI script generation:** The Groq API receives the collected
    content and a prompt that asks for a continuous, professional
    English podcast-style summary.
7.  **Audio generation:** gTTS converts the generated script into an MP3
    file.
8.  **Audio response:** FastAPI returns the generated file, and
    Streamlit displays an audio player and a download button.

## Project Structure

``` text
Personal-AI-journalist/
│
├── backend.py
│   └── FastAPI application and /generate-news-audio endpoint
│
├── frontend.py
│   └── Streamlit UI, source selection, API request, playback and download
│
├── models.py
│   └── Pydantic NewsRequest schema
│
├── news_scraper.py
│   └── Google News RSS and Reddit data collection
│
├── utils.py
│   └── Groq-based script generation and text-to-speech utilities
│
├── check_models.py
│   └── Model/API checking utility
│
├── Pipfile
├── Pipfile.lock
│
└── news_podcast.mp3
    └── MP3 audio file currently present in the repository
```

## Getting Started

### Prerequisites

-   Python 3.13 (the `Pipfile` specifies Python 3.13).
-   pip or Pipenv.
-   A Groq API key.
-   Internet access for Google News, Reddit, Groq, and gTTS requests.

### 1. Clone the repository

``` bash
git clone https://github.com/Pankhurigupta07/Personal-AI-journalist.git
cd Personal-AI-journalist
```

### 2. Create and activate a virtual environment

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

The repository includes a `Pipfile` and `Pipfile.lock`. The current
`Pipfile` lists Streamlit, FastAPI, BeautifulSoup4, and lxml, while the
application source also imports additional packages. Install the runtime
dependencies explicitly:

``` bash
pip install streamlit fastapi uvicorn requests beautifulsoup4 lxml groq langchain-groq langchain-core gTTS python-dotenv
```

If you prefer Pipenv, install Pipenv first and review the lockfile and
declared packages before syncing the environment:

``` bash
pip install pipenv
pipenv install
```

If imports fail because a runtime package is not declared in the
Pipfile, add that package to the Pipfile and regenerate the lockfile.

### 4. Configure the Groq API key

Create a `.env` file in the project root:

``` env
GROQ_API_KEY=your_groq_api_key
```

The Groq key is read by the script-generation utility. Keep this file
private and do not commit API credentials to GitHub.

### 5. Start the FastAPI backend

Open a terminal in the project directory and run:

``` bash
uvicorn backend:app --reload --host 127.0.0.1 --port 8000
```

The backend will be available at:

-   API base URL: `http://127.0.0.1:8000`
-   Interactive API documentation: `http://127.0.0.1:8000/docs`
-   Alternative API documentation: `http://127.0.0.1:8000/redoc`

### 6. Start the Streamlit frontend

Open a second terminal in the same project directory, activate the same
virtual environment, and run:

``` bash
streamlit run frontend.py
```

The Streamlit application will open in your browser. The frontend
currently sends requests to `http://localhost:8000`, so keep the backend
running locally on port 8000.

## API Reference

### Generate News Audio

**Endpoint**

``` http
POST /generate-news-audio
```

**Request body**

``` json
{
  "topics": ["Artificial Intelligence"],
  "source_type": "both"
}
```

**Supported `source_type` values**

  Value      Behaviour
  ---------- -----------------------------------
  `news`     Collects Google News headlines
  `reddit`   Collects Reddit discussion titles
  `both`     Collects from both sources

The `NewsRequest` schema defines `topics` as an optional list of strings
and defaults `source_type` to `news`.

**Response**

On success, the endpoint returns an MP3 file with the media type
`audio/mpeg` and the download filename `news_podcast.mp3`.

Example cURL request:

``` bash
curl -X POST "http://127.0.0.1:8000/generate-news-audio" \
  -H "Content-Type: application/json" \
  -d '{"topics":["Artificial Intelligence"],"source_type":"both"}' \
  --output news-summary.mp3
```

## User Interface

The Streamlit interface provides:

-   A source selector for News, Reddit, or Both.
-   Topic entry and selected-topic management.
-   A button to generate the audio briefing.
-   An audio player for the generated MP3.
-   A download button to save the audio locally.
-   Error messages for backend connection and API failures.

**Current UI note:** The topic-entry control currently disables the Add
button once one topic has been added. Although the state/display code
contains support for listing multiple topics, the current interface
effectively limits topic entry to one at a time.

## Important Implementation Notes

-   Google News collection uses RSS search URLs configured for
    English-language India results (`hl=en-IN`, `gl=IN`, `ceid=IN:en`).
-   The active backend imports the scraper functions from
    `news_scraper.py`.
-   The Groq script-generation and gTTS functions are imported from
    `utils.py`.
-   The script-generation prompt requests a professional English
    monologue designed for text-to-speech playback.
-   The current frontend uses a hard-coded local backend URL
    (`http://localhost:8000`).

## Limitations and Future Improvements

The following are useful next steps for making the project more robust:

-   Add a `requirements.txt` or complete the Pipfile with every package
    imported by the application.
-   Move the backend URL into environment-based configuration so the
    frontend can target local or deployed APIs.
-   Add request timeouts and more explicit error handling to the
    frontend's API call.
-   Validate `source_type` with a Pydantic enum or literal values.
-   Add input validation for empty topics and maximum topic count.
-   Preserve and display source URLs and publication timestamps in the
    final briefing so users can inspect original reporting.
-   Use official APIs or documented feeds where possible, and review the
    terms of service of external data sources.
-   Add tests for scraping, source selection, Groq response handling,
    audio generation, and API responses.
-   Add temporary-file cleanup and unique output filenames for
    concurrent requests.
-   Avoid returning raw internal exception details to API clients in
    production.
-   Add deployment instructions and production server configuration.

## Security

-   Store `GROQ_API_KEY` in `.env` or a secure deployment secret store.
-   Never commit `.env`, API keys, or access tokens.
-   Do not expose secrets in logs, screenshots, or public documentation.
-   Treat scraped headlines and generated summaries as unverified
    information; check original sources before relying on or sharing
    important claims.

## Author

**Pankhuri Gupta**

-   GitHub: [@Pankhurigupta07](https://github.com/Pankhurigupta07)
-   Repository:
    [Personal-AI-journalist](https://github.com/Pankhurigupta07/Personal-AI-journalist)

------------------------------------------------------------------------

If you find this project useful, consider giving the repository a ⭐.
