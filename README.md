# MoneyMentor — AI-Powered Personal Finance Advisor
University of Birmingham | Final Year BSc Dissertation Project  
Author: Mohammed Suhayl Dastager  
Email: dastagersuhayl@gmail.com  
LinkedIn: linkedin.com/in/suhayl-dastager  
GitHub: github.com/MSD786c  

---

## Overview

MoneyMentor is a cross-platform AI personal finance application that integrates budgeting, financial education, and predictive analytics into a single secure and intelligent system.  
Developed using Flutter, Flask, Firebase, and Gemini 1.5 (RAG), the platform delivers real-time budgeting insights, personalized financial guidance, and accurate short- and long-term forecasts through LSTM and Prophet models.

Its mission is to make financial decision-making more accessible, explainable, and data-driven by combining automation, learning, and compliance within a unified framework.

---

## Key Features

### Budget Tracking
- Track income and expenses in real time.  
- Visualize spending patterns through interactive graphs and savings estimators.  
- Automatically categorize transactions using AI-based parsing and classification.

### AI Financial Advisor (RAG + Gemini 1.5)
- Provides personalized financial advice based on live data and user context.  
- Integrates Retrieval-Augmented Generation (RAG) to ensure factual and compliant responses.  
- Performs regulatory compliance checks aligned with FCA, SEC, and ESMA standards.  
- Achieved 98% compliance and 95% personalization in benchmark evaluation.

### Predictive Analytics
- Short-term forecasting using LSTM with approximately 87% directional accuracy.  
- Long-term forecasting using Prophet (MAPE 0.22%, RMSE 0.0235).  
- Combines statistical and deep learning models to produce explainable financial predictions.

### Financial Literacy Center
- Interactive learning hub powered by the Investopedia API.  
- Provides in-context financial lessons and curated educational resources.  
- Supports adaptive, user-driven learning integrated into real-time budgeting activities.

### Security and Compliance
- Firebase Authentication and Firestore with AES-256 encryption.  
- GDPR and UAE PDPL compliant.  
- Role-based access control (RBAC) and session management for enhanced user safety.

---

## System Architecture

```
Flutter Frontend (Mobile UI)
       ↓
Flask Backend (AI Orchestration Layer)
       ↓
Firebase Firestore (Cloud Database)
       ↓
AI Modules:
  • RAG + Gemini 1.5 (Chatbot)
  • LSTM (Short-Term Forecasting)
  • Prophet (Long-Term Forecasting)
```

The system follows a modular service-oriented architecture, allowing independent scaling, maintainability, and seamless updates.

---

## Technology Stack

| Layer | Technologies |
|-------|---------------|
| Frontend | Flutter (Dart), fl_chart, Provider |
| Backend | Flask (Python), RESTful APIs |
| Database | Firebase Firestore |
| AI & ML | TensorFlow, Prophet, Gemini 1.5 API, RAG |
| APIs | Yahoo Finance, NewsAPI, Investopedia |
| DevOps | Docker, Git, CI/CD, Postman |
| Security | AES-256 Encryption, OAuth 2.0, JWT |

---

## Evaluation Summary

| Metric | Result |
|---------|---------|
| LSTM Forecast Accuracy | 87% directional precision |
| Prophet MAPE | 0.22% |
| Chatbot Compliance | 98% |
| User Survey (n=12) | 4.6/5 average satisfaction |
| API Latency | 1.3 seconds |
| Scalability | Tested for 50 concurrent users; supports horizontal scaling |

User feedback described the system as “intuitive, transparent, and similar to interacting with a human financial coach.”

---

## Comparative Innovation

| Feature | Mint | YNAB | PocketSmith | MoneyMentor |
|----------|------|------|--------------|--------------|
| AI Chatbot (RAG) | No | No | No | Yes |
| Predictive Forecasting | No | No | Basic | Advanced (LSTM + Prophet) |
| Compliance Layer | No | No | No | Yes |
| Financial Literacy Hub | No | Static | No | Interactive |
| Explainable AI | No | No | No | Yes |

MoneyMentor delivers a unified AI solution that bridges the gap between advisory, forecasting, and education—something no traditional personal finance app offers.

---

## Installation and Setup

### Prerequisites
- Python 3.10 or higher  
- Flutter SDK 3.7 or higher  
- Node.js 18 or higher  
- Firebase account and credentials  
- Gemini 1.5 API access  

### Setup Instructions
```bash
# Clone the repository
git clone https://github.com/MSD786c/MoneyMentor.git
cd MoneyMentor

# Backend Setup
cd backend
pip install -r requirements.txt
python app.py

# Frontend Setup
cd ../frontend
flutter pub get
flutter run
```

Before running the application, configure your Firebase and Gemini API credentials in the `.env` file.

---

## Project Management

- Methodology: Agile (Scrum, two-week sprints)  
- Tools: GitHub Projects, Google Sheets, Postman  
- Testing: PyTest, Flutter Widget Tests, Apache JMeter  
- Documentation: Markdown, Postman Collections  

Development was conducted using Agile methodology with continuous user feedback and iterative releases to ensure usability and system reliability.

---

## Evaluation and Testing

The system underwent multi-level testing including:
- Unit and integration tests covering all functional modules.  
- Peer reviews focusing on code readability, ethical compliance, and model transparency.  
- User testing sessions with 12 participants for real-world validation.  
- Performance and load testing using JMeter and Postman.

Key findings confirmed that the system meets or exceeds all core functional and non-functional requirements defined during planning.

---

## Future Roadmap

1. Multilingual and culturally aware financial modules (e.g., Zakat, SIPs).  
2. On-device federated learning for improved privacy and personalization.  
3. Gamified savings and social goal features to increase user engagement.  
4. Blockchain-based AI audit trail for explainable compliance tracking.  
5. Voice assistant integration for accessibility and inclusivity.  

---

## Academic Recognition

- Developed as a University of Birmingham Final-Year Dissertation (2024–2025).  
- Supervised by Dr. Niloofer Shanavas and Dr. Ahmad Kamel.  
- Featured in academic showcases for innovation in applied AI and explainable systems.  

---

## Contributing

Contributions are welcome.  
Please open an issue or submit a pull request with a detailed explanation of proposed enhancements, bug fixes, or documentation improvements.

---

## License

This project is licensed under the MIT License.  
You are free to use, modify, and distribute this work with attribution.

---

## Citation

If you wish to cite this work in academic research:

Dastager, M. S. (2025). *MoneyMentor: A Real-Time AI-Powered Financial Advisor with Budgeting and Predictive Analytics.* University of Birmingham, College of Engineering and Physical Sciences, School of Computer Science.

---

## Summary Statement

MoneyMentor demonstrates how ethical, explainable, and accessible AI can revolutionize personal finance.  
By combining real-time advisory, forecasting, and education under one secure, compliant system, it represents a forward-looking model for how AI can democratize financial intelligence and empower informed financial decision-making.
