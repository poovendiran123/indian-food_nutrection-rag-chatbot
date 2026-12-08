# 🍲 Indian Food & Nutrition Assistant

### A Bilingual Retrieval-Augmented Generation (RAG) Chatbot

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Architecture-RAG-purple](https://img.shields.io/badge/Architecture-RAG-purple)" />   \<img src="[https://img.shields.io/badge/Vector%20Database-ChromaDB-green](https://img.shields.io/badge/Vector%20Database-ChromaDB-green)" />   \<img src="[https://img.shields.io/badge/LLM-GPT--OSS--20B-orange](https://img.shields.io/badge/LLM-GPT--OSS--20B-orange)" /> \</p>

## 📌 Project Overview

The **Indian Food & Nutrition Assistant** is a bilingual AI-powered chatbot designed to provide information about Indian food, nutritional values, ingredients, and cooking recipes in both Tamil and English.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from a structured food dataset and generate context-aware responses using a Large Language Model (LLM).

By combining multilingual embeddings, semantic search, vector database retrieval, and LLM-based response generation, the system provides users with relevant food-related information in their preferred language.

## 🏗️ System Architecture

The following diagram illustrates the overall architecture and interaction between the major components of the application.

\<p align="center">   \<img src="indian_food_assistant_rag_architecture.png" alt="Indian Food Assistant RAG System Architecture" width="900"/> \</p>

## ✨ Key Features

- **Bilingual Interaction:** Supports user queries in Tamil and English.
- **RAG-Based Question Answering:** Retrieves relevant food information before generating responses.
- **Multilingual Semantic Search:** Uses Multilingual-E5-Base embeddings to understand user queries.
- **Nutrition Information:** Provides nutritional details based on the available food dataset.
- **Recipe Assistance:** Helps users explore Indian food recipes, ingredients, and cooking procedures.
- **Conversation Memory:** Supports follow-up questions using previous conversation context.
- **Source Retrieval:** Displays relevant retrieved food sources alongside generated responses.
- **Interactive Interface:** Provides a user-friendly chatbot interface using Streamlit.

## 🔄 RAG Workflow

The application follows the workflow below to generate relevant responses.

1. **User Query:** The user enters a food-related question in Tamil or English through the Streamlit interface.
2. **Text Embedding:** The query is converted into a multilingual vector embedding using `intfloat/multilingual-e5-base`.
3. **Semantic Retrieval:** ChromaDB searches the vector database for the most relevant food information chunks.
4. **Context Retrieval:** Relevant food records and matching chunks are retrieved from the database.
5. **Prompt Construction:** Retrieved context and recent conversation history are passed to the LLM.
6. **Response Generation:** The Groq API generates a context-aware response using GPT-OSS-20B.
7. **Response Display:** Streamlit displays the generated answer in the appropriate language along with retrieved food sources.

## 🛠️ Technology Stack

| Technology                           | Purpose                                           |
| ------------------------------------ | ------------------------------------------------- |
| Python                               | Core application development                      |
| Streamlit                            | Interactive chatbot interface                     |
| Retrieval-Augmented Generation (RAG) | Context-grounded response generation              |
| Multilingual-E5-Base                 | Multilingual text embedding                       |
| ChromaDB                             | Persistent vector database and semantic retrieval |
| Groq API                             | LLM inference and response generation             |
| GPT-OSS-20B                          | Large Language Model                              |
| JSON                                 | Structured food and nutrition dataset             |
| Sentence Transformers                | Embedding model integration                       |

## 📂 Dataset Categories

The project uses structured JSON data to organize Indian food information.

| Category     | Description                                             |
| ------------ | ------------------------------------------------------- |
| Fruits       | Fruit information and nutritional details               |
| Vegetables   | Vegetable information and nutritional details           |
| Meat         | Meat-related food information                           |
| Seafood      | Seafood-related food information                        |
| Food Recipes | Recipe information, ingredients, and cooking procedures |

### Available Dataset Files

- `fruits.json`
- `vegetables.json`
- `meat.json`
- `seafood.json`

## 📁 Project Structure

```text
indian-food_nutrection-rag-chatbot/
│
├── app.py
├── food.ipynb
├── food_background.png
├── indian_food_assistant_rag_architecture.png
│
├── fruits.json
├── vegetables.json
├── meat.json
├── seafood.json
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/poovendiran123/indian-food_nutrection-rag-chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd indian-food_nutrection-rag-chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Groq API Key

Create a local environment file named:

```text
ask_key.env
```

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

**Important:** Never upload API keys or environment files containing credentials to GitHub.

### 6. Prepare the ChromaDB Database

The application uses a persistent ChromaDB database.

Database configuration:

- Database Directory: `chroma_food_db`
- Collection Name: `indian_food_bilingual_v1`
- Embedding Model: `intfloat/multilingual-e5-base`

Open `food.ipynb` and execute the data preparation and vector storage workflow to create and populate the required ChromaDB collection.

**Data Preparation Note:** The notebook also references additional input or generated files, including `food_recipes.json`, `food_chunks.json`, and `food_embeddings (2).npy`. These files must be available or regenerated locally before executing the corresponding notebook cells.

### 7. Run the Application

Once the environment, API key, and ChromaDB collection are configured, start the chatbot:

```bash
streamlit run app.py
```

The application will open in your web browser.

## 🗄️ Vector Database Configuration

The project uses ChromaDB for persistent vector storage and semantic retrieval.

| Configuration     | Value                           |
| ----------------- | ------------------------------- |
| Database          | ChromaDB                        |
| Storage Directory | `chroma_food_db`                |
| Collection        | `indian_food_bilingual_v1`      |
| Embedding Model   | `intfloat/multilingual-e5-base` |
| Retrieval Method  | Semantic Similarity Search      |

## 🔐 Security Considerations

- Store API credentials in local environment files.
- Never commit API keys or passwords to a public repository.
- Add `ask_key.env` and `key.env` to `.gitignore`.
- Keep generated databases and sensitive local files out of version control.

## ⚠️ Troubleshooting

| Issue                         | Resolution                                                   |
| ----------------------------- | ------------------------------------------------------------ |
| GROQ_API_KEY not found        | Verify `ask_key.env` and the API key configuration           |
| ChromaDB collection not found | Complete the database preparation workflow                   |
| Background image not found    | Verify `food_background.png` exists in the project directory |
| Missing notebook data files   | Provide or regenerate the required notebook input files      |

## 🎯 Project Objectives

- Develop a bilingual AI assistant for Indian food and nutrition information.
- Apply Retrieval-Augmented Generation for context-aware question answering.
- Integrate multilingual embeddings with vector database retrieval.
- Explore practical applications of LLMs and Generative AI.
- Build an interactive AI application using Python and Streamlit.

## 👨‍💻 Author

**Poovendiran**

GitHub: [@poovendiran123](https://github.com/poovendiran123)

**Areas:** Generative AI | RAG | NLP | Python | Machine Learning

---

\<p align="center">
&#x20; ⭐ If you find this project useful, consider giving the repository a star!
\</p>
