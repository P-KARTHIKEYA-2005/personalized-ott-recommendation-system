# 🎬 BingeWatch — AI-Powered OTT Recommendation System

## 🚀 Overview

**BingeWatch** is an intelligent, scalable OTT recommendation system designed to simplify content discovery across multiple streaming platforms. In today’s fragmented entertainment ecosystem, users struggle to find relevant content efficiently. BingeWatch addresses this challenge by delivering **personalized, context-aware recommendations** based on user preferences, mood, genre, and viewing patterns.

This system integrates modern AI techniques with a robust backend architecture to provide a seamless and engaging user experience.

---

## 🎯 Key Features

* 🔍 **Personalized Recommendations**

  * Genre-based filtering
  * Mood-based suggestions
  * Occasion-specific recommendations

* 🤖 **AI-Driven Recommendation Engine**

  * Similarity-based search
  * RAG (Retrieval-Augmented Generation) pipeline
  * Intelligent ranking of content

* 🌐 **Multi-Platform Integration**

  * Netflix, Amazon Prime, Disney+, Hulu datasets

* ⚡ **Scalable Microservices Architecture**

  * FastAPI backend
  * Streamlit frontend
  * PostgreSQL database

* 🔐 **Secure Authentication**

  * JWT-based user authentication

---

## 🏗️ System Architecture

The system follows a **modular and scalable architecture**:

* **Frontend:** Streamlit (User Interface)
* **Backend:** FastAPI (REST APIs)
* **Database:** PostgreSQL
* **Workflow Orchestration:** Apache Airflow
* **Vector Search:** Pinecone
* **Cloud Support:** Google Cloud (optional deployment)
* **Containerization:** Docker & Docker Compose

---

## 📁 Project Structure

```
.
├── .github/
├── airflow_rec/
│   ├── dags/
│   └── src/
├── db_module/
├── models/
├── bingewatch.py
├── contentapi.py
├── main.py
├── utils.py
├── requirements.txt
├── docker-compose.yaml
├── Dockerfile
└── README.md
```

---

## 🧠 Tech Stack

| Category  | Technologies Used       |
| --------- | ----------------------- |
| Language  | Python                  |
| Backend   | FastAPI                 |
| Frontend  | Streamlit               |
| Database  | PostgreSQL              |
| ML/AI     | Similarity Search, RAG  |
| Workflow  | Apache Airflow          |
| Vector DB | Pinecone                |
| APIs      | TMDb API                |
| DevOps    | Docker, Docker Compose  |
| Cloud     | Google Cloud (Optional) |

---

## 📊 Data Sources

* **Kaggle Datasets**

  * Aggregated OTT platform data
* **TMDb API**

  * Real-time movie and TV metadata

---

## ⚙️ Installation & Setup

### 🔹 Prerequisites

* Python 3.10
* Docker & Docker Compose
* Git

---

### 🔹 Step 1: Clone Repository

```bash
git clone repo
```

---

### 🔹 Step 2: Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 🔹 Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🐳 Running with Docker (Recommended)

### 🔹 Build Docker Image

```bash
docker build -t bingewatch .
```

### 🔹 Run Services

```bash
docker compose up -d
```

---

## 🌐 Services Started

| Service    | Description         |
| ---------- | ------------------- |
| FastAPI    | Backend API         |
| Streamlit  | Frontend UI         |
| PostgreSQL | Database            |
| Airflow    | Workflow Automation |

---

## 📽️ Demo

▶️ Watch Demo:
https://youtu.be/CCX3OuMF1FU

---

## 🧪 Testing

```bash
python unit_testing.py
```

---

## 🔐 Security

* JWT-based authentication
* Secure API endpoints
* Environment-based configuration

---

## 📈 Future Enhancements

* Deep Learning-based recommendation models
* Real-time user behavior tracking
* Multi-language support
* Cloud-native deployment (Kubernetes)

---

## 🤝 Contribution

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Karthikeya Pudipeddi**

---

## ⭐ Acknowledgements

* Kaggle for datasets
* TMDb for API access
* Open-source community

---

> “Transforming content discovery into a personalized experience.”
