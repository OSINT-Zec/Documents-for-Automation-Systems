# **Modern Tools & Technology Stack (General)**

*A categorized list of no-code platforms, Python libraries, APIs, OSINT tools, and applications for automation, pipelines, research, and system operations.*

---

# 🟩 **1. No-Code / Low-Code Tools**

Tools for building front-end UIs, dashboards, mobile apps, and simple services without writing code.

### **1.1 UI / Web App Builders**

| Tool                     | Purpose                                                           |
| ------------------------ | ----------------------------------------------------------------- |
| **Bubble**               | Full web applications without code; good for internal dashboards. |
| **FlutterFlow**          | Mobile app builder generating Flutter-based APKs.                 |
| **Webflow**              | Responsive websites without HTML/CSS.                             |
| **ReTool**               | Internal tools & admin dashboards linked to APIs/DB.              |
| **Airtable**             | Spreadsheet + database with built-in automations.                 |
| **Notion + Automations** | Content management + light automation.                            |

### **1.2 Automation Builders**

| Tool         | Purpose                                                      |
| ------------ | ------------------------------------------------------------ |
| **Zapier**   | Multi-app automation workflows without code.                 |
| **Make.com** | Complex automation pipelines (better than Zapier for OSINT). |
| **IFTTT**    | Simple event-based automations.                              |
| **n8n**      | Self-hosted automation flows for sensitive OSINT tasks.      |

---

# 🟦 **2. Python Libraries (Core Stack)**

Libraries for scraping, automation, NLP, ETL, OSINT pipelines, and backend operations.

### **2.1 Web Scraping**

| Library           | Purpose                                         |
| ----------------- | ----------------------------------------------- |
| **Requests**      | Basic HTTP requests for APIs/sites.             |
| **BeautifulSoup** | Parsing HTML for structured extraction.         |
| **Selenium**      | Automation for dynamic pages.                   |
| **Playwright**    | Modern browser automation faster than Selenium. |
| **Scrapy**        | Large-scale scraping framework.                 |
| **trafilatura**   | Clean text extraction from articles/pages.      |

### **2.2 Automation / Scheduling**

| Library         | Purpose                              |
| --------------- | ------------------------------------ |
| **schedule**    | Simple task scheduling in Python.    |
| **APScheduler** | Advanced CRON-like scheduling.       |
| **subprocess**  | Running system commands from Python. |

### **2.3 Data Processing**

| Library    | Purpose                                       |
| ---------- | --------------------------------------------- |
| **Pandas** | Tabular data manipulation.                    |
| **Polars** | Faster alternative to Pandas (Rust backend).  |
| **numpy**  | Numerical operations.                         |
| **DuckDB** | In-memory SQL engine for analytics pipelines. |

### **2.4 Databases**

| Library                | Purpose                                  |
| ---------------------- | ---------------------------------------- |
| **SQLAlchemy**         | Python ORM for SQL DBs.                  |
| **psycopg2 / asyncpg** | PostgreSQL connectors.                   |
| **tinydb**             | Simple JSON DB for lightweight projects. |

### **2.5 NLP / Language Tools**

| Library                   | Purpose                                     |
| ------------------------- | ------------------------------------------- |
| **spaCy**                 | Industrial NLP processing.                  |
| **transformers**          | HuggingFace models (summaries, embeddings). |
| **sentence-transformers** | Embedding generation for similarity search. |

### **2.6 OSINT / Geospatial**

| Library        | Purpose                              |
| -------------- | ------------------------------------ |
| **geopy**      | Geocoding and coordinate operations. |
| **folium**     | Building map visualizations.         |
| **shapely**    | GIS geometric operations.            |
| **mapbox SDK** | Maps + routing automation.           |

### **2.7 DevOps / Infrastructure**

| Library                   | Purpose                                      |
| ------------------------- | -------------------------------------------- |
| **paramiko**              | SSH automation.                              |
| **docker SDK for Python** | Managing Docker containers programmatically. |
| **fastapi**               | Lightweight backend for APIs.                |

---

# 🟥 **3. APIs to Use**

High-value APIs for translation, scraping, OSINT, geolocation, and automation.

### **3.1 Translation**

| API                        | Purpose                                     |
| -------------------------- | ------------------------------------------- |
| **OpenAI API**             | Multi-language translation & summarization. |
| **DeepL API**              | High-accuracy EU-language translation.      |
| **Yandex Translate API**   | Russian-focused translation routes.         |
| **Google Cloud Translate** | General-purpose translation + detection.    |

### **3.2 Search / Data Extraction**

| API                   | Purpose                                 |
| --------------------- | --------------------------------------- |
| **SerpAPI**           | Google/Bing/Yandex search scraping API. |
| **Google Places API** | Location and POI search.                |
| **Nominatim (OSM)**   | Free geolocation and reverse geocoding. |

### **3.3 Telegram / Social APIs**

| API                   | Purpose                                       |
| --------------------- | --------------------------------------------- |
| **Telegram Bot API**  | Bots, alerts, digest messages.                |
| **Telethon**          | Full Telegram client for scraping/monitoring. |
| **Twitter API v2**    | Live event monitoring (if available).         |
| **Reddit API (PRAW)** | Subreddit monitoring + dumps.                 |

---

# 🟧 **4. OSINT Tools**

Essential for geospatial OSINT, public data, threat monitoring, and analysis.

### **4.1 Geospatial / Visual OSINT**

| Tool                 | Purpose                                         |
| -------------------- | ----------------------------------------------- |
| **Mapillary**        | Street-level imagery for risk mapping.          |
| **Google Earth Pro** | High-resolution satellite OSINT.                |
| **OpenStreetMap**    | Open geospatial data for neighborhood analysis. |
| **GeoJSON.io**       | Quick map visualization + annotation.           |

### **4.2 Threat / Crisis Monitoring**

| Tool                    | Purpose                                  |
| ----------------------- | ---------------------------------------- |
| **Bellingcat Toolkits** | OSINT collection and verification tools. |
| **CrisisTracker**       | Conflict and migration OSINT.            |
| **LiveUAmap**           | Real-time conflict mapping.              |

### **4.3 Social Media OSINT**

| Tool                             | Purpose                                       |
| -------------------------------- | --------------------------------------------- |
| **Hoaxy**                        | Tracking misinformation spread.               |
| **Snscrape**                     | Scraping Twitter/Reddit/Telegram without API. |
| **Archive.ph / Wayback Machine** | Archiving disappearing content.               |

---

# 🟪 **5. Applications (Desktop & Mobile)**

### **5.1 Development & Infrastructure**

| App                | Purpose                        |
| ------------------ | ------------------------------ |
| **VS Code**        | Main Python editor.            |
| **Termius**        | SSH client for servers.        |
| **Docker Desktop** | Container orchestration.       |
| **Postman**        | API testing and documentation. |
| **Insomnia**       | API client alternative.        |
| **Obsidian**       | Local knowledge management.    |

### **5.2 OSINT / Map / Fieldwork**

| App                | Purpose                                 |
| ------------------ | --------------------------------------- |
| **OsmAnd+**        | Offline maps + OSM data.                |
| **Pocket Maps**    | Offline navigation in low-signal areas. |
| **Locus Map**      | Field OSINT mapping.                    |
| **StreetComplete** | OSM-based data correction tasks.        |

### **5.3 Automation**

| App                  | Purpose                          |
| -------------------- | -------------------------------- |
| **Tasker (Android)** | Device-level automation.         |
| **Shortcuts (iOS)**  | Local automation on iPhone/iPad. |

---

# 🟩 **6. Backend / DevOps Infrastructure**

Minimal needed stack for a solo operator.

| Tool               | Purpose                                    |
| ------------------ | ------------------------------------------ |
| **Ubuntu Server**  | Main OS for home servers.                  |
| **Nginx**          | Reverse proxy and SSL management.          |
| **Certbot**        | Automatic HTTPS certificate renewal.       |
| **Cron**           | Scheduled tasks.                           |
| **Docker Compose** | Multi-container stack orchestration.       |
| **GitHub Actions** | CI/CD for pipelines and documentation.     |
| **Tailscale**      | Zero-trust VPN for accessing home servers. |

---

# 🟦 **7. AI Assistants & Model-Based Tools**

| Tool                  | Purpose                                                 |
| --------------------- | ------------------------------------------------------- |
| **ChatGPT / OpenAI**  | Code generation, debugging, summarization, translation. |
| **Copilot Workspace** | Repo-level analysis and refactoring.                    |
| **Perplexity API**    | High-quality retrieval and search.                      |

---

# 🟫 **8. Optional Enhancements**

| Tool              | Purpose                             |
| ----------------- | ----------------------------------- |
| **LangChain**     | Agent-based automation with Python. |
| **RAG pipelines** | Local embedding search + summaries. |
| **Pinecone**      | Vector database for OSINT search.   |
| **Weaviate**      | Local/vector search.                |

