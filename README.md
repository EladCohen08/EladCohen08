# Elad Cohen

Computer Science student interested in Linux systems, algorithms, security, and machine learning. I work part-time as an AI Engineer at Kendago, building backend systems and automating internal workflows.

## Featured projects

### [Graphos](https://github.com/VerticesLTD/Graphos) · [Live demo](https://www.graph-os.com/)

A browser-based editor for drawing graphs and exploring algorithms on them. Users can rewind or step through BFS, DFS, Dijkstra, Prim, and Kruskal while following the highlighted pseudocode. I co-developed the app and worked on its algorithm UI and automated web builds.

### Flipr · Private project

I built Flipr to research and run trading strategies on Polymarket. I trained machine-learning models and developed rule-based strategies, then compared them using ten months of historical market data.

The hard part was making those comparisons reliable within a limited compute budget. I investigated gaps in historical quote coverage and checked where simulated fills diverged from live execution. In one month-long replay benchmark, I cut the number of processed events by about **75%** while preserving all **736 simulated fills**.

The Python backtester and live engine share decision logic. The live engine streams market data over WebSockets and reconciles its orders with the exchange.

### [Shoot-It](https://github.com/EladCohen08/Shoot-It)

My classmates and I sometimes had to submit around 50 screenshots for a single programming assignment. I built Shoot-It to handle the naming and filing. A hotkey lets you capture an area, window, or full screen. Shoot-It numbers the files in the project’s `proof/` folder and copies each capture to the clipboard. It runs on Linux and Windows.

### [Advanced Wolt](https://github.com/AdvancedWolt/wolt) · Team course project

Co-developed a full-stack food delivery platform with a React Native app, a Node.js/Express REST API, and MongoDB. I built the mobile flow for signing in, browsing and searching restaurants and dishes, and adding menu items to the cart.

### [Zaviot Hadashot](https://github.com/EladCohen08/zaviot_hadashot) · [Live site](https://zaviot.vercel.app)

A site inspired by Ground News that pulls articles from around 40 Israeli outlets. It compares headlines, wording, and publication times to group coverage of the same event into a single story. Readers can then compare how outlets cover it and see which stories receive little attention outside one side of the political spectrum.

## Tech stack

- **Languages** · Python, C, C++, Java, Bash, Assembly, SQL
- **Systems and backend** · Linux, HTTP APIs, WebSockets, PostgreSQL
- **ML and data** · Deep learning, model training and evaluation, text embeddings, clustering
- **Development tools** · Git, GitHub Actions, pytest, GCC, Make

