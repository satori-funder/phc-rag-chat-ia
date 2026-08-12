# PHC IA — RAG Multi-empresa (Chat + Indexador)

> **⚠️ Repositorio sanitizado.** No contiene credenciales, API keys ni datos de clientes. Los endpoints, índices y namespaces son ejemplos genéricos (p. ej. `YOUR-INDEX-xxxxx.svc.YOUR-ENV.pinecone.io`, `your-index`). Las credenciales se referencian por su nombre en n8n y deben configurarse en tu propia instancia.

Plataforma de chat corporativo con **RAG (Retrieval-Augmented Generation)** construida en n8n: indexa automáticamente los documentos de Microsoft 365/OneDrive de varias empresas (multi-tenant) y responde preguntas sobre ellos vía chatbot con memoria de conversación.

Desarrollado originalmente para **PHC Servicios Integrados** (Medellín, Colombia).

## Qué resuelve

Cualquier documento subido a OneDrive (PDF, Word, Excel, imagen, audio, video, presentación) queda disponible para consulta en lenguaje natural minutos después, sin curación manual ni pipelines separados por tipo de archivo. Soporta múltiples empresas/clientes sobre la misma infraestructura (namespace por empresa).

## Arquitectura

### 1. Indexador (`indexar-archivos-ms365.json`)

```
OneDrive Trigger / Webhook
   │
   ▼
Validar archivo soportado ──✗──▶ error
   │ ✓
   ▼
Switch por tipo de archivo
   ├─ PDF / Texto plano ────────▶ extractFromFile
   ├─ Imagen ───────────────────▶ OpenAI: Analyze Image
   ├─ Audio ────────────────────▶ OpenAI: Analyze Audio
   ├─ Word / Excel / PPT / RTF ─▶ ConvertAPI → Markdown/PDF
   └─ Video ────────────────────▶ Microsoft Graph → PDF
   │
   ▼
Token Splitter (chunking) → Default Data Loader
   │
   ▼
Embeddings (OpenAI) → Pinecone Vector Store (namespace = empresa)
   │
   ▼
Notificar a Microsoft Teams + Respond to Webhook
```

Incluye control de duplicados por documento (`documentosIds`, `get_embeddings_ids`) para no reprocesar archivos ya indexados, y manejo de errores explícito en cada rama.

### 2. Chat (`chat-phc-ia-v1.json`)

```
Webhook (pregunta del usuario)
   │
   ▼
Switch "Empresas" → selecciona namespace/base de conocimiento
   │
   ▼
AI Agent (LangChain)
   ├─ Memoria: Window Buffer Memory (contexto conversacional)
   ├─ Retrieval: Pinecone Vector Store + Embeddings OpenAI
   └─ LLM: OpenAI Chat Model
   │
   ▼
Respond to Webhook
```

Existen variantes de ambos flujos con **pgvector** como alternativa a Pinecone (`*-pgvector.json`), para instancias que prefieren Postgres self-hosted en vez de un servicio vectorial gestionado.

## Stack técnico

- **n8n + LangChain nodes** (`@n8n/n8n-nodes-langchain`) — agente conversacional, memoria, text splitting
- **OpenAI** — embeddings y modelo de chat
- **Anthropic (Claude)** — modelo de chat alternativo integrado en el pipeline de indexación
- **Pinecone** y **pgvector (Postgres)** — dos backends de vector store intercambiables
- **Microsoft Graph API / OneDrive** — ingestión de documentos y disparo por evento
- **ConvertAPI** — normalización de formatos (Word, Excel, PPT, RTF, CSV → texto/PDF)
- **Microsoft Teams API** — notificaciones de estado de indexación
- Arquitectura **multi-tenant**: namespace de vectores por empresa/cliente

## Contenido del repo

```
chat-phc-ia-v1.json                    # Chat (Pinecone)
chat-phc-ia-v1-pgvector.json           # Chat (pgvector)
indexar-archivos-ms365.json            # Indexador (Pinecone)
indexar-archivos-ms365-pgvector.json   # Indexador (pgvector)
CHANGELOG.md                           # Historial de versiones
```

## Cómo importar

1. En n8n: **Workflows → Import from File** (los 4 JSON).
2. Configurar credenciales propias: OpenAI API, Anthropic API, Pinecone o Postgres/pgvector, Microsoft Graph (OneDrive/Teams), ConvertAPI.
3. Ajustar el nodo `Empresas` (Switch) según tus namespaces/clientes.
4. El export no incluye API keys ni secretos — solo referencias a credenciales de n8n.

## Autor

Iván Darío Colmenares — AI Lab Lead, automatización con IA (n8n, RAG, multi-agentes, Pinecone, LangChain).
