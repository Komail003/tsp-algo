# Tactical Route Optimizer (TSP Visualizer)

This project is a browser-based visualization of the Traveling Salesman Problem (TSP) with a military-inspired futuristic UI.

It generates random nodes ("cities"), runs a fast heuristic optimizer, and animates both:
- the active search flow, and
- the current best route found so far.

---

## What It Does

- Generates a random set of 2D cities on a canvas.
- Finds a short closed tour that visits every city once and returns to start.
- Animates the search process in real time.
- Tracks iterations and best distance.
- Remembers the previous best route for the same city layout and keeps the shortest result across reruns.

---

## Algorithms Used

This app does **not** use brute force (which is factorial and too slow for larger `n`).

It uses a practical heuristic pipeline:

1. **Distance Matrix (Precomputation)**
   - Computes pairwise city distances once (`O(n^2)`).
   - Makes repeated distance lookups very fast during optimization.

2. **Nearest Neighbor Initialization**
   - Builds an initial tour greedily by repeatedly choosing the nearest unvisited city.
   - Gives a quick, decent starting solution.

3. **2-opt Local Search (Randomized)**
   - Repeatedly selects two edges and evaluates whether reversing the segment between them improves the tour.
   - Uses `twoOptDelta(...)` to test improvement without recalculating full route cost.
   - Applies swap with `applyTwoOpt(...)` when improvement is positive.

4. **Stagnation Restart**
   - If no improvements happen for many attempts, it restarts from a new nearest-neighbor seed.
   - Helps escape local minima and discover better routes.

5. **Best-of-Rerun Memory**
   - A city-layout signature is computed from coordinates.
   - On rerun with the same layout, optimizer runs again and saves the shorter of:
     - previous cached best route, and
     - newly found route.

---

## Animation / Visual Pipeline

The rendering loop (`requestAnimationFrame`) shows:

- **Current candidate route** in soft blue.
- **Moving sweep segment** along the current route to indicate active search.
- **Moving marker dot** for clear motion feedback.
- **Best route** in bright green with smooth reveal transition.
- **Pulse effect** when a new best route is found.
- HUD text for iteration progress and best distance.

Optimization work runs in small time slices (`setTimeout(step, 0)` + per-frame time budget), so UI remains responsive.

---

## Performance Characteristics

- Better scalability than brute force for medium/large city counts.
- Not guaranteed globally optimal (heuristic approach), but usually finds good routes quickly.
- Quality/speed tradeoff controlled by:
  - total iteration budget,
  - per-frame compute time,
  - restart threshold.

---

## How To Use

1. Open `pathfindingalgorithm.html` in a browser.
2. Choose `Nodes` count.
3. Click **Generate Sector**.
4. Click **Run Optimization**.
5. Click **Run Optimization** again on same layout to refine and keep the shorter result.

---

## Core Functions (Code Map)

- `generateCities()` - creates random city set and resets state.
- `buildDistanceMatrix()` - precomputes pairwise distances.
- `nearestNeighborTour(startIdx)` - initial greedy route.
- `twoOptDelta(route, i, k)` - fast improvement test for 2-opt move.
- `applyTwoOpt(route, i, k)` - applies segment reversal.
- `solveTSP()` - orchestrates optimization loop, rerun memory, and final best selection.
- `draw()` / `drawRoute()` - canvas rendering and animation effects.

---

## Notes

- Current file name is `pathfindingalgorithm.html`, but the algorithm solved here is TSP route optimization (not grid shortest-path algorithms like A* or Dijkstra).
- If needed, this can be extended with controls for:
  - quality presets (Fast / Balanced / High),
  - pause/resume,
  - manual force reset of cached route.
