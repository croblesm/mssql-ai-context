# AI Skills — TaskManager Vector Search

## What we're building
Adding semantic search to tasks and comments so users can find
relevant work items using natural language instead of keyword search.
Example: "tasks related to authentication issues" returns semantically
similar tasks even if they don't mention "authentication" literally.

## Stack
- Runtime: Node.js + TypeScript
- AI Framework: LangChain.js (NOT Python, NOT LangChain for Python)
- Database: SQL Server 2025 (local dev) / Azure SQL Database (cloud)
- Embedding model (local dev): Ollama running nomic-embed-text
  - Endpoint: http://localhost:11434
  - Dimensions: 768
- Embedding model (production): Azure OpenAI text-embedding-3-small
  - Dimensions: 1536

## SQL Server 2025 — Vector data type
SQL Server 2025 introduces a native VECTOR data type.
Always use VECTOR([dimensions]) for embedding columns — never VARBINARY.

Schema pattern for any table that needs semantic search:
  Embedding VECTOR(768) NULL   -- local dev dimension (nomic-embed-text)

For production targeting Azure OpenAI, use VECTOR(1536).
Add a comment when dimension matters: -- nomic-embed-text: 768 dims

## Vector distance / similarity search
SQL Server 2025 provides the VECTOR_DISTANCE() function.
Syntax: VECTOR_DISTANCE('cosine', v1, v2)
Supported metrics: 'cosine' | 'euclidean' | 'dot'
Use 'cosine' for text embeddings — it is the correct default.
Lower distance = more similar. The result closest to 0 is the best match.

## LangChain.js integration patterns
Always use @langchain/community and @langchain/core — not the deprecated langchain package.

SqlServerVectorStore pattern (when available):
  import { SqlServerVectorStore } from "@langchain/community/vectorstores/sqlserver";

If SqlServerVectorStore is not yet available for SQL Server 2025 VECTOR type,
implement a custom VectorStore by extending VectorStore from @langchain/core.

Embeddings class for Ollama (local dev):
  import { OllamaEmbeddings } from "@langchain/community/embeddings/ollama";
  const embeddings = new OllamaEmbeddings({ model: "nomic-embed-text", baseUrl: "http://localhost:11434" });

Embeddings class for Azure OpenAI (production):
  import { AzureOpenAIEmbeddings } from "@langchain/openai";
  const embeddings = new AzureOpenAIEmbeddings({ model: "text-embedding-3-small" });

## Backfill pattern
When adding Embedding columns to existing tables, always write a backfill script:
1. Query rows WHERE Embedding IS NULL in batches of 50
2. Generate embeddings for each row's text content
3. UPDATE the Embedding column using parameterized queries
4. Log progress — never silently fail on embedding errors

## What to avoid
- Do NOT use Python or PyTorch for any AI code in this project
- Do NOT use VARBINARY for storing vectors
- Do NOT use cosine similarity calculated in application code — use VECTOR_DISTANCE() in SQL
- Do NOT hard-code embedding dimensions — use a config constant (EMBEDDING_DIMS)
- Do NOT generate embeddings one-by-one in a loop without batching
