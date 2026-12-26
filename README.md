
# Scripty – AI-Based Multilingual Handwriting Learning Platform

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Python](https://img.shields.io/badge/Python-Backend-3776AB?logo=python)
![Flask](https://img.shields.io/badge/Flask-REST_API-black?logo=flask)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-CNN-orange)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)
![Vercel](https://img.shields.io/badge/Deployment-Vercel-black?logo=vercel)

## Overview

Scripty is an AI-powered multilingual handwriting recognition and language learning platform designed to help users learn, practice, and improve their handwriting through interactive exercises, intelligent character recognition, and personalized performance analysis.

The platform combines deep learning, computer vision, and full-stack web development to provide an interactive handwriting learning experience. Users can draw characters on a digital canvas, receive recognition feedback, track their progress, and identify characters that require additional practice.

## Live Demo

**Application:** https://scripty-beryl.vercel.app

**GitHub Repository:** https://github.com/pragathi2304/Scripty

## Key Features

- AI-powered handwritten character recognition using Convolutional Neural Networks (CNNs).
- Multilingual handwriting practice.
- Interactive digital handwriting canvas.
- Character prediction and model confidence scores.
- Handwriting stroke analysis.
- User registration and authentication.
- Individual practice history.
- Personalized performance dashboard.
- Character-wise accuracy analysis.
- Identification of weak characters.
- Recent performance and rolling accuracy trends.
- Rule-based personalized improvement suggestions.

## Supported Languages

| Language | Writing System |
|---|---|
| English | Latin |
| Hindi | Devanagari |
| Japanese | Hiragana |
| Korean | Hangul |
| Russian | Cyrillic |

## Problem Statement

Traditional language learning platforms primarily focus on vocabulary, pronunciation, reading, and grammar, with limited support for interactive handwriting practice.

Learners often lack immediate handwriting feedback, personalized performance insights, and structured methods for identifying weak characters across different writing systems.

Scripty addresses this problem by integrating AI-based handwriting recognition with interactive learning and performance analytics in a unified web application.

## Project Objectives

- Develop an interactive multilingual handwriting learning platform.
- Implement CNN-based handwritten character recognition.
- Provide immediate recognition feedback.
- Analyze handwriting practice and stroke-related metrics.
- Track individual learning progress.
- Identify weak characters and provide personalized improvement suggestions.
- Integrate machine learning models with a full-stack web application.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Python, Flask |
| Artificial Intelligence | Deep Learning, CNN |
| Computer Vision | Handwritten image preprocessing |
| Database | SQLite |
| Communication | REST APIs, JSON |
| Visualization | Performance dashboards and charts |
| Deployment | Vercel |
| Version Control | Git and GitHub |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Language and Character Selection]
    C --> D[Digital Handwriting Canvas]
    D --> E[Flask REST API]
    E --> F[Image Preprocessing]
    F --> G[Language-Specific CNN Model]
    G --> H[Character Prediction and Confidence]
    H --> I[Recognition Feedback]
    D --> J[Stroke Data]
    J --> K[Stroke Analysis]
    I --> L[Practice Records]
    K --> L
    L --> M[(SQLite Database)]
    M --> N[Performance Analysis]
    N --> O[Dashboard and History]
    O --> A
```

## Core Modules

### 1. User Authentication

Manages user registration and login, enabling individual practice history and personalized performance tracking.

### 2. Multilingual Learning

Allows users to select a supported language and practice characters associated with its writing system.

### 3. Interactive Handwriting Canvas

Provides a digital drawing interface for handwritten character input and stroke data collection.

### 4. AI Handwriting Recognition

Uses language-specific CNN models to classify handwritten character images.

The recognition workflow includes:

1. Capturing handwritten input.
2. Preprocessing the input image.
3. Selecting the appropriate language model.
4. Performing CNN inference.
5. Generating the predicted character.
6. Returning the prediction and confidence score.

### 5. Stroke Analysis

Analyzes handwriting-related characteristics, including:

- Stroke count
- Writing speed
- Stroke consistency

These metrics provide additional feedback alongside character recognition.

### 6. Performance Analytics

Provides insights into individual learning progress through:

- Overall practice accuracy
- Average prediction confidence
- Character-wise accuracy
- Recent performance trends
- Rolling accuracy
- Weak character identification

### 7. Personalized Recommendations

Uses rule-based analysis of practice performance to identify areas requiring improvement and suggest additional practice.

### 8. Practice History

Maintains individual handwriting practice records, allowing users to review their previous attempts and monitor progress over time.

## Machine Learning Methodology

Scripty uses Convolutional Neural Networks for handwritten character classification.

CNNs are suitable for handwriting recognition because they can learn spatial features such as edges, curves, shapes, and character patterns from image data.

The recognition pipeline follows these stages:

```text
Handwritten Input
        |
        v
Image Preprocessing
        |
        v
Language-Specific CNN Model
        |
        v
Character Classification
        |
        v
Prediction and Confidence Score
        |
        v
User Feedback
```

## Performance Analysis

The platform evaluates user practice performance using multiple metrics.

| Metric | Description |
|---|---|
| Practice Accuracy | Percentage of correctly recognized practice attempts |
| Average Confidence | Average confidence score generated by the recognition model |
| Character-wise Accuracy | Practice performance for individual characters |
| Stroke Count | Number of strokes recorded during handwriting |
| Stroke Consistency | Consistency of recorded handwriting strokes |
| Writing Speed | Speed-related handwriting measurement |
| Rolling Accuracy | Accuracy across a recent window of practice attempts |
| Weak Characters | Characters requiring additional practice |

Practice accuracy and prediction confidence are distinct metrics and should not be interpreted as independently validated model test accuracy.

## Repository Structure

```text
Scripty/
│
├── ai-handwriting-backend/
│   └── Backend, recognition and API components
│
├── ai-handwriting-frontend/
│   └── Frontend and user interface components
│
├── History.jsx
├── .gitignore
└── README.md
```

## API Overview

The frontend communicates with the Flask backend through REST APIs.

The backend supports operations related to:

- Language and character information
- Handwritten character recognition
- User authentication
- Practice record management
- Performance analytics

Known recognition-related endpoints include:

| Endpoint | Purpose |
|---|---|
| `/languages` | Retrieves supported language and character information |
| `/recognize` | Processes handwritten input and returns recognition results |

## Getting Started

### Prerequisites

- Python
- Node.js
- npm
- Git
- Required Python dependencies
- Trained model files required by the backend

### 1. Clone the Repository

```bash
git clone https://github.com/pragathi2304/Scripty.git
cd Scripty
```

### 2. Backend Setup

```bash
cd ai-handwriting-backend
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

Install the required backend dependencies and ensure that the trained model files and character mappings are available.

Start the Flask application:

```bash
python app.py
```

### 3. Frontend Setup

Open another terminal:

```bash
cd ai-handwriting-frontend
npm install
```

Configure the backend API URL according to the frontend configuration.

Use the development script defined in the frontend's `package.json` to start the application.

## Applications

- AI-assisted language learning
- Multilingual handwriting education
- Interactive digital learning platforms
- Handwritten character recognition
- Personalized educational analytics
- Computer vision and deep learning research
- Educational technology applications

## Future Enhancements

- Expand support to additional languages and writing systems.
- Introduce word-level and sentence-level handwriting recognition.
- Improve recognition robustness across different handwriting styles.
- Implement advanced stroke-order validation.
- Introduce adaptive learning paths.
- Add gamification and achievement tracking.
- Develop a dedicated mobile application.
- Explore offline handwriting recognition.
- Improve model evaluation and benchmarking.
- Enhance accessibility and multilingual user interfaces.

## Research and Academic Background

Scripty was developed as an academic major project exploring the integration of artificial intelligence, multilingual handwriting recognition, computer vision, full-stack development, and personalized learning analytics.

The project demonstrates how deep learning can be applied to interactive educational applications.

## Developer

**Pragathi N**

- Artificial Intelligence and Machine Learning
- Machine Learning and Deep Learning
- Computer Vision
- Full-Stack AI Application Development

GitHub: https://github.com/pragathi2304

## Contributions

Suggestions, bug reports, and improvement ideas are welcome through GitHub Issues.

## License

A software license has not yet been specified in this repository.

## Acknowledgements

Special thanks to the project guide, project team members, faculty members, and the open-source community for their guidance and support throughout the development of this project.

---

**Scripty — Learn, Write, Recognize and Improve with AI.**
