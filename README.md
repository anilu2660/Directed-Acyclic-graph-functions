# 🚀 VectorShift Pipeline Builder

A dynamic, visual drag-and-drop workflow builder that enables users to design, configure, and inspect pipeline structures (graph nodes and connections). The application automatically validates whether the constructed pipeline is a **Directed Acyclic Graph (DAG)**.

---

## 📂 Project Architecture

The project is split into a **React** frontend and a **FastAPI** backend:

```text
vectorshift/
├── backend/
│   └── main.py              # FastAPI application & DAG validation logic
└── frontend/
    ├── public/
    ├── src/
    │   ├── nodes/           # Node implementations (BaseNode & specific nodes)
    │   ├── App.js           # App entry point & layout
    │   ├── store.js         # Zustand global state manager
    │   ├── ui.js            # React Flow setup & canvas interactions
    │   ├── submit.js        # Submit button & API request handler
    │   └── index.css        # Main stylesheet
    └── package.json
```

---

## 🛠️ Tech Stack & Key Libraries

### Frontend
- **React**: Component-based UI library.
- **React Flow**: High-performance interactive graph component library for node-based pipelines.
- **Zustand**: Fast, lightweight state-management store.
- **CSS**: Custom-styled UI with responsive layout, glassmorphism elements, and modern typography.

### Backend
- **FastAPI**: Modern, fast (high-performance) web framework for building APIs with Python.
- **Pydantic**: Data validation and settings management using Python type annotations.
- **Uvicorn**: Lightning-fast ASGI server implementation.

---

## 💡 Key Features

1. **Multiple Node Types**: Supports 9 specialized nodes, including:
   - `customInput` & `customOutput` nodes for data entry/exit.
   - `llm` (Large Language Model) node with customizable system prompts and inputs.
   - `text` node with **dynamic auto-resizing** and **automatic variable parsing** via `{{ varName }}`.
   - Specialized utility nodes: `note`, `apiTrigger`, `filter`, `merger`, and `timer`.
2. **Dynamic Connections**: Automatically handles connection handles, including generating dynamic target handles on the left side of `text` nodes when variables (like `{{input}}`) are typed.
3. **Graph Validation**: Real-time checking on the backend to verify if the current pipeline forms a valid DAG (Directed Acyclic Graph) before allowing execution.
4. **Pipeline Operations**: Canvas clearing and instant JSON-based parsing of the entire pipeline graph.

---

## ⚙️ How to Run Locally

### 1. Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies (requires Python 3.8+):
   ```bash
   pip install fastapi uvicorn pydantic
   ```
3. Run the development server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```
   The backend API will run on `http://localhost:8000`.

### 2. Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the React development server:
   ```bash
   npm start
   ```
   The frontend will open in your browser at `http://localhost:3000`.

---

## 🧬 Data Structures & Algorithms Used

Understanding the flow of data is crucial for modifying or scaling this application. The project relies on several key data structures and algorithms:

### 1. Graph Representations & Request Payloads
The graph travels from frontend to backend as a pair of collections representing **Vertices (Nodes)** and **Edges (Connections)**.

- **`List[Node]`**: A linear array containing metadata for each node on the canvas (its ID, type, coordinate position, and dynamic fields).
- **`List[Edge]`**: A linear array containing details about each connection (source node, target node, source handle, and target handle).

---

### 2. Backend Validation (FastAPI & Python)
To perform validation, the backend transforms the raw flat arrays into memory-efficient structures to run **Kahn's Algorithm** for topological sorting.

#### Adjacency List (`collections.defaultdict(list)`)
- **Type**: Hash Map / Dictionary of Lists.
- **Purpose**: Represents the directed relationships. The key is the `source` node ID, and the value is a list of its connected `target` node IDs.
- **Efficiency**: Allows $O(1)$ lookup to find neighbors of any node and linear time $O(E)$ traversal of edges.

#### In-Degree Map (`collections.defaultdict(int)`)
- **Type**: Hash Map / Dictionary of Integers.
- **Purpose**: Tracks how many incoming edges each node has.
- **Efficiency**: Provides $O(1)$ read and write operations when updating node statuses.

#### Node ID Lookup Set (`set`)
- **Type**: Hash Set.
- **Purpose**: Stores all node IDs.
- **Efficiency**: Performs $O(1)$ lookups to ensure that edges connect only to valid, existing nodes in the current pipeline context.

#### Processing Queue (`collections.deque`)
- **Type**: Double-Ended Queue (Queue).
- **Purpose**: Tracks nodes whose `in_degree` has dropped to `0`. It behaves as a standard FIFO (First-In-First-Out) queue.
- **Efficiency**: Guarantees $O(1)$ complexity for both appending at the tail and popping from the head, which is faster than using standard Python lists ($O(N)$ for popping index 0).

---

### 3. Frontend Canvas & State Management (Zustand & React)

#### Zustand Store State Object
- **Type**: Nested JavaScript Object (Hash Map).
- **Purpose**: Holds the global state (`nodes`, `edges`, `nodeIDs`).
- **Efficiency**: Allows direct lookups, mutations, and provides highly-reactive hooks to React Flow without causing unnecessary re-renders.

#### Node Counter Map (`nodeIDs` in `store.js`)
- **Type**: Hash Map (Key-Value Object).
- **Purpose**: Stores the current counts of instances for each node type (e.g. `{"input": 1, "llm": 2}`).
- **Efficiency**: Increments counters in $O(1)$ time to output clean, sequential, unique node IDs (e.g. `input-1`, `llm-2`).

#### Variable Extraction Cache & Regular Expression (`VAR_REGEX`)
- **Type**: Regular Expression Object (`/\{\{\s*([a-zA-Z_$][a-zA-Z0-9_$]*)\s*\}\}/g`) and a unique Array search.
- **Purpose**: Scans text in the `text` node to detect user variables and generates corresponding input handles.
- **Efficiency**: Minimizes DOM recalculation by using `useMemo` to cache variable lists and checking array inclusion with `includes()` before rendering handles.

---

## 🧮 Core Validation Algorithm: Kahn's Algorithm

To ensure the user doesn't create infinite feedback loops (cycles), the backend validates the graph structure using **Kahn's Algorithm (Topological Sort)**. 

### How Kahn's Algorithm Works in this System:
1. **Initialize**: Calculate the in-degree of all nodes using the edge list.
2. **Find Start Nodes**: Populate the FIFO `queue` with all nodes that have an in-degree of `0` (nodes that have no incoming connections).
3. **Traverse & Degrade**:
   - Dequeue a node.
   - Increment `visited_count`.
   - For each outgoing connection from this node, decrement the neighbor's in-degree by `1`.
   - If a neighbor's in-degree drops to `0`, enqueue it.
4. **Evaluate**: If `visited_count` matches the total number of nodes in the graph, the graph has successfully sorted topologically and is a **DAG** (`is_dag = true`). Otherwise, a loop/cycle exists, meaning it is not a DAG (`is_dag = false`).

### Complexity Analysis:
- **Time Complexity**: $\mathcal{O}(V + E)$ where $V$ is the number of nodes (vertices) and $E$ is the number of edges. This is optimal as every node and edge is inspected exactly once.
- **Space Complexity**: $\mathcal{O}(V + E)$ to store the adjacency list, in-degree dictionary, and the processing queue.
