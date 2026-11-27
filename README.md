# 📦 Mini-Courier Planner: DAA Capstone Project

**Course:** Design & Analysis of Algorithms (ETCCDA302)  
**Program:** B.Tech CSE & Specializations, K.R. Mangalam University, Gurugram  
**Faculty:** Ruchika Bhakhar  
**Team Members:**  
- Adarsh Anand - 2501730393 (Project Lead, Phase 1 & 5)  
- Rahul Kumar - 2501730394 (Phase 2: Sorting & DP)  
- Dev Uppadhyay - 2501730498 (Phase 3: Graph & TSP)  
- Shubham Dhar Dwivedi - 2501730420 (Phase 4: Benchmarking & QA)  

---

## 📌 Problem Statement
Build a prototype that, given a list of parcels and delivery points, generates an ordered delivery route and an optimized packing plan. The solution integrates **Sorting**, **Dynamic Programming**, **Graph Algorithms (Dijkstra)**, and **Approximation Techniques (Nearest-Neighbor TSP)** to simulate an intelligent courier planning system.

---

## 🏗️ Phase 1: System Architecture & Design
The system processes data in a 4-step pipeline:
1. **Input:** Parcels (ID, weight, priority, deadline, destination) and a Graph (delivery points).
2. **Prioritization (Phase 2):** Parcels are sorted by *Earliest Deadline First (EDF)*. A **0/1 Knapsack (DP)** algorithm selects the optimal subset of parcels that maximizes total priority without exceeding vehicle weight capacity.
3. **Routing (Phase 3):** **Dijkstra’s Algorithm** computes the shortest path between the depot (Node 0) and all selected customer destinations. A **Nearest-Neighbor TSP** heuristic then sequences these destinations into an efficient delivery route.
4. **Output:** Optimized packing list, final route sequence, total distance, and runtime performance metrics.

---

## ⚙️ Algorithm Selection & Complexity (Viva Ready)

| Phase | Algorithm | Purpose | Time Complexity | Space Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **2** | Sorting (Timsort) | Prioritize parcels by deadline | $O(N \log N)$ | $O(N)$ |
| **2** | 0/1 Knapsack (DP) | Maximize priority within weight limit | $O(N \times W)$ | $O(N \times W)$ |
| **3** | Dijkstra’s (Matrix) | Shortest path between depot and nodes | $O(V^2)$ | $O(V^2)$ |
| **3** | Nearest-Neighbor TSP | Approximate optimal delivery route | $O(V^2)$ | $O(V)$ |

---

## 🚀 Execution Steps
1. Clone the repository: `git clone https://github.com/YOUR_USERNAME/Capstone_ada.git`
2. Navigate to the folder: `cd Capstone_ada`
3. Install dependencies: `pip install -r requirements.txt`
4. Run the main integrated pipeline: `python main.py`
5. Run the performance benchmark: `python benchmark.py`

---

## 📊 Phase 4: Performance Testing & Optimization
The system was tested on datasets of varying sizes ($N = 10, 50, 100, 200$). 
*(Note: Run `python benchmark.py` to generate the chart below)*

![Runtime Chart](runtime_chart.png)

**Optimization Suggestions for Future Scope:**
- **Dijkstra:** Upgrade from $O(V^2)$ adjacency matrix to a Min-Heap Priority Queue for $O(E \log V)$ performance on sparse graphs.
- **TSP:** Replace Nearest-Neighbor with **2-Opt Local Search** to refine the route and eliminate crossing paths, improving approximation quality.
- **Knapsack:** Use a 1D DP array instead of 2D to reduce space complexity to $O(W)$.

---

## 📁 Repository Structure
```text
courier_planner/
├── main.py                 # Integrated Phase 2 & 3 Pipeline
├── benchmark.py            # Phase 4 Runtime Testing & Chart Generation
├── sample_dataset.json     # Sample input for Viva demonstration
├── runtime_chart.png       # Generated Phase 4 evidence
├── CONTRIBUTIONS.md        # Detailed team role breakdown
├── requirements.txt        # Python dependencies
└── README.md               # This file
