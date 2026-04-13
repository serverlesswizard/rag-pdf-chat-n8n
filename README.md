# 🛡️ IT Policy RAG Chatbot

A fully local, cost-effective RAG (Retrieval-Augmented Generation) chatbot built with **n8n**, **HuggingFace**, **Pinecone**, and **Groq**. Upload your IT policy PDFs and let employees query them through a beautiful chat interface.

---

## 🏗️ Architecture

```
PDF Upload Workflow:
Form Trigger → Extract PDF → Split Chunks → Loop → Get Embeddings → Format → Upsert to Pinecone

Query Workflow:
Webhook → Get Embeddings → Extract Embedding → Query Pinecone → Extract Context → Groq LLM → Respond
```

### Why each component?

| Component | Role | Cost |
|-----------|------|------|
| **HuggingFace (Docker)** | Converts text to vectors (embeddings) | Free & Local |
| **Pinecone** | Stores & searches vectors | Free tier |
| **Groq** | Generates human-like answers | Free tier |
| **n8n** | Orchestrates the entire workflow | Self-hosted |

---

## 🚀 Features

- 📄 Upload PDF documents through a web form
- 🔍 Semantic search using vector embeddings
- 🤖 AI-powered answers using Groq (Llama 3.3)
- 💬 Beautiful chat interface
- 🔒 Fully local embeddings — data never leaves your server
- ⚡ Fast and cost-effective

---

## 📋 Prerequisites

- Docker & Docker Compose
- n8n (self-hosted)
- Pinecone account (free tier)
- Groq API key (free tier)

---

## 🛠️ Setup

### 1. HuggingFace Embeddings Server (Docker)

Add to your `docker-compose.yml`:

```yaml
embeddings-server:
  image: ghcr.io/huggingface/text-embeddings-inference:latest
  environment:
    - MODEL_ID=sentence-transformers/all-MiniLM-L6-v2
  ports:
    - "8080:80"
```

Start the container:
```bash
docker-compose up -d embeddings-server
```

The embeddings server will be available at `http://embeddings-server:80` inside Docker network.

**Model details:**
- Model: `sentence-transformers/all-MiniLM-L6-v2`
- Dimensions: `384`
- Type: Dense vectors

---

### 2. Pinecone Setup

1. Sign up at [pinecone.io](https://pinecone.io)
2. Create a new index with these settings:

| Setting | Value |
|---------|-------|
| Index Name | `n8n-rag-hf` |
| Vector Type | `Dense` |
| Dimensions | `384` |
| Metric | `Cosine` |
| Capacity Mode | `Serverless` |
| Cloud | `AWS` |
| Region | `us-east-1` |

3. Copy your **API Key** and **Host URL**

---

### 3. Groq Setup

1. Sign up at [console.groq.com](https://console.groq.com)
2. Create a free API key
3. Add it to n8n credentials as **Header Auth**:
   - Name: `Authorization`
   - Value: `Bearer YOUR-GROQ-API-KEY`

---

### 4. n8n Workflows

#### Workflow 1: PDF Upload & Indexing

| Node | Type | Configuration |
|------|------|---------------|
| On form submission | Form Trigger | Accepts `.pdf` files |
| Extract from PDF | Extract From File | Binary property: `itpolicy` |
| Split into Chunks | Code | Splits text into 1000 char chunks |
| Loop Over Items | Loop | Batch size: 1 |
| Edit Fields | Set | Maps `userQuery` and `docId` |
| Get Embeddings | HTTP Request | POST `http://embeddings-server:80/embeddings` |
| Code in JavaScript | Code | Formats embedding for Pinecone |
| Upsert to Pinecone | HTTP Request | POST to Pinecone upsert endpoint |

**Split into Chunks code:**
```javascript
const text = $input.first().json.text;
const chunkSize = 1000;
const overlap = 100;
const chunks = [];

for (let i = 0; i < text.length; i += chunkSize - overlap) {
  const chunk = text.slice(i, i + chunkSize)
    .replace(/\n/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();
    
  if (chunk.length > 50) {
    chunks.push({
      json: {
        chunkText: chunk,
        chunkId: `chunk_${i}_${Math.random().toString(36).substr(2, 9)}`
      }
    });
  }
}

return chunks;
```

**Code in JavaScript (format for Pinecone):**
```javascript
const data = $input.first().json;
const embedding = data.data[0].embedding;
const userQuery = $('Edit Fields').item.json.userQuery;

return [{
  json: {
    vectors: [{
      id: `chunk_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`,
      values: embedding,
      metadata: {
        text: userQuery.substring(0, 1000)
      }
    }],
    namespace: "itpolicy"
  }
}];
```

---

#### Workflow 2: RAG Query (Chatbot)

| Node | Type | Configuration |
|------|------|---------------|
| Webhook | Webhook | POST method, receives `{ question }` |
| Get Embeddings | HTTP Request | POST `http://embeddings-server:80/embeddings` |
| Extract Embedding | Code | Extracts vector + carries question |
| Query Pinecone | HTTP Request | POST to Pinecone query endpoint |
| Extract Context | Code | Extracts matched text chunks |
| Groq LLM | HTTP Request | POST to Groq API |
| Respond to Webhook | Respond to Webhook | Returns answer text |

**Extract Embedding code:**
```javascript
const data = $input.first().json;
const embedding = data.data[0].embedding;

return [{
  json: {
    embedding: embedding,
    question: $('Webhook').first().json.body.question
  }
}];
```

**Extract Context code:**
```javascript
const results = $input.first().json.matches;
const context = results.map(r => r.metadata.text).join('\n\n');
const question = $('Extract Embedding').first().json.question;

return [{
  json: {
    context: context,
    question: question
  }
}];
```

---

### 5. HTTP Request Configurations

**Get Embeddings node:**
- Method: `POST`
- URL: `http://embeddings-server:80/embeddings`
- Body: `{ "input": "{{ $json.userQuery }}" }`

**Upsert to Pinecone node:**
- Method: `POST`
- URL: `https://YOUR-INDEX-HOST.pinecone.io/vectors/upsert`
- Headers: `Api-Key: YOUR-PINECONE-API-KEY`
- Body: `{{ JSON.stringify($json) }}`

**Query Pinecone node:**
- Method: `POST`
- URL: `https://YOUR-INDEX-HOST.pinecone.io/query`
- Headers: `Api-Key: YOUR-PINECONE-API-KEY`
- Body: `{{ JSON.stringify({ "vector": $json.embedding, "topK": 10, "includeMetadata": true, "namespace": "itpolicy" }) }}`

**Groq LLM node:**
- Method: `POST`
- URL: `https://api.groq.com/openai/v1/chat/completions`
- Auth: Header Auth (Groq API key)
- Body:
```json
{
  "model": "llama-3.3-70b-versatile",
  "messages": [
    {
      "role": "system",
      "content": "You are an IT Policy assistant. Answer ONLY based on the provided context from the organization's IT policy documents. If the answer is not in the context, say 'This topic is not covered in the IT policy documents provided.'"
    },
    {
      "role": "user",
      "content": "Context: {{ $json.context }}\n\nQuestion: {{ $json.question }}"
    }
  ]
}
```

---

## 💬 Chat Interface

Open `chatbot.html` in your browser:

1. Paste your n8n **Production webhook URL** in the URL bar
2. Make sure your n8n workflow is **Published/Active**
3. Start asking questions!

---

## 📁 Project Structure

```
├── chatbot.html          # Chat UI
├── README.md             # This file
└── n8n workflows         # Import into n8n
    ├── Workflow 1: PDF Upload
    └── Workflow 2: RAG Query
```

---

## 🔧 Troubleshooting

| Error | Fix |
|-------|-----|
| `inputs cannot be empty` | Check expression toggle is ON in HTTP Request body |
| `Vector dimension mismatch` | Make sure Pinecone index dimension is 384 |
| `Invalid username or password` | HuggingFace node needs real API key or use HTTP Request instead |
| `CORS error in browser` | Add `N8N_CORS_ENABLE=true` to docker-compose.yml |
| `Only first chunk stored` | Check Loop Over Items is connected to "loop" output |

---

## 🔄 How RAG Works

```
1. User asks: "What is the WiFi policy?"
         ↓
2. HuggingFace converts question → vector [0.023, -0.041, ...]
         ↓
3. Pinecone finds top 10 most similar vectors from PDF chunks
         ↓
4. Relevant PDF text is extracted from matched chunks
         ↓
5. Groq reads context + question → generates human answer
         ↓
6. User sees: "According to the IT policy, public WiFi is prohibited..."
```

---

## 📈 Scaling

- **More PDFs**: Upload multiple PDFs — all chunks go to same Pinecone namespace
- **Better accuracy**: Increase `topK` in Pinecone query (currently 10)
- **Larger chunks**: Increase `chunkSize` in Split Chunks code (currently 1000)
- **Production LLM**: Switch Groq model to `mixtral-8x7b-32768` for longer context

---

## 📄 License

MIT License — free to use and modify.
