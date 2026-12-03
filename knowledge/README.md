---
description: Upload documents, sync cloud folders, and give your agents knowledge.
---

# Knowledge Bases

The Knowledge Base is where you manage all the documents, databases, and code repositories your agents can search and reference.

<!-- IMAGE: Knowledge Base Documents page showing the document library -->

## Page layout

The Knowledge Base has five pages. Each is an entry under **Knowledge Base** in the menu, and each opens on its own page: **Documents**, **Database**, **CodeGraph**, **Knowledge Graph** and **Memory**. The page opens on Documents and has no row of number cards.

{% tabs %}
{% tab title="Documents" %}
Your document library, with these tabs:
- **Library** — browse all uploaded files
- **Processing** — monitor ingestion pipeline status. The tab's label shows how many documents are not finished yet, that is, still being processed or failed
- **Multimodal** — images, PDFs, and rich media documents
- **Search** — test semantic search across your knowledge base
- **RAG Test** — try retrieval-augmented generation
- **Upload** — bulk upload interface

[Full guide →](documents.md)
{% endtab %}

{% tab title="Database" %}
SQL and semantic database tools:
- **SQL Explorer** — query your data directly
- **Semantic Layer** — natural language to SQL mappings
- **Query Templates** — saved queries
- **Training** — teach the NL2SQL system
- **Schema Browser** — explore table structures
- **Audit History** — query execution logs

[Full guide →](database.md)
{% endtab %}

{% tab title="CodeGraph" %}
Code repository indexing. Connect repos and browse your codebase as a knowledge graph — agents can search code semantically.

[Full guide →](codegraph.md)
{% endtab %}

{% tab title="Knowledge Graph" %}
Entities and the relationships between them, used to enrich search results.

[Full guide →](knowledge-graph.md)
{% endtab %}

{% tab title="Memory" %}
What your agents have stored, recalled, and learned across interactions.

[Full guide →](../activity/memory.md)
{% endtab %}
{% endtabs %}

## Quick start

1. Click **Upload Documents** in the top right
2. Drag and drop files (PDF, MD, DOCX, TXT, and more)
3. Wait for processing (chunking + embedding). The count on the **Processing** tab falls as documents finish
4. Test with a search query on the **Search** tab
5. Your agents can now reference these documents in chat

{% hint style="success" %}
Documents are automatically chunked using semantic boundaries and embedded for vector search. No manual configuration needed.
{% endhint %}

## Subpages

| Page | Description |
| --- | --- |
| [Documents](documents.md) | Uploading, browsing, and managing documents |
| [Cloud Sync](cloud-sync.md) | Syncing folders from Dropbox and cloud storage |
| [Database](database.md) | SQL Explorer and semantic querying |
| [Templates](templates.md) | Document templates |
| [CodeGraph](codegraph.md) | Code repository indexing |
| [Knowledge Graph](knowledge-graph.md) | Entity relationships and graph-enhanced search |
