# 🎬 Movie Recommender System

An AI-powered **Movie Recommendation Web Application** built with **Python, Streamlit, and Natural Language Processing (NLP)**. The system recommends movies based on content similarity using Machine Learning, allowing users to discover new movies with an intuitive and responsive interface.

---

## 🌟 Features

* 🎥 AI-powered movie recommendations
* 🔍 Smart movie search
* 🤖 Content-Based Recommendation System
* 📖 View movie descriptions
* 👥 Display movie cast information
* 🎭 Recommendation based on genres, keywords, cast, and production companies
* 📚 Browse the complete movie collection
* ⚡ Fast and interactive Streamlit interface
* 📱 Clean and responsive UI

---

## 🧠 Machine Learning Approach

This project uses **Content-Based Filtering** to recommend movies.

The recommendation engine analyzes:

* Movie Genres
* Keywords
* Cast
* Production Companies
* Tags

These features are converted into numerical vectors using the **Bag of Words (BoW)** technique. Similarity between movies is then calculated using **Cosine Similarity**, enabling the application to recommend movies with similar content.

---

## 🛠️ Tech Stack

### Programming Language

* Python

### Machine Learning

* Scikit-learn
* Natural Language Processing (NLP)
* CountVectorizer
* Cosine Similarity

### Frontend

* Streamlit

### Data Processing

* Pandas
* NumPy

---

## 📸 Screenshots

### 🏠 Home Page

![Home](screenshots/home.png)

---

### 🎬 Movie Recommendations

![Recommendations](screenshots/recommendation.png)

---

### 📖 Movie Description

![Description](screenshots/description.png)

---

### 👥 Cast Information

![Cast](screenshots/cast.png)

---

### 📚 Browse All Movies

![All Movies](screenshots/all_movies.png)

---

## 🎥 Demo

Watch the demo video here:

https://youtu.be/0BJgu4qZqOM

---

## 🚀 Live Demo

https://movie-recommender-syst.streamlit.app/

---

## 📂 Project Structure

```text
Movie-Recommender-System/
│
├── main.py
├── requirements.txt
├── README.md
│
├── assets/
├── dataset/
├── models/
├── pages/
├── utils/
│
├── screenshots/
│   ├── home.png
│   ├── recommendation.png
│   ├── description.png
│   ├── cast.png
│   └── all_movies.png
│
└── ...
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/M-Hussain-IT/YOUR_REPOSITORY_NAME.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR_REPOSITORY_NAME
```

### 3. Create a Virtual Environment (Optional)

Windows

```bash
python -m venv venv
```

Activate

```bash
venv\Scripts\activate
```

---

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 5. Run the Application

```bash
streamlit run main.py
```

---

## 📈 How the Recommendation System Works

1. Load the movie dataset.
2. Combine important movie features into tags.
3. Convert text into vectors using **Bag of Words**.
4. Calculate similarity using **Cosine Similarity**.
5. Recommend the most similar movies to the selected movie.

---

## 📦 Requirements

* Python 3.9+
* Streamlit
* Pandas
* NumPy
* Scikit-learn

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

* 🎞️ Movie trailers
* ⭐ User ratings and reviews
* ❤️ Favorite movies list
* 🔐 User authentication
* 🌙 Dark mode
* 🎯 Personalized recommendations
* 🤝 Hybrid Recommendation System
* 🎤 Voice search
* 📱 Mobile-friendly improvements

---

## 👨‍💻 Author

**Muhammad Hussain**

BS Software Engineering Student

### Interests

* Artificial Intelligence
* Machine Learning
* Web Development
* Python
* MERN Stack

GitHub Profile:

https://github.com/M-Hussain-IT

---

## ⭐ Show Your Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. It helps support the project and motivates future improvements.

---

## 📄 License

This project is licensed under the MIT License.

You are free to use and modify this project for learning and educational purposes.
