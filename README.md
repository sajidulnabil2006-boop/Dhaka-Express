# Dhaka Express – Smart Parcel Delivery and Route Optimization System

## 📌 Project Overview

Dhaka Express is a smart parcel delivery and route optimization system developed using C++. It is designed to simulate a courier delivery service operating in Dhaka.

The system uses graph algorithms and optimization techniques to find shorter delivery routes, manage road blockages, prioritize urgent parcels, and select parcels based on vehicle capacity.

The project also includes an interactive web-based map for visualizing Dhaka's road network and delivery routes.

## 🎯 Project Objectives

- Represent Dhaka's road network using a weighted graph.
- Find the shortest paths between locations.
- Handle road blockages and alternative routes.
- Check destination connectivity.
- Prioritize urgent parcel deliveries.
- Optimize parcel selection according to vehicle capacity.
- Minimize delivery distance using a greedy approach.
- Display delivery statistics and routes.

## ✨ Main Features

1. **Dhaka Road Network:** Represents 46 locations and 85 two-way road connections.
2. **Shortest Path:** Calculates shortest distances using Floyd–Warshall.
3. **BFS Connectivity:** Checks whether a destination is reachable.
4. **Road Management:** Allows users to block and unblock roads.
5. **Parcel Management:** Supports adding, viewing, and clearing parcels.
6. **Priority Management:** Separates urgent and normal deliveries.
7. **Parcel Optimization:** Selects parcels using the 0/1 Knapsack algorithm.
8. **Greedy Routing:** Selects the nearest unvisited delivery destination.
9. **Interactive Visualization:** Displays locations, roads, blockages, and delivery routes.
10. **Daily Report:** Displays delivered parcels, total trips, distance, and estimated revenue.

## 🧠 Algorithms Used

| Algorithm | Purpose |
|---|---|
| Graph Representation | Represents Dhaka's road network |
| Floyd–Warshall | Finds shortest paths between all pairs of locations |
| Breadth-First Search (BFS) | Checks destination connectivity |
| Merge Sort | Sorts parcels by priority and distance |
| 0/1 Knapsack (Dynamic Programming) | Selects parcels within 15 kg capacity |
| Greedy Algorithm | Determines the delivery order |

## 🛠️ Technologies Used

- C++
- HTML
- Graph Data Structures
- Dynamic Programming

## 📂 Project Structure

```text
Dhaka-Express/
│
├── Dhaka_Express_Project_Report.pdf
│
├── Visualization.html
│
├── cse246_project.cpp
│
└── README.md
```

## ⚙️ System Requirements

- Windows
- C++ compiler (GCC or MinGW)
- Modern web browser
- Internet connection for loading the interactive map

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Dhaka-Express.git
```

### 2. Open the Project Folder

```bash
cd Dhaka-Express
```

### 3. Compile the C++ Program

```bash
g++ cse246_project.cpp -o dhaka_express
```

### 4. Run the Program

**Windows:**
```bash
dhaka_express.exe
```

**Linux:**
```bash
./dhaka_express
```

### 5. Run the Interactive Visualization

Open `Visualization.html` using a modern web browser.

An internet connection is required to load the Leaflet library and map tiles.

## 📋 Main Menu Options

| Option | Description |
|---|---|
| 1 | Show Dhaka Locations |
| 2 | Show Available Roads |
| 3 | Block / Unblock a Road |
| 4 | Add New Parcel |
| 5 | View Parcel Queue |
| 6 | Clear Parcel Queue |
| 7 | Start Parcel Delivery |
| 0 | Exit the Program |

## 🚚 Delivery Process

1. The dispatcher adds parcels with destination, weight, and priority.
2. The system checks destination connectivity using BFS.
3. Floyd–Warshall calculates the shortest distances.
4. Parcels are sorted according to priority and distance.
5. The Knapsack algorithm selects parcels within the 15 kg vehicle capacity.
6. A greedy approach determines the delivery sequence.
7. The vehicle returns to the Farmgate warehouse after completing a trip.
8. The system generates a daily delivery report.

## 📍 Warehouse Information

- **Warehouse:** Farmgate
- **Location ID:** 30
- **Vehicle Capacity:** 15 kg
- **Total Locations:** 46
- **Total Road Connections:** 85

## 📊 Project Scope

This project is an academic simulation developed for the CSE 246 course at East West University.

It demonstrates how graph algorithms, sorting, dynamic programming, and greedy techniques can be applied to a practical parcel delivery problem.

The system does not use real-time traffic information or control actual delivery vehicles.

## 👨‍💻 Project Contributors

**Group 6 – East West University**

| Name | Contribution |
|---|---|
| Romio Tomal Cruze | 25% |
| Sadia Parvin | 25% |
| Sumit Saha | 25% |
| Md. Sajidul Islam | 25% |

## 📚 Course Information

- **University:** East West University
- **Department:** Computer Science and Engineering
- **Course Code:** CSE 246
- **Project Title:** Smart Parcel Delivery and Route Optimization System Using Graph Algorithms
- **Submitted To:** Md. Asif Khan Rifat

---

**Dhaka Express – Making Parcel Delivery Smarter with Algorithms.**
