
# ResearchGraph

SXAQJ2

# ResearchGraph
### Follow the Ideas. Discover the Connections. Explore the Research.

<p align="center">
  <strong>An interactive, graph-powered scholarly discovery platform that transforms academic literature into a connected, explorable research landscape.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Graph_Analytics-NetworkX-3776AB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data-OpenAlex-6C63FF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Visualization-Cytoscape.js-E8B931?style=for-the-badge" />
</p>

---

## The Idea Behind ResearchGraph

**Research is connected. The tools we use to explore it often aren't.**

Finding academic papers is relatively easy. Understanding how those papers influence one another, which researchers collaborate, how institutions connect, and how ideas evolve across a field is considerably harder.

Traditional academic search interfaces primarily return ranked lists of documents. They rarely provide an integrated way to explore the underlying structure of scholarly knowledge.

**ResearchGraph approaches research discovery as a graph problem.**

It transforms real scholarly records into an interactive network of papers, authors, institutions, and topics. By combining academic metadata, graph theory, network analysis, and interactive visualization, it helps users move beyond searching for papers to exploring the relationships behind them.

> Don't just find a paper. Discover the network of ideas surrounding it.

---

## Why ResearchGraph?

| Traditional Paper Discovery | ResearchGraph |
|---|---|
| Displays papers as search results | Represents research as an interconnected graph |
| Focuses on individual publications | Explores relationships between scholarly entities |
| Requires manually tracing citations | Visualizes citation connections |
| Provides limited network-level insight | Applies graph algorithms and network measures |
| Treats research as a list | Treats research as a connected landscape |

ResearchGraph brings these capabilities together in one research workspace.

---

## Platform Features

### 1. Discover Scholarly Literature

Search for a research topic, question, or paper title and retrieve actual scholarly records from OpenAlex.

- Search real academic works.
- Browse retrieved publications.
- Filter results by publication year and open-access availability.
- Sort and explore retrieved records.
- Expand the collection through pagination.
- Add selected papers to the research graph.

### 2. Explore the Research Graph

Turn a collection of academic records into an interactive heterogeneous network.

ResearchGraph represents four major entity types:

- **Papers:** Academic publications.
- **Authors:** Researchers associated with publications.
- **Institutions:** Research organizations and affiliations.
- **Topics:** Subjects and concepts assigned to scholarly works.

Different relationships connect these entities, including citations, authorship, affiliations, and topic associations.

**Explore different graph perspectives:**

| Graph Mode | What It Reveals |
|---|---|
| Landscape | The broader relationship network of papers, people, institutions, and topics |
| Citation | Directed citation relationships between papers |
| Author Collaboration | Researchers connected through shared publications |
| Topic Network | Topics connected through co-occurrence in publications |

**Choose how deeply to explore:**

- **Core Only:** Explore the initial collection of retrieved papers.
- **Core + Related:** Expand the graph with selected references and related works.
- **Explore Full Network:** Further expand the network with a bounded set of citing works.

The graph is deliberately bounded to keep retrieval and visualization manageable. It represents retrieved scholarly records, not the entirety of global academic literature.

### 3. Analyse Research Networks

ResearchGraph applies graph-theoretic algorithms to uncover structural patterns in the retrieved network.

| Algorithm / Measure | Purpose |
|---|---|
| PageRank | Estimates structural importance within the directed citation network |
| Degree Centrality | Measures how connected an entity is |
| Betweenness Centrality | Identifies nodes that act as bridges along shortest paths |
| Greedy Modularity Community Detection | Identifies densely connected groups |
| Shortest Path | Finds a citation path between selected papers |
| Graph Density | Measures the connectivity of the current graph |

These measures help users investigate network structure rather than relying exclusively on publication counts.

**Important:** Network centrality describes structural position in the retrieved graph. It does not independently establish the scientific quality, correctness, or impact of a publication.

### 4. Study Individual Papers

Open a dedicated paper study view containing:

- Paper title and abstract.
- Author information.
- Publication date and source.
- DOI and OpenAlex identifier.
- Research topics.
- Open-access information.
- Available full-text and publisher links.
- BibTeX export.

Move from the overall research landscape into the details of an individual publication without losing the broader discovery context.

### 5. Build a Personal Research Library

Keep useful research organized in one workspace.

- Bookmark papers for later reading.
- Maintain paper notes.
- Track reading status.
- Revisit saved publications.
- Export references in BibTeX format.

### 6. Investigate Research Connections

ResearchGraph also provides a research-signals exploration interface for investigating structural connections between selected research areas.

It uses retrieved network relationships to help users explore possible connections. These structural connections are starting points for investigation, not automatic proof of scientific novelty or research gaps.

---

## Graph Theory at the Heart of ResearchGraph

Graph theory is not simply used to draw the network. It provides the mathematical foundation for representing and analysing scholarly relationships.

### 1. Mathematical Representation

The network is represented as:

\[
G=(V,E)
\]

Where:

- \(V\) is the set of vertices.
- \(E\) is the set of edges.

ResearchGraph uses a heterogeneous, attributed graph with multiple vertex types and relationship types.

A paper, an author, an institution, and a topic can all be represented as vertices, while their scholarly relationships become edges.

### 2. Directed Citation Networks

Citation relationships have a meaningful direction.

\[
P_A \rightarrow P_B
\]

This means Paper A cites Paper B.

Preserving this direction allows the system to construct a directed citation graph and perform citation-based network analysis.

### 3. Centrality Analysis

**Degree Centrality**

\[
C_D(v)=\frac{\deg(v)}{n-1}
\]

Measures the relative number of direct connections of a vertex in a simple undirected graph.

**Betweenness Centrality**

\[
C_B(v)=
\sum_{s\neq v\neq t}
\frac{\sigma_{st}(v)}{\sigma_{st}}
\]

Measures how frequently a vertex appears on shortest paths between other vertices.

**PageRank**

\[
PR(v)=\frac{1-d}{N}
+d\sum_{u\rightarrow v}
\frac{PR(u)}{outdeg(u)}
\]

Estimates structural importance using incoming links and the importance of their source vertices. ResearchGraph uses a damping factor of \(d=0.85\).

### 4. Community Detection

The platform uses greedy modularity optimization to identify groups of densely interconnected vertices.

This helps reveal clusters and structural organization in the retrieved research network.

### 5. Shortest-Path Analysis

The platform supports directed shortest-path queries over a bounded citation graph.

A path:

\[
P_1\rightarrow P_2\rightarrow P_3
\]

has a length of two edges.

This makes it possible to investigate citation chains between selected publications.

---

## System Architecture

ResearchGraph follows a client-server architecture with a dedicated graph-processing layer.

```mermaid
flowchart TD
    A["User"] --> B["React + TypeScript Frontend"]
    B --> C["FastAPI REST Backend"]
    C --> D["OpenAlex API"]
    C --> E["OpenAlex Data Processing"]
    E --> F["NetworkX Graph Engine"]
    F --> G["Graph Algorithms & Analytics"]
    C --> H["SQLite Workspace Storage"]
    G --> C
    H --> C
    C --> B
    B --> I["Cytoscape.js Visualization"]
```

### How the System Works

1. The user submits a research query through the frontend.
2. The backend sends a request to OpenAlex.
3. Scholarly records are retrieved and normalized.
4. The graph service constructs the relevant network using NetworkX.
5. Graph projections and analytical measures are calculated.
6. The backend returns structured data through REST APIs.
7. Cytoscape.js renders the network interactively.
8. Workspace operations store bookmarks and notes for later access.

---

## Technology Stack

| Layer | Technology | Role |
|---|---|---|
| Frontend | React | Component-based user interface |
| Frontend Language | TypeScript | Type-safe application development |
| Development / Build | Vite | Frontend development server and build tooling |
| Styling | CSS, Tailwind CSS | User interface styling |
| Graph Visualization | Cytoscape.js | Interactive network rendering |
| Backend | Python | Application and graph-processing logic |
| API Framework | FastAPI | REST API development |
| API Server | Uvicorn | Runs the backend application |
| Data Validation | Pydantic | Request and response validation |
| HTTP Integration | HTTPX | Communication with OpenAlex |
| Scholarly Data | OpenAlex API | Academic metadata and relationships |
| Graph Processing | NetworkX | Graph construction and algorithms |
| Database | SQLite | Workspace persistence |
| ORM | SQLAlchemy | Database interaction |
| Testing | Pytest | Backend test suite |
| Version Control | Git and GitHub | Source control and collaboration |

---

## Project Structure

```text
researchgraph/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── search.py
│   │   │   ├── graph.py
│   │   │   ├── algorithms.py
│   │   │   └── workspace.py
│   │   │
│   │   ├── services/
│   │   │   ├── openalex_service.py
│   │   │   ├── graph_service.py
│   │   │   └── paper_service.py
│   │   │
│   │   ├── models/
│   │   ├── schemas/
│   │   └── main.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── run.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── .gitignore
└── README.md
```

*This is a conceptual overview of the main project areas; consult the repository for the exact current file structure.*

---

## Getting Started

### Prerequisites

- Python 3.10 or later.
- Node.js and npm.
- An OpenAlex API key.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/ZaaraVakeel1106/researchgraph.git
cd researchgraph
```

### 2. Set Up the Backend

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r backend/requirements.txt
```

### 3. Configure Environment Variables

Create `backend/.env` and configure:

```env
OPENALEX_MAILTO=your_email@example.com
OPENALEX_API_KEY=your_openalex_api_key
OPENALEX_BASE_URL=https://api.openalex.org

OPENALEX_MAX_CONCURRENT_REQUESTS=5
OPENALEX_MAX_RETRIES=2
OPENALEX_RETRY_BACKOFF_SECONDS=0.5
OPENALEX_MAX_RETRY_AFTER_SECONDS=5

OPENALEX_SEARCH_CACHE_TTL=300
OPENALEX_WORK_CACHE_TTL=86400
OPENALEX_RESPONSE_CACHE_TTL=1800
OPENALEX_GRAPH_CACHE_TTL=300
OPENALEX_PAPER_STUDY_CACHE_TTL=1800

CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Keep your actual API key private. Never commit `.env` to GitHub.

### 4. Run the Backend

From the project root:

```powershell
cd backend
python run.py
```

The backend is available at:

- API: `http://127.0.0.1:8000`
- API Documentation: `http://127.0.0.1:8000/docs`

### 5. Run the Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

`http://localhost:5173`

Both servers must remain running while using the application.

---

## Example: Exploring a Research Field

Try searching for:

**Graph Neural Networks (GNNs)**

ResearchGraph retrieves relevant academic works and creates a bounded network containing papers and their associated authors, institutions, and topics.

From there, you can:

1. Browse retrieved papers.
2. Add selected papers to the graph.
3. Explore citation relationships.
4. Switch between graph perspectives.
5. Inspect PageRank and centrality measures.
6. Open a paper to examine its metadata and abstract.
7. Save interesting publications to your library.
8. Export references in BibTeX format.

The result is a connected view of the retrieved research landscape rather than just another list of search results.

---

## Design Philosophy

**Relationships Over Isolated Records**

A paper becomes more informative when its citations, authors, affiliations, and topics can be explored together.

**Evidence-Backed Exploration**

Scholarly metadata is retrieved from OpenAlex. The platform aims to keep its graph grounded in identifiable source records.

**Explainable Network Measures**

Graph analytics are presented as measurements of the retrieved network, not as unquestionable judgments about scientific quality.

---

## Current Limitations

ResearchGraph deliberately distinguishes implemented functionality from future possibilities.

- The graph represents a bounded subset of retrieved scholarly records.
- Network results depend on OpenAlex coverage and available metadata.
- Centrality and community results can change with the selected graph scope.
- A structural connection does not establish a scientific relationship or research gap.
- ResearchGraph does not currently provide automatic scientific novelty verification.
- Graph measures should be interpreted in the context of the graph on which they were calculated.

---

## Future Scope

Potential directions for further development include:

- Temporal analysis of how research networks evolve.
- More advanced citation and collaboration analytics.
- Weighted graph analysis.
- Improved research-topic clustering.
- Better graph comparison across different research queries.
- Reproducible network snapshots and analytical reports.
- Richer provenance and explanations for derived graph relationships.

---

## Why ResearchGraph Matters

Academic discovery should not stop at finding a relevant paper.

A researcher should be able to investigate the publications that influenced it, the researchers behind it, the institutions involved, and the topics that connect the wider field.

ResearchGraph brings these relationships into one interactive environment by combining real scholarly data with graph theory and network analytics.

**It turns academic literature into something you can explore as a network of knowledge.**

---

<p align="center">
  <strong>Built with curiosity, graph theory, and a love for connected ideas.</strong>
  <br/><br/>
  <strong>ResearchGraph — Follow the ideas behind the paper.</strong>
  <br/><br/>
  <a href="https://github.com/ZaaraVakeel1106/researchgraph">GitHub Repository</a> ·
  <a href="https://openalex.org/">OpenAlex</a> ·
  <a href="https://networkx.org/">NetworkX</a> ·
  <a href="https://js.cytoscape.org/">Cytoscape.js</a>
</p>
