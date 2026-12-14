# 🤖 Agentic AI Research Assistant

### Multi-Step Web Research and AI Report Generation

**Developed by Salman Shamim**

An AI-powered research assistant that plans search queries, gathers information from web sources, analyzes evidence, and generates structured research reports with source links.

## 📌 Project Overview

This project uses an agentic AI workflow to automate research tasks. It combines Large Language Models (LLMs) with web search to collect and analyze information from multiple sources.

The application uses Groq and Llama for AI-powered query planning and report generation, while Tavily retrieves relevant web information.

## ✨ Key Features

- Generate research queries automatically.
- Search multiple web sources using Tavily.
- Collect and analyze relevant information.
- Remove duplicate search results.
- Generate structured research reports.
- Display source excerpts and links.
- Download reports in Markdown format.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core development |
| Streamlit | Web interface |
| Groq API | LLM integration |
| Llama | AI reasoning and generation |
| Tavily | Web search |
| python-dotenv | API configuration |

## ⚙️ How It Works

1. User enters a research question.
2. LLM generates focused search queries.
3. Tavily retrieves relevant web sources.
4. The application analyzes the collected information.
5. LLM generates a structured research report.
6. User reviews source links and downloads the report.

## 📂 Project Structure

```text
Agentic-AI-Research-Assistant/
│
├── app.py
├── research_agent.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 🚀 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/Agentic-AI-Research-Assistant.git
cd Agentic-AI-Research-Assistant
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure API keys**

Create a `.env` file and add your API keys:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Never upload your actual API keys to GitHub.

**5. Run the application**

```bash
streamlit run app.py
```

## 💬 Example Research Questions

- What are the applications of AI agents in education?
- How is Generative AI transforming businesses?
- What are the benefits of renewable energy?
- What are the latest developments in Large Language Models?

## 🔮 Future Improvements

- LangGraph-based agent workflows.
- Research history and conversation memory.
- Advanced source ranking.
- PDF report generation.
- Automated citation verification.
- Multi-agent collaboration.

## ⚠️ Limitations

AI-generated research can contain inaccurate or incomplete information. Always verify important claims using the original linked sources.

## 👨‍💻 Developer

**Salman Shamim**

Interested in Generative AI, Agentic AI, Large Language Models, and AI Engineering.

---

⭐ If you find this project interesting, consider giving the repository a star.
