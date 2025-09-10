# Uttishta Backend

### Current Features

- **Multi-tenant Architecture**: Company-based user organization with role-based access
- **Project Management**: Create, update, and track innovation projects with checkpoint system
- **AI-Powered Chat**: Integrated LLM conversations within projects using OpenRouter/Gemini
- **Document Processing**: PDF upload with semantic chunking and vector embeddings
- **User Authentication**: JWT-based authentication with secure password handling
- **Profile Management**: User profile updates and password management
- **Usage Tracking**: Comprehensive logging of user actions and API usage
- **Vector Search**: Semantic document search using Zilliz/Milvus

### Technologies Used

- **LangGraph**: For orchestrating the workflow between different nodes
- **LangChain**: For language model interactions and structured outputs
- **Milvus**: Vector database for similarity searches
- **Pymilvus**: Python SDK for interacting with Milvus
- **Google Generative AI**: For text embeddings
- **Tavily API**: For web searches
- **Alembic**: Database migrations
- **FastAPI**: High-performance web framework for building APIs
- **Passlib**: Secure password hashing library
- **Psycopg2-binary**: PostgreSQL database adapter for Python
- **Python-dotenv**: Load environment variables from .env files
- **Python-jose**: JWT authentication and cryptographic operations
- **Pydantic**: Data validation and settings management
- **SQLAlchemy**: ORM and database toolkit
- **Uvicorn**: Lightning-fast ASGI server
- **Httpx**: Modern async HTTP client
- **Tenacity**: Retry strategies for resilient code
- **Asyncio-throttle**: Asynchronous rate limiting utility
- **Qdrant-client**: Python client for Qdrant vector database
- **Sentence-transformers**: Pre-trained embeddings for text similarity
- **SSE-Starlette**: Server-Sent Events support for FastAPI/Starlette
- **PyPDF**: PDF parsing and text extraction
- **Cloudinary**: Cloud-based media management (images, videos, files)
- **IPython**: Interactive Python shell for development and debugging
- **Typing**: Type hinting support for Python code
- **Logging**: Built-in logging for monitoring and debugging

### Key Components

1. **Supervisor**: Orchestrates the workflow by intelligently routing to the most appropriate node based on the current context.
2. **SharedState**: A shared data structure that passes information between nodes, maintaining the context throughout the workflow.
3. **Specialized Nodes**: Six specialized nodes that each perform a specific function in the information processing pipeline.

## Agent Nodes

### 1. Supervisor Node

**Purpose**: Manages the workflow by selecting the most appropriate next node based on the current task context.

**Functionality**:

- Analyzes the current state of the task
- Determines which specialist node should be activated next
- Provides a detailed justification for the routing decision
- Ensures efficient, accurate, and context-rich outcomes

### 2. Enhancer Node

**Purpose**: Improves and enriches the user's query for better downstream processing.

**Functionality**:

- Takes the original user query
- Rewrites it to be clearer, more specific, and semantically rich
- Removes ambiguity and adds relevant context
- Retains the original intent while maximizing clarity

### 3. Web Search Node

**Purpose**: Gathers relevant information from public web sources.

**Functionality**:

- Uses the Tavily search API to perform web searches
- Processes search results to extract relevant information
- Provides a summary of findings and supporting details
- Handles errors gracefully with fallback responses

### 4. Patent Node

**Purpose**: Investigates patents and related technical documentation.

**Functionality**:

- Embeds the enhanced query using Google's text embedding model
- Performs similarity search against a patent collection in Milvus
- Retrieves the most relevant patent information
- Updates the shared state with patent-related findings

### 5. Research Node

**Purpose**: Retrieves insights from academic publications and research papers.

**Functionality**:

- Embeds the enhanced query using Google's text embedding model
- Performs similarity search against a research collection in Milvus
- Retrieves the most relevant research information
- Updates the shared state with research-related findings

### 6. Internal KB Node

**Purpose**: Accesses the organization's internal knowledge base.

**Functionality**:

- Embeds the enhanced query using Google's text embedding model
- Performs similarity search against an internal knowledge base collection in Milvus
- Retrieves the most relevant internal knowledge
- Updates the shared state with internal knowledge findings

### 7. Company Doc Node

**Purpose**: Examines internal company documents for organization-specific details.

**Functionality**:

- Embeds the enhanced query using Google's text embedding model
- Performs similarity search against a company document collection in Milvus
- Retrieves the most relevant company document information
- Updates the shared state with company document findings

## Typical Workflow Sequence

1.  User submits a query
2.  Supervisor routes to Enhancer Node
3.  Enhancer Node improves the query
4.  Supervisor routes to Web Search Node
5.  Web Search Node gathers information from the web
6.  Supervisor routes to Patent Node
7.  Patent Node retrieves relevant patent information
8.  Supervisor routes to Research Node
9.  Research Node retrieves relevant research information
10. Supervisor routes to Internal KB Node
11. Internal KB Node retrieves relevant internal knowledge
12. Supervisor routes to Company Doc Node
13. Company Doc Node retrieves relevant company document information
14. Workflow completes with comprehensive information gathered from all sources

### Workflow Diagram

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/5fb4ef36-3e38-4af1-985d-c5af365878c4" />

### Innovation & IP Whitespace Discovery 💡

#### IP Whitespace Analysis

- **Technology Gap Identification**: Discover unpatented technology areas
- **Market Opportunity Mapping**: Identify underserved market segments
- **Cross-Industry Innovation**: Find technology transfer opportunities between industries
- **Emerging Technology Monitoring**: Track nascent technologies before they become crowded
- **Patent Expiration Analysis**: Identify technologies entering public domain

#### Market Research & Competitive Analysis

- **Market Size Estimation**: AI-powered market sizing and growth projections
- **Competitive Intelligence**: Deep-dive analysis of competitor strategies and capabilities
- **Customer Need Analysis**: Identify unmet customer needs and pain points
- **Technology Adoption Curves**: Predict technology adoption patterns and timelines
- **Regulatory Landscape Analysis**: Understand regulatory barriers and opportunities

## Architecture

### Database Models

The application uses SQLAlchemy ORM with the following core entities:

- **User**: User accounts with company association
- **Company**: Multi-tenant organization structure with industry-specific configurations
- **Project**: Innovation projects with checkpoint tracking and agent interactions
- **Chat**: AI conversations with specialized agents within projects
- **Report**: Generated analysis reports from various agents
- **Visualization**: Interactive charts, maps, and dashboards
- **Checkpoint**: Project milestone tracking with agent-specific progress
- **AppUsageLog**: User activity and agent interaction logging

```

### API Structure

```

/api
├── /auth # Authentication endpoints
├── /projects # Innovation project management
├── /chats # Multi-agent chat interactions
├── /profile # User profile management
├── /agents # AI agent endpoints (upcoming)
│ ├── /patent # Patent agent interactions
│ ├── /literature # Literature agent interactions
│ ├── /company # Company intelligence agent
│ ├── /visualization # Visualization agent
│ └── /websearch # Web search agent
├── /analytics # Innovation analytics (upcoming)
├── /reports # Generated reports and insights
└── /whitespace # IP whitespace analysis (upcoming)

````

## 📋 Prerequisites

- Python 3.8+
- PostgreSQL (or compatible database)
- Google AI API key (for Gemini/OpenRouter)
- Zilliz Cloud account (for vector storage)
- Cloudinary Account (for CDN storage)

## 🛠️ Installation

1. **Clone the repository**

```bash
git clone https://github.com/spirelia-official/uttishta-backend.git
cd uttishta-backend
````

2. **Install dependencies**

````bash
# Using uv (recommended)
uv sync

3. **Environment Configuration**
Create a `.env` file in the root directory:
```env
# Database
DATABASE_URL=postgresql://username:password@localhost/uttishta_db

# Authentication
SECRET_KEY=your_secret_key_here
ACCESS_TOKEN_EXPIRE_MINUTES=30

# AI/LLM Configuration
GEMINI_API_KEY=your_openrouter_api_key
GEMINI_DAILY_TOKEN_LIMIT=100000
GEMINI_MAX_TOKENS_PER_REQUEST=4000

# Vector Database
ZILLIZ_URI=your_zilliz_cluster_uri
ZILLIZ_TOKEN=your_zilliz_token


# Application
COMPLETED_PROJECT_CHECKPOINT_ID=6
````

4. **Start the application**

```bash
uvicorn main:app --reload
```

## 📚 API Documentation

### Current API Endpoints

#### Authentication

```http
POST /api/login
Content-Type: application/x-www-form-urlencoded

username=user@example.com&password=userpassword
```

#### Projects

```http
GET /api/projects
POST /api/create/project
PUT /api/update/project/{project_id}
PUT /api/projects/{project_id}/complete
DELETE /api/delete/project/{project_id}
```

#### Multi-Agent Chat

```http
POST /api/chat/{chat_id}/send-message
Content-Type: application/json

{
  "content": "Analyze the patent landscape for quantum computing",
  "agent_type": "patent"  // patent, literature, company, visualization, websearch
}
```
