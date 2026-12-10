# 🎬 Movie Recommendation System

An end-to-end **Content-Based Movie Recommendation System** built using Python, NLP techniques, and Machine Learning. The application takes a movie title as input and recommends the **top 5 most similar movies** using Cosine Similarity.

🌐 **Live Demo:** [Movie Recommendation System](https://ashish-movies-recommendation-system.onrender.com/)

---

## 📌 Project Overview

The Movie Recommendation System helps users discover movies similar to their favorite movies.

Users simply enter a movie title, and the system analyzes movie features, calculates similarity scores, and returns the top 5 recommended movies.

The project covers the complete machine learning pipeline, from raw Kaggle dataset processing to building and deploying a web application.

## ✨ Features

- Search for a movie by its title.
- Get the top 5 similar movie recommendations.
- Content-based recommendation approach.
- Text vectorization for numerical representation of movie data.
- Cosine Similarity for measuring movie similarity.
- Interactive Streamlit web interface.
- Live deployment using Render.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Vectorization and similarity calculations |
| NLP | Processing textual movie information |
| Jupyter Notebook | Data analysis and model development |
| VS Code | Development environment |
| Ubuntu Linux | Linux-based development environment |
| Streamlit | Web application development |
| Render | Application deployment |

## ⚙️ Project Workflow

1. **Data Collection:** Collected the movie dataset from Kaggle.
2. **Data Cleaning:** Removed unwanted and missing data and prepared the dataset.
3. **Data Preprocessing:** Processed textual movie information.
4. **Feature Engineering:** Extracted and combined relevant movie features.
5. **Text Vectorization:** Converted textual information into numerical vectors.
6. **Similarity Calculation:** Used Cosine Similarity to calculate similarity between movies.
7. **Recommendation:** Retrieved the top 5 most similar movies.
8. **Web Application:** Developed an interactive interface using Streamlit.
9. **Deployment:** Deployed the application on Render.

## 🧠 Machine Learning Concept

This project uses a **Content-Based Filtering** approach.

Cosine Similarity measures the similarity between two movie feature vectors.

The system compares the selected movie with other movies in the dataset and recommends the five movies with the highest similarity scores.

## 🐧 Development Environment

One important aspect of this project was working with a Linux environment.

- Installed Ubuntu Linux on Windows using virtualization.
- Configured the Linux development environment.
- Performed data processing and project development using Jupyter Notebook in VS Code.
- Developed the Streamlit application and deployed it online.

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/gitashish19/Movies-Recommendation-System.git
```

### 2. Navigate to the project folder

```bash
cd Movies-Recommendation-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows:**
```bash
venv\Scripts\activate
```

**Ubuntu/Linux:**
```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Streamlit application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

*Note: Ensure the required dataset and model files are available in their expected project paths. Adjust the application filename if your Streamlit entry point has a different name.*

## 🌐 Live Application

Try the deployed application here:

👉 https://ashish-movies-recommendation-system.onrender.com/

## 🎯 Key Learnings

- Practical implementation of NLP concepts.
- Understanding text vectorization and feature engineering.
- Implementing Cosine Similarity for recommendation systems.
- Working with Jupyter Notebook and VS Code.
- Configuring Ubuntu Linux on a Windows machine.
- Building and deploying an ML-based web application.
- Understanding the complete end-to-end ML development lifecycle.

## 👨‍💻 Author

**Ashish Raj**

- GitHub: [gitashish19](https://github.com/gitashish19)
- LinkedIn: [ashish19soe](https://www.linkedin.com/in/ashish19soe/)

---

⭐ If you find this project interesting, consider giving this repository a star!

**Built with Python, Machine Learning, NLP and Streamlit.**
