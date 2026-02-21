🚀 AI-Powered Resume & Portfolio Builder
An intelligent, full-stack platform designed to help students transform raw technical project notes into professional, high-impact resume summaries. This project bridges a modern React frontend with a high-performance FastAPI backend, powered by Generative AI.



🌟 Key Features
AI Resume Tailor: Automatically refines project descriptions (e.g., "STM32 PID control") into professional, ATS-friendly bullet points.
Hybrid Fallback Logic: Implemented a fault-tolerant system that switches between Gemini 2.0-flash and Gemini 1.5-flash to manage API quotas and ensure high availability.
Asynchronous Processing: Built with FastAPI's async/await to handle AI latency without blocking server performance.
Professional UI: A clean, corporate-themed dashboard built with React and styled for an enterprise-grade feel.




🛠️ Technology Stack
Backend
Framework: FastAPI (Python 3.8+)
AI Engine: Google GenAI SDK (Gemini Models)
Server: Uvicorn (ASGI)
Environment Management: Python-Dotenv for secret management.


Frontend
Framework: React.js
Build Tool: Vite (for fast HMR)
HTTP Client: Axios

Styling: Custom CSS3 with modular architecture.



📂 Project Structure
Plaintext
.
├── backend/
│   ├── engine/
│   │   └── llm_handler.py    # AI logic & model fallback system
│   ├── main.py               # FastAPI entry point & CORS config
│   ├── .env.example          # Template for API credentials
│   └── requirements.txt      # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── services/
│   │   │   └── api.js        # Axios link to backend
│   │   └── App.jsx           # Main UI logic
│   └── package.json          # Node dependencies
└── README.md                 # Project documentation




🔐 Security & Configuration
This project follows industry-standard security practices. API Keys are NOT hardcoded. They are managed via environment variables and excluded from version control using .gitignore.

How to setup your API Key:
Obtain a free API Key from Google AI Studio.
Navigate to the backend/ folder.
Create a file named .env.
Add your key: GEMINI_API_KEY=your_key_here.




🚀 Installation & Setup
1. Backend (FastAPI)
Bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
# Ensure your .env file is created here
uvicorn main:app --reload


2. Frontend (React)
Bash
cd frontend
npm install
npm run dev
The application will be accessible at http://localhost:5173.

📝 Author
Syed Wajid Ali



📜 Acknowledgments
Special thanks to the IBM Internship mentors for providing the problem statement and the architectural guidance to build this Generative AI solution.