# 🎬 End-to-End Movie Data Warehouse & Recommendation System

A comprehensive data engineering and machine learning project that demonstrates the complete lifecycle of movie data processing—from data ingestion and transformation to data warehousing and personalized movie recommendations.

The project integrates modern data engineering practices with machine learning techniques to build a scalable recommendation system powered by semantic search and embedding-based similarity.

---

## 🚀 Features

- 📥 Automated data ingestion from multiple sources
- 🔄 Data cleaning, transformation, and normalization
- 🗄️ Relational database design using SQL Server
- 📊 Star Schema Data Warehouse implementation
- 🤖 AI-powered Movie Recommendation System
- 🔍 Semantic similarity search using FAISS
- 📈 MLflow experiment tracking
- 🌐 Interactive web interface with Streamlit
- ⚡ Automated ETL workflows using Bash scripts

---

# 📂 Project Structure

```text
Movie_Data_Warehouse_with_Recommender_System
│
├── Database_all_in/
├── DWH/
├── Preprocessing_scripts/
├── Recommender_system/
├── models/
├── log_files/
├── utils/
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

# ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/danish007777/movie-recommender-system.git
cd movie-recommender-system
```

### Install Dependencies

```bash
poetry install
```

### Configure Environment

Create a `.env` file:

```env
MOVIE_DATA_PATH=metadata_with_imdb_metadata.csv
EMBEDDING_MODEL=all-MiniLM-L6-v2
MODEL_PATH=models/
FAISS_INDEX_FILE=faiss_index.bin
EMBEDDINGS_FILE=movie_embeddings.pkl
MLFLOW_TRACKING_URI=http://localhost:5000
MLFLOW_EXPERIMENT_NAME=movie_recommender
MLFLOW_RUN_NAME=faiss_recommender
```

---

# 🔄 Data Pipeline

The workflow includes:

1. Data Collection
2. Data Transformation
3. Database Loading
4. Data Warehouse Integration
5. Feature Engineering
6. Embedding Generation
7. Recommendation Model
8. User Interface Deployment

---

# 📊 Technologies Used

- Python
- SQL Server
- SQLAlchemy
- Pandas
- FastAPI
- Streamlit
- Docker
- FAISS
- Sentence Transformers
- MLflow
- Poetry
- Bash

---

# 🎯 Project Objectives

- Build an end-to-end ETL pipeline
- Design a scalable movie data warehouse
- Implement semantic search using embeddings
- Develop a personalized recommendation engine
- Demonstrate production-ready data engineering workflows

---

# 📈 Future Enhancements

- Cloud deployment (AWS/Azure/GCP)
- Docker Compose support
- Kubernetes deployment
- CI/CD integration
- API authentication
- Real-time recommendation updates

---

## 👨‍💻 Author

**Danish Shaikh**

- GitHub: https://github.com/danish007777
- LinkedIn: www.linkedin.com/in/danish-shaikh016
