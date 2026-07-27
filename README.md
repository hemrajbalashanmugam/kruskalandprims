# 🌳 Minimum Spanning Tree Visualizer

An interactive web application that demonstrates and compares two popular **Minimum Spanning Tree (MST)** algorithms: **Kruskal's Algorithm** and **Prim's Algorithm**. The project provides a modern, responsive interface that allows users to input a weighted graph, generate the MST dynamically, and compare the results of both algorithms side by side.

Designed with an attractive glassmorphism interface, animated backgrounds, and interactive result cards, this project helps students understand how MST algorithms work and when each algorithm is most suitable.

---

## ✨ Features

- 🌳 Dynamic Minimum Spanning Tree generation
- 🔵 Kruskal's Algorithm implementation
- 🟢 Prim's Algorithm implementation
- 📊 Side-by-side algorithm comparison
- 📥 User-defined graph input
- 📈 Displays MST edges and total cost
- 🎨 Modern glassmorphism user interface
- 🌈 Animated gradient background
- 📱 Fully responsive design
- ⚡ Built using pure HTML, CSS, and JavaScript

---

## 📚 Algorithms Included

### 🔵 Kruskal's Algorithm
- Greedy edge-based approach
- Uses Union-Find (Disjoint Set) data structure
- Sorts edges based on weight
- Efficient for sparse graphs
- **Time Complexity:** O(E log E)

### 🟢 Prim's Algorithm
- Greedy vertex-based approach
- Expands the MST one vertex at a time
- Uses Priority Queue (Heap)
- Efficient for dense graphs
- **Time Complexity:** O(E log V)

---

## 📊 Comparison

| Feature | Kruskal | Prim |
|---------|----------|-------|
| Approach | Edge Based | Vertex Based |
| Data Structure | Union-Find | Priority Queue |
| Best For | Sparse Graphs | Dense Graphs |
| Time Complexity | O(E log E) | O(E log V) |
| Space Complexity | O(V) | O(V) |

---

## 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## 📂 Project Structure

```
MST-Visualizer/
│
├── index.html
├── README.md
└── assets/
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/mst-visualizer.git
```

### 2. Open the Project

Open the `index.html` file in any modern web browser.

No installation or external dependencies are required.

---

## 📥 Graph Input Format

Enter one weighted edge per line using the following format:

```
Source Destination Weight
```

### Example

```
0 1 7
0 3 5
1 2 8
1 4 7
3 5 6
```

---

## 📈 Output

After clicking **Generate MST**, the application displays:

- Selected MST edges
- Total Minimum Spanning Tree cost
- Kruskal's algorithm results
- Prim's algorithm results
- Performance comparison table

---

## 🎯 Learning Objectives

This project helps users understand:

- Graph theory fundamentals
- Minimum Spanning Tree concepts
- Greedy algorithm techniques
- Union-Find data structure
- Priority Queue implementation
- Time and space complexity analysis
- Differences between Kruskal's and Prim's algorithms

---

## 🌟 Future Enhancements

- 🎬 Step-by-step MST construction animation
- 🌐 Interactive graph visualization
- 🖱️ Drag-and-drop node creation
- 📊 Execution time benchmarking
- 🌙 Dark/Light mode
- 📁 Import and export graph files
- 📉 Complexity visualization charts
- 🎥 Algorithm simulation mode

---

## 📸 Project Preview

The application includes:

- Modern animated interface
- Dynamic graph input
- Interactive MST generation
- Algorithm comparison dashboard
- Total cost calculation
- Responsive design for desktop and mobile

---

## 👨‍💻 Author

Developed as an educational project to visualize and compare Minimum Spanning Tree algorithms, helping students and developers gain a better understanding of graph algorithms and greedy strategies.

---

## 📄 License

This project is open-source and available for educational, learning, and research purposes.
```
