# ResearchMind

A multi-agent AI research pipeline built with **LangChain**, **OpenAI (`gpt-4o-mini`)**, **Tavily Search**, and **Streamlit**. Enter any topic and four sequential agents/chains search the web, scrape a top source, write a structured report, and critique the final output.

## Architecture

```mermaid
flowchart LR
    U["User (Topic)"] --> UI["Entry Point<br/>app.py (Streamlit) / pipeline.py (CLI)"]

    subgraph Pipeline["4-Stage Sequential Pipeline (agents.py)"]
        direction TB
        S["1. Search Agent<br/>gpt-4o-mini"]
        R["2. Reader Agent<br/>gpt-4o-mini"]
        W["3. Writer Chain<br/>Prompt → LLM → Parser"]
        C["4. Critic Chain<br/>Prompt → LLM → Parser"]
    end

    subgraph Tools["External Tools (tools.py)"]
        T["web_search<br/>Tavily API (top 5)"]
        B["scrape_url<br/>requests + BeautifulSoup"]
    end

    UI --> S
    S <--> T
    S -->|"Search results"| R
    R <--> B
    S -->|"Search results"| W
    R -->|"Scraped content"| W
    W -->|"Draft report"| C
    W --> O["Final Report (.md)"]
    C --> F["Score & Critique"]
```

## How It Works

1. **Search Agent (`build_search_agent`)**: Uses `web_search` (Tavily API) to find up to 5 relevant sources with titles, URLs, and snippets.
2. **Reader Agent (`build_reader_agent`)**: Takes the search results (first 800 characters), picks the most relevant URL, and scrapes deeper page text using `scrape_url` (capped at 3,000 characters).
3. **Writer Chain (`writer_chain`)**: Combines the search results and scraped content to generate a structured Markdown report (Introduction, Key Findings, Conclusion, Sources).
4. **Critic Chain (`critic_chain`)**: Reviews the draft report and returns a score (`X/10`), strengths, areas to improve, and a one-line verdict.

## Project Structure

```text
ResearchMind/
├── app.py              # Streamlit web interface & report download
├── pipeline.py         # CLI entry point (run_research_pipeline)
├── agents.py           # LLM setup, Search/Reader agents, Writer/Critic chains
├── tools.py            # Tavily web_search and BeautifulSoup scrape_url tools
├── requirements.txt    # Python dependencies
├── .env.example        # Required API key template
└── .gitignore          # Excludes .env from git
```

## Setup & Usage

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   pip install streamlit
   ```
   *(Streamlit is required to run `app.py`.)*

2. **Configure environment variables:**
   Copy `.env.example` to `.env` and add your keys:
   ```env
   TAVILY_API_KEY=your_tavily_api_key
   OPENAI_API_KEY=your_openai_api_key
   ```

3. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

4. **Or run via CLI:**
   ```bash
   python pipeline.py
   ```
