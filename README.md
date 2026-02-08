# Data Visualization MCQ Practice App 📊

A comprehensive, interactive **Streamlit-based** quiz platform designed to master Python Data Visualization libraries. Practice over **600+ MCQs** covering Matplotlib, Seaborn, Plotly, Dash, Bokeh, and Network Analysis.

[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Streamlit-ff4b4b)](#)
[![Language](https://img.shields.io/badge/Language-Python%203.10+-yellow)](#)
[![Database](https://img.shields.io/badge/Database-MongoDB%20Atlas-green)](#)
[![License](https://img.shields.io/badge/License-MIT-blue)](#)
[![Content](https://img.shields.io/badge/Questions-600%2B-orange)](#)

---

## Live App

[**🔗 Try the App Here**](https://dataviz-quiz.streamlit.app)
*(Replace with your actual Streamlit Cloud URL)*

---

## Features

- **Extensive Question Bank:** Access **15 Model Papers** with **40 MCQs** each.
- **Topic Coverage:**
	- 📉 **Matplotlib & Seaborn:** Static plotting, customization, and statistical graphs.
	- 📊 **Plotly & Bokeh:** Interactive visualizations and web-ready charts.
	- ⚡ **Dash:** Building analytical web applications and callbacks.
	- 🕸️ **Network Analysis:** Graph theory, NetworkX, and centrality measures.
- **Dynamic Loading:** Questions are fetched in real-time from **MongoDB Atlas**.
- **Instant Feedback:** Immediate validation of answers with correct option display.
- **Score Analysis:** Detailed performance breakdown at the end of every paper.
- **Shuffle Mode:** Randomize question order to prevent rote memorization.

---

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/dataviz-mcq-app.git
cd dataviz-mcq-app
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Setup MongoDB

1. Create a free **MongoDB Atlas** cluster.
2. Create a database named `DataVizQuiz` (or your preferred name) and a collection named `Papers`.
3. Import the generated JSON model papers into the collection.
4. Create a `.streamlit/secrets.toml` file in the root directory:

```toml
[mongo]
uri = "mongodb+srv://<username>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority"
db = "DataVizQuiz"
collection = "Papers"
```

---

## Usage

Run the app locally:

```bash
streamlit run app.py
```

The app will launch in your default browser at `http://localhost:8501`.

---

## Project Structure

```
dataviz-mcq-app/
├─ app.py                     # Main Streamlit application logic
├─ requirements.txt           # Dependencies (streamlit, pymongo, pandas, etc.)
├─ assets/                    # Images or static assets (optional)
├─ data/                      # JSON files (if keeping local backups)
├─ .streamlit/
│  └─ secrets.toml            # Database credentials (DO NOT COMMIT)
├─ README.md                  # Project documentation
└─ .gitignore                 # Git ignore rules
```

---

## Tech Stack

* **Frontend:** Streamlit
* **Backend/DB:** MongoDB Atlas
* **Logic:** Python (Pandas, PyMongo)

---

## Roadmap

* [ ] Add **Topic-wise filtering** (e.g., "Practice only Seaborn questions").
* [ ] Implement **User Authentication** to save progress.
* [ ] Add **Explanations** for complex code-based questions.
* [ ] Create a **Leaderboard** for high scores.

---

## License

MIT — see [LICENSE](LICENSE) for details.
