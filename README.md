🍽️ Conversational Restaurant Recommendation System

An AI-powered conversational restaurant recommendation system that understands user preferences through multi-turn conversations and recommends restaurants based on cuisine, location, budget, and rating.

The system combines Large Language Models (LLMs), Natural Language Processing (NLP), Reinforcement Learning, and recommendation techniques to provide an interactive restaurant discovery experience.

🚀 Technologies Used

Programming Language: Python

LLM: LLaMA 3.1 8B Instruct (4-bit quantization)

Text Encoder: T5-small

Deep Learning: PyTorch

NLP: Hugging Face Transformers

Recommendation Model: Factorization Machine

Reinforcement Learning: Policy Network with reward-based training

Dataset: Yelp Academic Dataset

Backend: Flask

Frontend: HTML, CSS, JavaScript

Deployment/Tunneling: Google Colab and ngrok

✨ Key Features

1. Conversational Preference Extraction

Understands natural language user queries.

Extracts restaurant preferences using LLaMA 3.1.

Tracks four important slots:

Food category

City

Budget

Minimum rating

Updates preferences when users change or correct their requirements.

2. Multi-Turn Dialogue Management

Maintains conversation context across multiple turns.

Identifies missing user preferences.

Decides which question to ask next.

Supports five possible actions:

Ask category

Ask city

Ask price

Ask rating

Recommend restaurants

3. Reinforcement Learning-Based Policy Network

Uses a T5-small encoder to represent dialogue states.

Uses a neural network to predict the next dialogue action.

Trains the policy using reward-based learning.

Uses rewards and penalties to encourage appropriate dialogue actions.

4. Restaurant Recommendation

Uses restaurant information from the Yelp dataset.

Generates restaurant representations using T5 embeddings.

Incorporates price and rating information.

Implements a Factorization Machine-based scoring model.

Retrieves up to five restaurants matching user preferences.

5. Interactive Chat Interface

Built using Flask, HTML, CSS, and JavaScript.

Supports multi-turn conversations.

Displays recommended restaurants in cards.

Includes a new-chat option to reset conversation preferences.

🧠 System Workflow

User enters a natural language query.

LLaMA 3.1 extracts relevant preferences.

The dialogue state is updated with the extracted information.

The Policy Network predicts the next dialogue action.

The system asks for missing preferences when necessary.

Once sufficient preferences are available, the recommendation component retrieves matching restaurants.

The top restaurant recommendations are displayed to the user.

📊 Dataset

Yelp Academic Dataset

The project uses restaurant information from the Yelp dataset, including:

Restaurant name

City

Categories

Price range

Star ratings

Dataset: https://www.yelp.com/dataset

🛠️ Installation and Setup

This project was developed using Google Colab.

Prerequisites

Google account

Hugging Face account with access to LLaMA 3.1 8B Instruct

Kaggle account

Hugging Face access token

ngrok account and authentication token

Steps to Run

Clone or download this repository.

Open the .ipynb notebook in Google Colab.

Configure your Kaggle API credentials to download the Yelp dataset.

Configure your Hugging Face authentication securely.

Run the notebook cells in sequence.

Configure ngrok authentication for the Flask interface.

Open the generated public URL to interact with the chatbot.

📁 Repository Structure

Conversational-Restaurant-Recommendation-System/
│
├── Conversational_Restaurant_Recommendation_System.ipynb
│
└── README.md

🔮 Future Improvements

Improve recommendation accuracy through proper model training.

Incorporate user feedback into the recommendation process.

Improve dialogue state tracking and preference correction.

Add more restaurant attributes and recommendation filters.

Deploy the application as a standalone web application.

👩‍💻 Author
