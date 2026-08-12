# Changelog

Historial de versiones reales del proyecto, de la primera a la definitiva.

## [v2.0] — Variante pgvector (Postgres self-hosted)
- Se añade un backend de base vectorial alternativo con **pgvector** sobre PostgreSQL,
  para instancias self-hosted que prefieren no depender de un servicio gestionado.
- Misma arquitectura RAG (chat + indexador), intercambiando Pinecone por pgvector.
- Workflows: `chat-phc-ia-v1-pgvector.json`, `indexar-archivos-ms365-pgvector.json`.

## [v1.0] — Versión inicial (Pinecone)
- Chat corporativo **RAG multi-tenant** en n8n con memoria de conversación.
- **Indexador automático** de documentos Microsoft 365 / OneDrive (PDF, Word, Excel,
  imagen, audio, video, presentación) con control de duplicados y manejo de errores.
- Base vectorial: **Pinecone**. Embeddings y chat con OpenAI; Claude como modelo
  alternativo en el pipeline de indexación.
- Workflows: `chat-phc-ia-v1.json`, `indexar-archivos-ms365.json`.

---
> Repositorio sanitizado: sin credenciales ni datos de clientes; endpoints, índices y namespaces son ejemplos.
