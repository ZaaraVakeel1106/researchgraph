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

## Overview

Academic research is inherently interconnected. Publications build upon earlier work, researchers collaborate across institutions, and ideas develop through relationships between different fields.

However, conventional academic search platforms primarily present publications as ranked lists, making it difficult to understand the wider structure of a research domain.

**ResearchGraph addresses this challenge by representing scholarly literature as an interactive heterogeneous network.**

The platform retrieves scholarly metadata from OpenAlex and transforms it into a connected graph of papers, authors, institutions, and topics. Graph algorithms and network analytics provide additional insight into citation structures, collaboration patterns, topic relationships, and the organization of research communities.

ResearchGraph brings literature discovery, graph exploration, analytical insights, and personal research organization into a unified workspace.

---
## Project Links

- **Live Demo Video:** [Watch ResearchGraph in Action](https://drive.google.com/file/d/1U15viCgCCXGUIq8QXddbaalUOZxoe9UR/view?usp=sharing)

## Key Features

### 1. Scholarly Literature Discovery

ResearchGraph integrates with the OpenAlex API to retrieve real academic publications.

- Search by research topic, query, or paper title.
- Retrieve publication metadata and abstracts.
- Explore authors, publication dates, and research topics.
- Filter results by publication year and open-access availability.
- Sort and browse retrieved publications.
- Expand the collection through pagination.
- Add selected publications to the research graph.

### 2. Interactive Research Graph

The platform transforms retrieved scholarly records into an interactive heterogeneous network.

**Graph entities**

| Entity | Description |
|---|---|
| Papers | Academic publications |
| Authors | Researchers associated with publications |
| Institutions | Research organizations and affiliations |
| Topics | Subjects and concepts associated with scholarly works |

**Relationship types**

| Relationship | Description |
|---|---|
| Cites | Directed citation relationship between papers |
| Authored | Connects authors to their publications |
| Affiliated With | Connects authors with institutions |
| Has Topic | Connects publications with their research topics |
| Related Work | Represents retrieved related-publication relationships |

**Graph exploration modes**

| Mode | Description |
|---|---|
| Landscape | Displays the broader network of papers, researchers, institutions, and topics |
| Citation | Displays directed citation relationships between publications |
| Author Collaboration | Displays researchers connected through shared publications |
| Topic Network | Displays topics connected through co-occurrence in publications |

**Graph scopes**

- **Core Only:** The initial collection of retrieved publications.
- **Core + Related:** The core collection expanded with selected references and related works.
- **Explore Full Network:** A further expansion incorporating a bounded collection of citing works.

The graph is constructed from retrieved records and selected expansion rules. Its scope is bounded for manageable retrieval, processing, and visualization.

### 3. Graph Analytics

ResearchGraph applies graph-theoretic algorithms and network measures to investigate the structure of scholarly relationships.

| Algorithm / Measure | Purpose |
|---|---|
| PageRank | Estimates structural importance within the directed citation network |
| Degree Centrality | Measures the number of direct connections of a vertex |
| Betweenness Centrality | Identifies vertices that connect other parts of the network through shortest paths |
| Greedy Modularity Community Detection | Identifies groups of densely interconnected vertices |
| Shortest Path | Finds a path between selected publications in the directed citation graph |
| Graph Density | Measures the overall connectivity of the graph |

These analytical measures provide different perspectives on the structure of the retrieved research network.

### 4. Paper Study

The paper study interface provides a detailed view of individual scholarly publications.

Available information includes:

- Paper title and abstract.
- Author information.
- Publication date and source.
- DOI and OpenAlex identifier.
- Research topics.
- Open-access information.
- Available full-text and publisher links.
- BibTeX reference export.

The study interface connects individual publication details with the broader research discovery workflow.

### 5. Personal Research Library

The research workspace provides facilities for organizing selected publications.

- Save and bookmark papers.
- Maintain notes associated with publications.
- Track reading status.
- Revisit saved research.
- Export references in BibTeX format.

### 6. Research Connections

The research-signals interface provides a starting point for investigating structural connections within the retrieved network.

It supports exploration of relationships between research areas through available graph connections. These connections are structural observations and do not independently establish scientific novelty or prove the existence of a research gap.

---

## Graph Theory and Mathematical Foundation

Graph theory forms the mathematical foundation of ResearchGraph. It provides the representation and analytical methods used to model scholarly relationships.

### 1. Graph Representation

The research network is represented as:

\[
G=(V,E)
\]

Where:

- \(V\) represents the set of vertices.
- \(E\) represents the set of edges.

ResearchGraph uses a heterogeneous attributed graph containing multiple entity types and relationship types.

A paper, author, institution, or topic is represented as a vertex, while relationships between these entities are represented as edges.

### 2. Directed Citation Network

Citation relationships are directional.

\[
P_A \rightarrow P_B
\]

This indicates that Paper A cites Paper B.

A directed graph preserves the direction of citation relationships and supports citation-based analysis.

### 3. Degree Centrality

Degree centrality measures the relative number of direct connections of a vertex.

\[
C_D(v)=\frac{\deg(v)}{n-1}
\]

Where:

- \(\deg(v)\) is the degree of vertex \(v\).
- \(n\) is the total number of vertices.

### 4. Betweenness Centrality

Betweenness centrality measures how frequently a vertex lies on shortest paths between other vertices.

\[
C_B(v)=
\sum_{s\neq v\neq t}
\frac{\sigma_{st}(v)}{\sigma_{st}}
\]

Where:

- \(\sigma_{st}\) is the total number of shortest paths between vertices \(s\) and \(t\).
- \(\sigma_{st}(v)\) is the number of those paths passing through vertex \(v\).

### 5. PageRank

PageRank estimates the structural importance of a vertex based on incoming connections and the importance of the vertices linking to it.

\[
PR(v)=\frac{1-d}{N}
+d\sum_{u\rightarrow v}
\frac{PR(u)}{outdeg(u)}
\]

Where:

- \(d\) is the damping factor.
- \(N\) is the number of vertices.
- \(outdeg(u)\) is the number of outgoing edges from vertex \(u\).

ResearchGraph uses a damping factor of \(0.85\).

### 6. Community Detection

Greedy modularity optimization identifies groups of densely interconnected vertices.

The resulting communities provide a structural view of how entities are grouped within the retrieved network.

### 7. Shortest-Path Analysis

Shortest-path analysis identifies a path between selected publications in the directed citation network.

For example:

\[
P_1 \rightarrow P_2 \rightarrow P_3
\]

The path contains two edges connecting the first and third publications.

### 8. Graph Density

Graph density measures the proportion of possible edges that are present in a graph.

For a simple undirected graph:

\[
D=\frac{2|E|}{|V|(|V|-1)}
\]

It provides a measure of the overall connectivity of the network.

---

## System Architecture

ResearchGraph follows a client-server architecture with a dedicated graph-processing layer.

```mermaid
flowchart TD
    A["User"] --> B["React + TypeScript Frontend"]
    B --> C["FastAPI REST Backend"]
    C --> D["OpenAlex API"]
    C --> E["Scholarly Data Processing"]
    E --> F["NetworkX Graph Engine"]
    F --> G["Graph Algorithms & Analytics"]
    C --> H["SQLite Workspace Storage"]
    G --> C
    H --> C
    C --> B
    B --> I["Cytoscape.js Visualization"]
```

### Application Workflow

1. A research query is submitted through the frontend.
2. The backend communicates with the OpenAlex API.
3. Scholarly records are retrieved and normalized.
4. The graph service constructs the relevant network using NetworkX.
5. Graph projections and analytical measures are calculated.
6. Structured graph and analytics data are returned through REST APIs.
7. Cytoscape.js renders the network for interactive exploration.
8. Workspace operations persist bookmarks and notes.

---

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React | Component-based user interface |
| Frontend Language | TypeScript | Type-safe application development |
| Build Tool | Vite | Frontend development and build tooling |
| Styling | CSS, Tailwind CSS | Interface styling |
| Graph Visualization | Cytoscape.js | Interactive network rendering |
| Backend Language | Python | Application and graph-processing logic |
| API Framework | FastAPI | REST API development |
| API Server | Uvicorn | Backend application server |
| Data Validation | Pydantic | Request and response validation |
| HTTP Integration | HTTPX | External API communication |
| Scholarly Data | OpenAlex API | Academic metadata and relationships |
| Graph Processing | NetworkX | Graph construction and algorithms |
| Database | SQLite | Workspace persistence |
| ORM | SQLAlchemy | Database interaction |
| Testing | Pytest | Backend testing |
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

---

## Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Node.js and npm.
- OpenAlex API credentials.

### 1. Clone the Repository

```bash
git clone https://github.com/ZaaraVakeel1106/researchgraph.git
cd researchgraph
```

### 2. Backend Setup

Create and activate a Python virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install backend dependencies:

```bash
pip install -r backend/requirements.txt
```

### 3. Environment Configuration

The backend uses environment variables for OpenAlex integration and application configuration.

Configuration file: `backend/.env`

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

### 4. Start the Backend

```powershell
cd backend
python run.py
```

Backend endpoints:

| Endpoint | Address |
|---|---|
| API Server | `http://127.0.0.1:8000` |
| API Documentation | `http://127.0.0.1:8000/docs` |

### 5. Frontend Setup

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend development server:

`http://localhost:5173`

---

## Example Research Workflow

**Research Topic: Graph Neural Networks (GNNs)**

A typical ResearchGraph exploration session follows this workflow:

1. A search query retrieves relevant academic publications from OpenAlex.
2. Selected publications are incorporated into the research graph.
3. Citation relationships and associated scholarly entities are visualized.
4. Different graph modes reveal citation, collaboration, and topic relationships.
5. Network analytics provide structural measures such as PageRank and centrality.
6. The paper study interface provides detailed publication information.
7. Selected publications are saved to the personal research library.
8. References are exported in BibTeX format.

This workflow connects literature discovery with graph-based exploration and research organization.

---

## Current Limitations

- The graph represents a bounded subset of retrieved scholarly records rather than the complete global research landscape.
- Results depend on OpenAlex coverage and the availability of publication metadata.
- Centrality and community results depend on the selected graph scope.
- Structural network connections do not independently establish scientific relationships or research gaps.
- Automatic scientific novelty verification is not currently implemented.
- Graph measures describe network structure rather than independently evaluating scientific quality.

---

## Future Scope

Potential areas of further development include:

- Temporal analysis of research networks.
- Advanced citation and collaboration analytics.
- Weighted graph analysis.
- Improved research-topic clustering.
- Graph comparison across different research queries.
- Reproducible network snapshots and analytical reports.
- Enhanced provenance for derived graph relationships.
- More detailed explanations of structural research connections.

---

## Conclusion

ResearchGraph brings together scholarly data retrieval, graph theory, network analytics, and interactive visualization to provide a connected approach to academic discovery.

By representing publications alongside their authors, institutions, topics, and citation relationships, the platform makes it possible to explore research beyond isolated search results.

It transforms academic literature into an interconnected network that can be explored, analysed, and organized.

---

<p align="center">
  <strong>ResearchGraph — Follow the ideas behind the paper.</strong>
  <br/><br/>
  <a href="https://github.com/ZaaraVakeel1106/researchgraph">GitHub Repository</a> |
  <a href="https://openalex.org/">OpenAlex</a> |
  <a href="https://networkx.org/">NetworkX</a> |
  <a href="https://js.cytoscape.org/">Cytoscape.js</a>
</p>
