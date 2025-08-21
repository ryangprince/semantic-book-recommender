# semantic-book-recommender
A semantic book recommender system using Python, OpenAI, LangChain, and Gradio — includes sentiment analysis, vector search, and an interactive dashboard.

📌 Features
- Data Exploration – Analyze 6,000+ books to find correlations and distribution of values.
- Semantic Vector Search – Retrieve semantically similar books via vector embeddings and ChromaDB.
- Categorization - Categorize books into simple categories.
- Sentiment Analysis – Classify book descriptions into emotion categories using Hugging Face models.
- Interactive Dashboard - Search for books based on sentiment, category, and emotion with Gradio.

Interactive Dashboard – Gradio-powered UI for trying recommendations in real time.

🚀 Usage
1. Data Exploration
- Explore and preprocess the dataset.
- jupyter notebook data-exploration.ipynb
2. Semantic Vector Search
- Using **LangChain** and **Chroma** convert cleaned book descriptions into embeddings, stores them in a vector database, and enables similarity-based retrieval to recommend books that are semantically related to a user’s query.
- jupyter notebook vector-search.ipynb
3. Category Classification
- Use the `facebook/bart-large-mnli` model from Hugging Face to automatically categorize book descriptions as either *Fiction* or *Nonfiction* via **zero-shot classification**.
- jupyter notebook text-classification.ipynb
4. Sentiment Analysis
- Use the `j-hartmann/emotion-english-distilroberta-base` from Hugging Face to analyze book descriptions and quantify their emotional content across seven categories: *anger, disgust, fear, joy, sadness, surprise, and neutral*.
- jupyter notebook sentiment-analysis.ipynb
5. Launch Gradio Dashboard
- Run the interactive app find book recommendations based on sentiment, category, and emotion.
- python gradio-dashboard.py

📂 Project Structure
```
semantic-book-recommender/
│── data-exploration.ipynb      # Dataset cleaning & exploration
│── vector-search.ipynb         # Semantic similarity search
│── text-classification.ipynb   # Classification experiments
│── sentiment-analysis.ipynb    # Emotion/sentiment classification
│── gradio-dashboard.py         # Interactive recommendation dashboard
│── requirements.txt            # Dependencies
│── README.md                   # Project documentation
```

🔧 Configuration
Some scripts require API keys or tokens:
- Hugging Face API Token (for models like j-hartmann/emotion-english-distilroberta-base)
- OpenAI API Key (if using OpenAI embeddings via LangChain)
Store them in a .env file:
```
HF_TOKEN=your_huggingface_token
OPENAI_API_KEY=your_openai_key
```

📊 Models & Libraries
- Transformers
 – Pretrained models for NLP tasks.
- LangChain
 – Text embeddings, vector search, and LLM integration.
- ChromaDB
 – Vector database for similarity search.
- Gradio
 – User interface for real-time interaction.
- Seaborn / Matplotlib
 – Data visualization.
