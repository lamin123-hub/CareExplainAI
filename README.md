# 🩺 CareExplainAI

**Your Multilingual AI Healthcare Companion**

An award-winning AI application designed to make medical information more accessible to patients from diverse linguistic backgrounds.

## 1. Project Overview

Medical documents often contain complicated terminology that patients struggle to understand. This problem becomes even more significant for immigrants and individuals with limited English proficiency.

My team developed CareExplainAI during the Color Hacks × Northwestern NSBE Hackathon to address this communication barrier using artificial intelligence.

## 2. Key Features

- Medical document upload and analysis
- Plain-language explanations of medical information
- Multilingual translation, including Burmese and Nepali
- AI-powered conversational assistance
- Text-to-speech functionality
- Healthcare clinic locator

The application is intended to support healthcare understanding, not replace professional medical advice.

## 3. Technologies and Implementation

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Artificial Intelligence | Google Gemini API |
| Backend | Node.js, Express |
| Database | SQLite |
| Voice Playback | Web Speech API |
| Build Tool | Vite |

The system combines document processing, AI-generated explanations, translation, and conversational assistance within a unified interface.

## 4. My Contributions

As the team lead of a three-member development team, my responsibilities included:

- Designing the system architecture
- Developing backend workflows
- Integrating the Gemini API
- Implementing document parsing and structured prompts
- Coordinating development tasks and priorities

## 5. System Workflow

The following diagram illustrates the simplified workflow of CareExplainAI, from medical document upload to AI-powered patient assistance.

```mermaid
flowchart TD
    A[Patient uploads medical document] --> B[React + TypeScript Frontend]
    B --> C[Node.js + Express Backend]
    C --> D[Google Gemini API]
    D --> E[Simplified Medical Explanation]
    E --> F[Multilingual Translation]
    E --> G[AI Chat Assistant]
    E --> H[Text-to-Speech]
    classDef default fill:#e8f4fc,stroke:#3276b1,color:#172b4d
    classDef ai fill:#d9e9ff,stroke:#2563eb,color:#172b4d
    class D ai
```


## 6. Challenges and Lessons Learned

One of our biggest challenges was integrating multiple features within a limited hackathon timeframe.

We encountered issues involving overlapping audio playback, maintaining conversation context, and coordinating different application components.

This experience strengthened my understanding of full-stack development, AI integration, rapid prototyping, debugging, and collaborative software development.

## 7. Awards and Recognition

🏆 Best Social Good

🏆 Best Health Equity

🏆 Best Use of Gemini API

## 8. Project Demonstration

[View our project on Devpost](https://devpost.com/software/careexplainai)

## 9. Team and Credits

CareExplainAI was developed collaboratively by:

- La Min Aung
- Myat Min Htoo
- Shuvam Shrestha

[Original Repository](https://github.com/sahtserhs/CareExplainAI)

This repository is a fork of our collaborative hackathon project.
