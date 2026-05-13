# 🩺 Healthcare Assistant Chatbot

An advanced, AI-powered healthcare assistant designed to provide accurate, reliable, and medically relevant responses to user queries. This application leverages a unique dual-model architecture, combining the domain-specific expertise of a fine-tuned LoRA model with the broad knowledge retrieval capabilities of a LangChain-powered general LLM.

## ✨ Key Features

- **Dual-Model Inference Architecture**: 
  - **Domain-Specific Model**: Fine-tuned `TinyLlama-1.1B-Chat` using LoRA adapters specifically for medical Q&A.
  - **General-Purpose Agent**: A LangChain-driven agent utilizing `llama3-8b-8192` (via Groq) equipped with search tools (`Wikipedia`, `Arxiv`, `DuckDuckGo`).
- **Intelligent Response Fusion**: Employs a third LLM evaluator to synthesize the outputs of both models, ensuring the final response is medically sound, comprehensive, and highly readable.
- **Interactive UI**: Clean, responsive, and intuitive chat interface built with Streamlit, featuring session memory for continuous conversations.
- **Agentic Search**: The general LLM can autonomously query real-time data to supplement answers for recent or broad medical topics.
- **LangSmith Integration**: Built-in tracing for monitoring LLM calls, debugging, and observing conversation flows.

## 🏗️ Project Architecture

1. **User Input**: Received via the Streamlit web interface.
2. **Parallel Processing**:
   - **Path A (Fine-Tuned)**: The user query is passed to the localized, fine-tuned TinyLlama model for specialized medical context.
   - **Path B (Agentic)**: The query is simultaneously processed by a LangChain agent with access to external knowledge bases.
3. **Fusion Mechanism**: Both outputs, along with the conversation history, are fed into a synthesizer LLM (`llm.py`).
4. **Final Output**: The synthesizer generates a unified, easy-to-understand response presented back to the user.

## 📂 Repository Structure

- `main.py`: The entry point for the Streamlit application and core orchestration logic.
- `agent_making.py`: Defines the LangChain tools and agent configuration for the general-purpose LLM.
- `llm.py`: Contains the prompt templates and logic for the final response fusion.
- `Fine-tuning.ipynb`: The Jupyter Notebook used to fine-tune the TinyLlama model.
- `general_model_working.ipynb`: Sandbox notebook for testing general model behavior.
- `llama3-lora-qa/`: Directory containing the LoRA adapters for the fine-tuned model.
- `Data_Extraction_Codes/`: Scripts for scraping and preparing the medical QA dataset.

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- [Groq API Key](https://console.groq.com/)
- [Hugging Face Access Token](https://huggingface.co/settings/tokens)
- (Optional) [LangSmith API Key](https://smith.langchain.com/) for tracing

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/deeraj1899/Healthcare_Assistant_Chatbot.git
   cd Healthcare_Assistant_Chatbot
   ```

2. **Set up a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Linux/Mac:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   hf_api_key=your_huggingface_token
   groq_api_key=your_groq_api_key
   langsmith_api_key=your_langsmith_token
   ```
   *(Note: The code currently expects the `.env` file at `D:\Lang_chain\.env`. Update `main.py`, `agent_making.py`, and `llm.py` `load_dotenv` paths to `".env"` if you place it in the project root.)*

### Running the Application

Launch the Streamlit interface using the following command:
```bash
streamlit run main.py
```

## 📸 Screenshots

![Healthcare Assistant Chatbot UI](./Outputs_and_Images/chatbot_ui.png)
