Attack Detection using Graph Neural Networks (GNNs)
Project Overview

This project uses Graph Neural Networks (GNNs) to detect and predict potential attack paths in network systems by analyzing graph-structured data. It supports both real and synthetic datasets and provides a complete pipeline for model training, prediction, and visualization.

Key functionalities include:

Training and evaluating GNN models
Predicting attacks on new graph data
Visualizing network attack paths
Interactive dashboard using Streamlit
Project Structure
project_root/
│
├─ data/
│  ├─ __init__.py
│  ├─ generate_synthetic_data.py
│  └─ synthetic_data/
│
├─ gnn/
│  ├─ gnn_model.py
│  ├─ predict_attack.py
│  └─ train_gnn.py
│
├─ graph/
│  ├─ __init__.py
│  ├─ connection.py
│  ├─ export_graph.py
│  ├─ find_attack_path.py
│  ├─ load_data.py
│  ├─ prepare_gnn_data.py
│  ├─ schema.cypher
│  └─ visualize_attack_graph.py
│
├─ dashboard/
│  └─ app.py
│
├─ gnn_dataset.pt
├─ gnn_model.pt
├─ requirements.txt
├─ README.md
├─ .gitignore
└─ venv/

Installation

Clone the repository:

git clone https://github.com/<your_username>/<repo_name>.git
cd <repo_name>


Create a virtual environment:

python -m venv venv


Activate environment:

Windows:
venv\Scripts\activate

Linux/macOS:
source venv/bin/activate


Install dependencies:

pip install -r requirements.txt

Dataset
Dataset file (gnn_dataset.pt) is not included in the repository
Supports both real and synthetic datasets

To generate synthetic data:

python data/generate_synthetic_data.py


Store generated data in:

data/synthetic_data/

Running the Project

Train the model:

python gnn/train_gnn.py


Predict attack paths:

python gnn/predict_attack.py --input path/to/graph


Visualize graph and attack paths:

python graph/visualize_attack_graph.py --input path/to/graph


Run Streamlit dashboard:

streamlit run dashboard/app.py

Features
GNN-based attack detection
Works with real and synthetic datasets
Predicts attack paths in network graphs
Graph visualization support
Interactive Streamlit dashboard
Author

Aditya Kumar
Email: adityayadav20048@gmail.com

GitHub: https://github.com/adityayadav20048-ace

License

MIT License