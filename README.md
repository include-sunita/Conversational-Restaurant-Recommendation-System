# 🍽️ Conversational AI-Powered Restaurant Recommendation System

An intelligent, LLM-powered conversational restaurant recommendation system that understands user preferences through multi-turn conversations and generates personalized restaurant recommendations based on cuisine, location, budget, and minimum rating.

Unlike traditional restaurant recommendation systems that primarily depend on static filters or predefined user preferences, this project introduces a conversational approach in which users can naturally express, update, and refine their requirements.

The system combines **Artificial Intelligence (AI), Machine Learning (ML), Deep Learning, Natural Language Processing (NLP), Large Language Models (LLMs), and Reinforcement Learning** to provide an interactive restaurant discovery experience.

The architecture integrates LLaMA 3.1 for conversational preference extraction, T5-Small for dialogue-state representation, a Reinforcement Learning-based Policy Network for next-action prediction, and a Factorization Machine for personalized restaurant ranking.

---

## 🚀 1. Problem Statement

Traditional restaurant discovery systems generally require users to manually select filters such as cuisine, location, price range, and rating.

However, real users often express their preferences conversationally and may change their requirements during the search process.

For example:

- "I want to find an Italian restaurant in New York."
- "My budget is around $30."
- "Actually, show me restaurants with at least a 4-star rating."
- "Can you suggest five options?"

A traditional filter-based system may require users to repeatedly modify multiple filters.

This project addresses this limitation by introducing a conversational recommendation system that:

- Understands natural language queries.
- Extracts relevant user preferences.
- Maintains context across multiple conversation turns.
- Identifies missing information and asks relevant follow-up questions.
- Dynamically updates preferences when users change their requirements.
- Generates personalized restaurant recommendations.

---

## 🔍 2. Traditional vs. Conversational Recommendation Systems

| Traditional Recommendation System | Proposed Conversational System |
|---|---|
| Relies on static filters | Understands natural language queries |
| Requires manual preference selection | Automatically extracts preferences |
| Limited interaction between user and system | Supports multi-turn conversations |
| Users manually modify filters | Updates preferences through conversation |
| Usually follows predefined filtering or ranking logic | Uses an RL-based policy for dialogue decisions |
| May not maintain conversational context | Maintains dialogue state across turns |

### Traditional recommendation approaches

**1. Content-Based Filtering**

Recommends restaurants based on similarities between restaurant attributes and user preferences, such as cuisine, price, and location.

**2. Collaborative Filtering**

Uses similarities between users or their historical preferences to generate recommendations.

**3. Filter-Based Recommendation**

Retrieves restaurants using manually selected conditions such as city, cuisine, price, and rating.

### Proposed approach

This project combines conversational preference extraction, reinforcement learning-based dialogue management, and a machine learning-based recommendation model.

The objective is to make restaurant discovery more interactive and flexible rather than relying entirely on manual filtering.

*Note: These are conceptual comparisons of recommendation approaches, not results from a controlled benchmark against separately implemented baseline systems.*

---

## 🏗️ 3. Full System Architecture

The system follows a modular architecture consisting of five major components:

1. Frontend and user interaction layer.
2. Backend and conversation management layer.
3. LLM-based preference extraction.
4. Reinforcement Learning-based dialogue management.
5. Restaurant recommendation and ranking engine.

### Architecture Diagram

```mermaid
flowchart TD
    A["User"] --> B["Frontend: HTML, CSS, JavaScript"]
    B --> C["Flask REST Backend"]

    C --> D["LLaMA 3.1 8B Instruct"]
    D --> E["Preference Extraction"]

    E --> F["Dialogue State Tracker"]
    F --> G["Category, City, Budget, Rating"]

    G --> H["T5-Small Encoder"]
    H --> I["Dialogue State Representation"]

    I --> J["RL Policy Network"]
    J --> K{"Next Action Prediction"}

    K -->|Missing Information| L["Generate Follow-up Question"]
    L --> B

    K -->|Sufficient Information| M["Recommendation Engine"]

    N["Yelp Dataset"] --> O["Restaurant Data"]
    O --> P["T5 Embeddings"]
    P --> Q["Factorization Machine"]
    G --> Q

    Q --> R["Restaurant Scoring and Ranking"]
    R --> S["Top-5 Recommendations"]
    S --> B
```

### Component-wise architecture

**A. Frontend Layer**

Technologies: HTML, CSS, JavaScript.

Responsibilities:
- Accepts natural language queries from users.
- Displays conversational messages.
- Shows follow-up questions.
- Displays restaurant recommendations in cards.
- Provides a new-chat option to reset conversation preferences.

**B. Backend Layer**

Technology: Python, Flask.

Responsibilities:
- Handles frontend requests through backend endpoints.
- Coordinates communication between the different AI components.
- Maintains conversation state.
- Processes user messages.
- Returns responses and restaurant recommendations to the frontend.

**C. LLM-Based Preference Extraction**

Model: LLaMA 3.1 8B Instruct (4-bit quantization).

Responsibilities:
- Understands natural language queries.
- Extracts restaurant-related preferences.
- Identifies changes in previously provided preferences.
- Updates the conversation state.

The system tracks four important preference slots:

1. Food category
2. City
3. Budget
4. Minimum rating

**D. Dialogue Management Layer**

Technologies: T5-Small, PyTorch, Reinforcement Learning.

Responsibilities:
- Converts dialogue states into contextual representations using T5-Small.
- Identifies missing preferences.
- Predicts the next appropriate conversational action.
- Decides whether to ask a follow-up question or proceed with recommendations.

The Policy Network supports five actions:

1. Ask category
2. Ask city
3. Ask price
4. Ask rating
5. Recommend restaurants

**E. Recommendation Layer**

Technologies: T5 Embeddings, Factorization Machines.

Responsibilities:
- Processes restaurant information from the Yelp dataset.
- Generates restaurant representations using T5 embeddings.
- Incorporates relevant restaurant attributes such as price and rating.
- Uses a Factorization Machine-based scoring model.
- Ranks matching restaurants and retrieves up to five recommendations.

---

## 🛠️ 4. Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Large Language Model | LLaMA 3.1 8B Instruct |
| Model Optimization | 4-bit Quantization |
| Text Encoder | T5-Small |
| Deep Learning Framework | PyTorch |
| NLP Framework | Hugging Face Transformers |
| Recommendation Model | Factorization Machine |
| Reinforcement Learning | Policy Network, Reward-Based Training |
| Backend | Flask |
| Frontend | HTML, CSS, JavaScript |
| Dataset | Yelp Academic Dataset |
| Development Environment | Google Colab |
| Tunneling | ngrok |

---

## ⚙️ 5. Detailed Working of the System

### 5.1 Conversational Preference Extraction

The system uses LLaMA 3.1 8B Instruct to understand user messages and extract relevant restaurant preferences.

It maintains four dialogue slots:

- Food category
- City
- Budget
- Minimum rating

For example:

User: "I want an Italian restaurant in New York."

Extracted preferences:

- Category: Italian
- City: New York
- Budget: Missing
- Rating: Missing

When users modify their requirements, the system updates the corresponding preference instead of treating every message as a completely new search.

### 5.2 Multi-Turn Dialogue Management

The system maintains conversation context across multiple interactions.

It checks which preference slots are still missing and uses the dialogue management component to determine the next action.

For example:

User: "Find me an Italian restaurant in New York."

System: "What is your approximate budget?"

User: "Around $30."

System: "What minimum rating would you prefer?"

User: "At least 4 stars."

The system continues collecting information until it has sufficient preferences to generate recommendations.

### 5.3 Reinforcement Learning-Based Policy Network

The dialogue management component uses a T5-Small encoder to represent the current dialogue state.

The encoded representation is passed to a neural network-based Policy Network that predicts the next conversational action.

The policy supports five possible actions:

- Ask category
- Ask city
- Ask price
- Ask rating
- Recommend restaurants

The policy is trained using a reward-based learning approach, where rewards and penalties encourage appropriate conversational decisions.

### 5.4 Restaurant Recommendation Engine

The recommendation engine uses restaurant information from the Yelp Academic Dataset.

The pipeline consists of:

1. Processing restaurant information.
2. Generating restaurant representations using T5 embeddings.
3. Incorporating price and rating information.
4. Applying a Factorization Machine-based scoring model.
5. Ranking matching restaurants.
6. Retrieving the Top-5 recommendations.

### 5.5 Interactive Chat Interface

The frontend is implemented using HTML, CSS, and JavaScript, while Flask handles backend communication.

Features include:

- Interactive chat interface.
- Multi-turn conversations.
- Dynamic preference updates.
- Restaurant recommendation cards.
- New-chat functionality.

---

## 🔄 6. End-to-End System Workflow

The complete execution pipeline follows these steps:

1. **User Input:** The user enters a natural language restaurant query.

2. **Preference Extraction:** LLaMA 3.1 processes the query and extracts relevant preferences.

3. **Dialogue State Update:** The extracted information updates the four preference slots.

4. **State Representation:** T5-Small generates a contextual representation of the dialogue state.

5. **Action Prediction:** The Policy Network predicts the next conversational action.

6. **Follow-up Interaction:** If some preferences are missing, the system asks the user for the required information.

7. **Recommendation Generation:** Once sufficient information is available, the recommendation engine processes the preferences.

8. **Restaurant Ranking:** The Factorization Machine scores and ranks matching restaurants.

9. **Final Output:** The system displays up to five personalized restaurant recommendations.

---

## ⚖️ 7. Engineering Decisions and Trade-offs

An important part of this project was choosing appropriate models and components while balancing computational requirements, implementation complexity, and recommendation quality.

### 7.1 LLaMA 3.1 with 4-bit Quantization vs. a Smaller Language Model

**Decision:** Used LLaMA 3.1 8B Instruct with 4-bit quantization.

**Reasoning:**
- Larger language models can provide stronger natural language understanding and handle varied user queries.
- Quantization reduces model memory requirements.
- It makes running the model in a resource-constrained environment more practical.

**Trade-off:**
- Quantization reduces memory consumption but can affect model output quality.
- An 8B model still requires significant computational resources compared with smaller models.
- Inference latency can remain a concern.

### 7.2 LLM-Based Preference Extraction vs. Traditional Rule-Based Extraction

**Decision:** Used LLaMA 3.1 for extracting preferences from natural language.

**Reasoning:**
- Rule-based extraction requires predefined patterns and conditions.
- Natural language queries can have different sentence structures.
- An LLM can handle more flexible user expressions and preference corrections.

**Trade-off:**
- LLM-based extraction is computationally more expensive.
- Responses can occasionally be inconsistent or incorrect.
- Rule-based extraction is generally simpler and more predictable for predefined input formats.

### 7.3 Reinforcement Learning-Based Dialogue Management vs. Fixed Rule-Based Dialogue

**Decision:** Used a T5-Small encoder and a Policy Network for next-action prediction.

**Reasoning:**
- A fixed rule-based system follows predefined question sequences.
- An RL-based policy can learn to select actions based on the current dialogue state.
- This provides a more flexible approach to multi-turn interactions.

**Trade-off:**
- Policy training and reward design introduce additional complexity.
- A rule-based approach is easier to implement and debug.
- RL-based dialogue management requires careful evaluation to ensure appropriate action selection.

### 7.4 Factorization Machines vs. More Complex Recommendation Models

**Decision:** Used Factorization Machines for restaurant scoring.

**Reasoning:**
- Factorization Machines can model interactions between different features.
- They are suitable for combining multiple restaurant attributes.
- They provide a relatively lightweight alternative to more complex deep recommendation architectures.

**Trade-off:**
- More complex deep learning recommendation models may capture richer nonlinear relationships.
- Factorization Machines depend on appropriate feature representation and model training.
- Recommendation quality depends on the available dataset and feature coverage.

### 7.5 Modular Architecture vs. A Single End-to-End Model

**Decision:** Separated preference extraction, dialogue management, and recommendation into individual components.

**Reasoning:**
- Each component has a clearly defined responsibility.
- Individual modules can be developed and evaluated separately.
- Different models can be replaced without redesigning the entire system.

**Trade-off:**
- Multiple components introduce additional integration complexity.
- Communication between modules can increase overall processing time.
- Debugging the complete pipeline requires understanding interactions between components.

### 7.6 Google Colab and ngrok vs. Dedicated Cloud Deployment

**Decision:** Used Google Colab for development and ngrok to expose the Flask application.

**Reasoning:**
- Provides an accessible development environment.
- Avoids the need to configure dedicated infrastructure initially.
- Makes it easier to demonstrate the application.

**Trade-off:**
- Colab sessions are temporary.
- ngrok URLs and tunnel availability can change.
- This setup is suitable for prototyping rather than reliable production deployment.

---

## 📊 8. Dataset

**Yelp Academic Dataset**

The project uses restaurant information from the Yelp dataset, including:

- Restaurant name
- City
- Categories
- Price range
- Star ratings

Dataset: https://www.yelp.com/dataset

The dataset provides restaurant information used by the recommendation engine to identify and rank relevant options.

---

## 🖥️ 9. Installation and Setup

The project was developed using Google Colab.

### Prerequisites

- Google account
- Hugging Face account with access to LLaMA 3.1 8B Instruct
- Kaggle account
- Hugging Face access token
- ngrok account and authentication token

### Steps to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Configure Kaggle API credentials to download the Yelp dataset.
4. Configure Hugging Face authentication securely.
5. Run the notebook cells in sequence.
6. Configure ngrok authentication for the Flask interface.
7. Open the generated public URL to interact with the chatbot.

---

## 📁 10. Repository Structure

```text
Conversational-Restaurant-Recommendation-System/
│
├── Conversational_Restaurant_Recommendation_System.ipynb
│
└── README.md
```

---

## 🚧 11. Limitations

- The current application relies on the Yelp dataset and its available restaurant information.
- LLM inference can introduce computational overhead and latency.
- Recommendation quality depends on feature representation and model training.
- The current deployment setup is intended for demonstration and experimentation.
- The dialogue policy requires further evaluation across diverse conversational scenarios.

---

## 🔮 12. Future Improvements

- Improve recommendation accuracy through more extensive model training and evaluation.
- Incorporate user feedback into the recommendation process.
- Improve dialogue state tracking and preference correction.
- Introduce RAG to support knowledge-grounded restaurant information retrieval.
- Explore agentic workflows for more advanced conversational interactions.
- Add more restaurant attributes and recommendation filters.
- Evaluate LLM output quality and reduce incorrect preference extraction.
- Deploy the application as a standalone web application using scalable cloud infrastructure.

---

## 🎯 13. Key Learning Outcomes

Through this project, I gained practical experience in:

- Building AI-powered applications using Large Language Models.
- Applying Deep Learning and NLP to conversational systems.
- Designing multi-turn dialogue management systems.
- Implementing Reinforcement Learning-based action prediction.
- Building Machine Learning-based recommendation engines.
- Integrating multiple AI components into a modular application.
- Developing backend APIs and interactive frontend interfaces.
- Understanding engineering trade-offs involving model selection, computational resources, latency, and modularity.

---

**Project Focus:** Artificial Intelligence | Machine Learning | Deep Learning | NLP | LLM Applications | Reinforcement Learning | Recommendation Systems

**Development Environment:** Python | Google Colab | PyTorch | Flask


