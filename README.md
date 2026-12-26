# K-D Tree Visualizer

How can a map find the nearest place without measuring the distance to every point? This React project illustrates a nearest-neighbor search around UC Berkeley.

> **Map status** — The [hosted visualizer](https://xuqianzhi.github.io/K-DTree-Visualizer/) currently shows a Google Maps loading error. The interactive map depends on the Google Maps JavaScript API. You can still follow the search in the source below.

## How the search works

1. Partition the points by alternating between horizontal and vertical coordinates.
2. Follow the branches toward the query point and keep track of the closest candidate found so far.
3. On the way back up, check whether the other side of a split could contain a closer point. If it cannot, skip that branch.

## Read the code

- [K-D tree and search](src/Model/KDTree.js) — start at `performNearestSearching` to see how the search visits nodes.
- [Visualization controller](src/Controller/NeighborFindingVisualizer.jsx) — follow the steps from a selected location to the visual explanation.
- [Map component](src/Controller/Map.jsx) — see how the geographic view connects to the interface.
