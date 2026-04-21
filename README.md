# 🦜 LangChain Model & Parsers with Google Gemini

A hands-on Jupyter Notebook project demonstrating **LangChain's core building blocks** — LLM integration, Prompt Templates, Chat Models, and Output Parsers — powered by **Google Gemini (gemini-2.5-flash)**.

***

## 📌 What This Project Covers

This notebook (`AGENT_MODEL.ipynb`) is a structured code practice session covering:

1. **Direct Gemini API Usage** — Calling `google-generativeai` directly to get completions
2. **Style Transfer via Prompts** — Translating customer emails from pirate-speak to polished English and vice versa
3. **LangChain Chat API** — Using `ChatGoogleGenerativeAI` with `ChatPromptTemplate` for dynamic, reusable prompts
4. **Output Parsers** — Extracting structured data (gift, delivery_days, price_value) from unstructured LLM responses using `PydanticOutputParser`

***

## 🗂️ Project Structure

```
LANGCHAIN_MODEL_PARSERS/
├── AGENT_MODEL.ipynb     # Main notebook with all code
├── .env.example          # Template for environment variables
├── .gitignore            # Ignores .env and other sensitive files
└── README.md             # This file
```

***

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/SESHANKCH7171/LANGCHAIN_MODEL_PARSERS.git
cd LANGCHAIN_MODEL_PARSERS
```

### 2. Set Up Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in your credentials:

```env
GOOGLE_API_KEY=your_google_api_key_here
LANGCHAIN_TRACING_V2=false
LANGCHAIN_API_KEY=your_langchain_api_key_here   # Optional (for LangSmith)
LANGCHAIN_PROJECT=langchain-llm-app-dev          # Optional
```

> 🔑 Get your **Google Gemini API key** at: https://aistudio.google.com/app/apikey

### 3. Install Dependencies

```bash
pip install python-dotenv google-generativeai langchain langchain-google-genai pydantic
```

### 4. Run the Notebook

Open `AGENT_MODEL.ipynb` in Jupyter Lab, VS Code, or Google Colab and run cells top to bottom.

***

## 🧠 Key Concepts Demonstrated

### ✅ Direct LLM Call (Gemini)
```python
import google.generativeai as genai
genai.configure(api_key=os.environ['GOOGLE_API_KEY'])

def get_completion(prompt, model="gemini-2.5-flash"):
    model = genai.GenerativeModel(model_name=model, generation_config={"temperature": 0})
    return model.generate_content(prompt).text
```

### ✅ LangChain Prompt Templates
```python
from langchain_core.prompts import ChatPromptTemplate

template = """Translate the text delimited by triple backticks into a style that is {style}.
text: ```{text}```"""

prompt_template = ChatPromptTemplate.from_template(template)
```

### ✅ LangChain Chat Model (Gemini)
```python
from langchain_google_genai import ChatGoogleGenerativeAI

chat = ChatGoogleGenerativeAI(temperature=0.0, model="gemini-2.5-flash")
response = chat.invoke(messages)
```

### ✅ Structured Output with Pydantic Parser
```python
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

class ReviewInfo(BaseModel):
    gift: bool = Field(description="Was the item purchased as a gift?")
    delivery_days: int = Field(description="Days for delivery; -1 if unknown")
    price_value: list[str] = Field(description="Sentences about value/price")

output_parser = PydanticOutputParser(pydantic_object=ReviewInfo)
output_dict = output_parser.parse(response.content)

# Access fields directly
print(output_dict.delivery_days)
```

***

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `langchain` | Core LangChain framework |
| `langchain-google-genai` | Gemini integration for LangChain |
| `google-generativeai` | Google Gemini Python SDK |
| `pydantic` | Data validation & output schema |
| `python-dotenv` | Load `.env` variables |

***

## 💡 Key Learning: Modern Output Parsers

> ⚠️ **Note:** `ResponseSchema` and `StructuredOutputParser` (from older LangChain tutorials) are **deprecated** in newer versions of LangChain.

This notebook uses the **modern approach** with `PydanticOutputParser`, which:
- Defines output structure using Python `BaseModel`
- Automatically generates format instructions for the LLM
- Returns a typed Pydantic object (use `.field_name` instead of `.get('field_name')`)

***

## 🔭 What's Next?

- [ ] Add `StrOutputParser` examples for simple text outputs
- [ ] Chain prompts using `LangChain Expression Language (LCEL)` with `|` operator
- [ ] Add LangSmith tracing for debugging prompt flows
- [ ] Build a full customer review analysis pipeline

***

## 👤 Author

**SESHANK CH** — AI/ML Developer | LangChain & Agentic AI Enthusiast  
GitHub: [@SESHANKCH7171](https://github.com/SESHANKCH7171)

***

## 📄 License

This project is open-source and available for learning and reference purposes.
