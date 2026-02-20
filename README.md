# 🚀 AI Resume Job Matcher (n8n Agent)

An intelligent, fully automated job-matching agent built with **n8n**, **LLMs**, and a custom **JavaScript matching algorithm**. This project allows users to upload their resume and instantly receive a ranked list of job openings tailored precisely to their extracted skill set.

## ✨ Features
* **AI-Powered Resume Parsing:** Uses LangChain and an LLM to read PDF/DOCX resumes and extract the candidate's top 8 core skills.
* **Dynamic Job Searching:** Automatically constructs Boolean search queries to fetch real-time, active job listings via the JSearch API (Google Jobs).
* **Custom Scoring Algorithm:** A custom JavaScript module evaluates every job description, grades it against the applicant's resume, and sorts the results from highest to lowest match count.
* **Premium Frontend UI:** A sleek, dark-mode, glassmorphism web interface that communicates seamlessly with the n8n backend via webhooks.

## 🛠️ Tech Stack
* **Backend Pipeline:** [n8n](https://n8n.io/) (Workflow Automation)
* **AI Engine:** OpenRouter / LangChain (Structured Output Parsing)
* **Job Data API:** JSearch (via RapidAPI)
* **Frontend:** Vanilla HTML5, CSS3, JavaScript (Fetch API)
* **Hosting:** Docker (n8n Local/Cloud) & GitHub Pages (Frontend)

---

## ⚙️ How the Architecture Works

The backend is powered by a multi-step n8n workflow (`Resume job finding .json`) that acts as an autonomous agent:

1. **Webhook Trigger:** Listens for a POST request containing the resume file.
2. **Document Extraction:** Parses raw text from the uploaded PDF/Word document.
3. **LLM Chain:** Prompts the AI model to identify and extract technical skills, formatting the output strictly as JSON.
4. **API Integration:** Queries the JSearch API using a dynamically generated `OR` operator string (e.g., `Software Developer (Python OR React OR SQL)`).
5. **Code Node (Matching Engine):** Iterates through the API response, calculates a `matchCount` based on the candidate's skills, and sorts the array to ensure the most relevant jobs appear first.
6. **Webhook Response:** Returns the perfectly formatted, ranked JSON data back to the client UI.

---

## 🚀 How to Run This Project

If you want to deploy this workflow on your own machine, follow these steps:

### 1. Setup n8n
* Import the `Resume job finding .json` file into your n8n workspace.
* Add your OpenRouter (or OpenAI) API key to the LLM node.
* Add your RapidAPI key to the HTTP Request node (JSearch API).
* Activate the workflow and copy the **Production Webhook URL**.

### 2. Connect the Frontend
* Open the `index.html` file.
* Locate the `webhookUrl` variable in the JavaScript section.
* Paste your n8n Production Webhook URL into the variable. *(Note: If you are running n8n locally via Docker, you will need a tunneling tool like ngrok or zrok to expose your webhook to the internet).*
* Serve the HTML file using GitHub Pages, Vercel, or simply open it in your browser.

---

## 👨‍💻 About the Author

**Built by Rishi Dewangan** Passionate about Computer Science, Artificial Intelligence, Machine Learning, and building automated AI Agents. 

[LinkedIn: https://www.linkedin.com/in/rishi-dewangan-871399311/] 
