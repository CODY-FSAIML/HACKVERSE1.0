# 🏛️ AI-Powered Multilingual Legal Aid Platform for Rural India

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![React](https://img.shields.io/badge/React-18.0+-blue.svg)](https://reactjs.org/)
[![Contributors](https://img.shields.io/github/contributors/CODY-FSAIML/HACKVERSE1.0.svg)](https://github.com/CODY-FSAIML/HACKVERSE1.0/graphs/contributors)

## 📋 Project Overview

The AI-Powered Multilingual Legal Aid Platform is designed to bridge the justice gap in rural India by providing accessible legal assistance through AI-driven chatbots, document analysis, and multilingual support. This platform empowers citizens with limited legal knowledge to understand their rights, access legal resources, and receive preliminary legal guidance.

### 🎯 Key Features
- **Multilingual Support**: Available in Hindi, Tamil, Telugu, Bengali, Marathi, and English
- **AI Legal Chatbot**: Intelligent conversational assistant for legal queries
- **Document Analysis**: AI-powered legal document review and summarization
- **Legal Resource Library**: Curated collection of legal information and templates
- **Offline Capability**: Works in low-connectivity areas
- **Voice Interface**: Audio input/output for non-literate users
- **Legal Case Tracking**: Monitor case status and important deadlines

## 🛠️ Tech Stack

### Frontend
- **React.js** (18.0+) - User interface framework
- **Material-UI** - Component library for responsive design
- **Redux Toolkit** - State management
- **Axios** - HTTP client for API calls
- **React Speech Kit** - Voice interface integration
- **PWA** - Progressive Web App for offline functionality

### Backend
- **Python** (3.8+) - Backend programming language
- **FastAPI** - High-performance web framework
- **SQLAlchemy** - Object-relational mapping
- **PostgreSQL** - Primary database
- **Redis** - Caching and session management
- **Celery** - Asynchronous task processing

### AI/ML Stack
- **Transformers** (Hugging Face) - Natural language processing
- **spaCy** - Advanced NLP library
- **LangChain** - LLM application framework
- **OpenAI API** / **Google Gemini** - Large language models
- **Sentence Transformers** - Semantic text embeddings
- **FAISS** - Vector similarity search

### DevOps & Deployment
- **Docker** - Containerization
- **Docker Compose** - Multi-container deployment
- **Nginx** - Web server and reverse proxy
- **GitHub Actions** - CI/CD pipeline
- **AWS** / **Google Cloud** - Cloud deployment

## 📁 Folder Structure

```
HACKVERSE1.0/
├── frontend/                     # React.js frontend application
│   ├── public/
│   ├── src/
│   │   ├── components/           # Reusable UI components
│   │   ├── pages/               # Page components
│   │   ├── services/            # API service functions
│   │   ├── store/               # Redux store and slices
│   │   ├── utils/               # Utility functions
│   │   ├── assets/              # Images, icons, translations
│   │   └── App.js               # Main application component
│   ├── package.json
│   └── README.md
├── backend/                      # FastAPI backend application
│   ├── app/
│   │   ├── api/                 # API route definitions
│   │   ├── core/                # Core functionality
│   │   ├── models/              # Database models
│   │   ├── services/            # Business logic services
│   │   ├── utils/               # Utility functions
│   │   └── main.py              # FastAPI application entry
│   ├── alembic/                 # Database migrations
│   ├── requirements.txt
│   └── Dockerfile
├── ai-models/                    # AI/ML model implementations
│   ├── chatbot/                 # Legal chatbot logic
│   ├── document_analysis/       # Document processing
│   ├── translation/             # Language translation
│   ├── embeddings/              # Text embeddings
│   └── training/                # Model training scripts
├── data/                        # Data files and datasets
│   ├── legal_corpus/            # Legal text corpus
│   ├── translations/            # Translation datasets
│   └── templates/               # Legal document templates
├── scripts/                     # Utility and deployment scripts
│   ├── deploy.sh
│   ├── backup.sh
│   └── setup.sh
├── docs/                        # Documentation
│   ├── api/                     # API documentation
│   ├── user-guide/              # User guides
│   └── deployment/              # Deployment guides
├── docker-compose.yml           # Docker composition
├── .github/
│   └── workflows/               # GitHub Actions workflows
├── .gitignore
├── LICENSE
└── README.md                    # This file
```

## 🚀 Setup Instructions

### Prerequisites
- **Python 3.8+**
- **Node.js 16+** and **npm**
- **Docker** and **Docker Compose**
- **PostgreSQL** (if running locally)
- **Redis** (if running locally)

### 1. Clone the Repository
```bash
git clone https://github.com/CODY-FSAIML/HACKVERSE1.0.git
cd HACKVERSE1.0
```

### 2. Environment Setup

#### Backend Setup
```bash
cd backend
python -m venv venv

# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

#### Frontend Setup
```bash
cd frontend
npm install
```

### 3. Environment Variables
Create `.env` files in both `backend/` and `frontend/` directories:

**Backend `.env`:**
```env
DATABASE_URL=postgresql://username:password@localhost:5432/legal_aid_db
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=your_openai_api_key
SECRET_KEY=your_secret_key
JWT_SECRET_KEY=your_jwt_secret
ENVIRONMENT=development
```

**Frontend `.env`:**
```env
REACT_APP_API_BASE_URL=http://localhost:8000/api
REACT_APP_ENVIRONMENT=development
```

### 4. Database Setup
```bash
# Run PostgreSQL migrations
cd backend
alembic upgrade head

# Seed initial data
python scripts/seed_data.py
```

### 5. Running with Docker (Recommended)
```bash
# Build and run all services
docker-compose up --build

# Run in detached mode
docker-compose up -d
```

### 6. Manual Development Setup

#### Start Backend
```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

#### Start Frontend
```bash
cd frontend
npm start
```

#### Start AI Services
```bash
cd ai-models
python -m chatbot.main
```

### 7. Access the Application
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs

## 💡 Example Usage

### 1. Legal Query Chatbot
```javascript
// Frontend example - Legal query
const queryLegalBot = async (question, language = 'en') => {
  const response = await axios.post('/api/chatbot/query', {
    question: "मेरे पड़ोसी ने मेरी जमीन पर कब्जा कर लिया है। मैं क्या कर सकता हूं?",
    language: 'hi',
    context: 'property_dispute'
  });
  
  return response.data.answer;
};
```

### 2. Document Analysis
```python
# Backend example - Document analysis
from app.services.document_analyzer import analyze_legal_document

# Analyze uploaded legal document
analysis = await analyze_legal_document(
    file_content=document_bytes,
    document_type="rental_agreement",
    language="hi"
)

print(f"Document Type: {analysis.document_type}")
print(f"Key Points: {analysis.key_points}")
print(f"Potential Issues: {analysis.issues}")
print(f"Recommendations: {analysis.recommendations}")
```

### 3. Voice Interface
```javascript
// Frontend example - Voice query
import { useSpeechSynthesis, useSpeechRecognition } from 'react-speech-kit';

const VoiceLegalAssistant = () => {
  const { speak } = useSpeechSynthesis();
  const { listen, listening, stop } = useSpeechRecognition({
    onResult: async (result) => {
      const answer = await queryLegalBot(result, 'hi');
      speak({ text: answer, voice: voices.find(v => v.lang === 'hi-IN') });
    }
  });
  
  return (
    <button onClick={listening ? stop : listen}>
      {listening ? 'बोलना बंद करें' : 'अपना सवाल पूछें'}
    </button>
  );
};
```

### 4. Multilingual Translation
```python
# Backend example - Translation service
from app.services.translator import translate_text

# Translate legal content
translated_content = await translate_text(
    text="You have the right to legal representation",
    source_language="en",
    target_language="hi"
)

print(translated_content)  # "आपको कानूनी प्रतिनिधित्व का अधिकार है"
```

## 🤝 Contributing Guidelines

We welcome contributions from the community! Please follow these guidelines:

### 1. Fork and Clone
```bash
# Fork the repository on GitHub
git clone https://github.com/YOUR_USERNAME/HACKVERSE1.0.git
cd HACKVERSE1.0
git remote add upstream https://github.com/CODY-FSAIML/HACKVERSE1.0.git
```

### 2. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 3. Development Standards

#### Code Style
- **Python**: Follow PEP 8, use `black` formatter
- **JavaScript**: Use ESLint and Prettier
- **Documentation**: Update relevant docs for any changes

#### Commit Messages
Use conventional commit format:
```
feat: add voice interface for legal queries
fix: resolve translation accuracy issues
docs: update API documentation
test: add unit tests for document analysis
```

#### Testing
```bash
# Backend tests
cd backend
pytest tests/ -v --cov=app

# Frontend tests
cd frontend
npm test -- --coverage
```

### 4. Pull Request Process
1. Ensure all tests pass
2. Update documentation
3. Squash commits if necessary
4. Create detailed PR description
5. Link related issues

### 5. Code Review
- All PRs require at least 2 approvals
- Address all review comments
- Maintain backward compatibility
- Ensure security best practices

### 6. Areas for Contribution
- **🌐 Localization**: Add support for more Indian languages
- **🤖 AI Models**: Improve legal reasoning capabilities
- **📱 Mobile**: React Native mobile application
- **♿ Accessibility**: Enhance accessibility features
- **📊 Analytics**: Legal insights and reporting
- **🔒 Security**: Security audits and improvements
- **📖 Documentation**: User guides and tutorials
- **🧪 Testing**: Increase test coverage

## 📞 Support & Contact

- **GitHub Issues**: [Report bugs or request features](https://github.com/CODY-FSAIML/HACKVERSE1.0/issues)
- **Discussions**: [Community discussions](https://github.com/CODY-FSAIML/HACKVERSE1.0/discussions)
- **Email**: legal-aid-support@example.com
- **Documentation**: [Full documentation](https://docs.example.com)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Ghost Protocol Team** - Core development team
- **HACKVERSE 1.0** - Hackathon platform
- **Legal Aid Organizations** - Domain expertise and guidance
- **Open Source Community** - Tools and libraries used

## 🚨 Disclaimer

*This platform provides general legal information and should not be considered as professional legal advice. For specific legal matters, please consult with qualified legal professionals.*

---

**Built with ❤️ for Rural India by the Ghost Protocol Team**
