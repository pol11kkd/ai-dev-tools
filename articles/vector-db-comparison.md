# Vector DB Showdown: Pinecone vs Weaviate vs Qdrant vs ChromaDB

*Published on Telegram Channel [@channel234443](https://t.me/channel234443)*

## Quick Comparison

| Feature | Pinecone | Weaviate | Qdrant | ChromaDB |
|---------|----------|----------|--------|----------|
| Hosting | Managed SaaS | Self-hosted / Cloud | Self-hosted / Cloud | Self-hosted |
| Language | Go | Go | Rust | Python |
| Hybrid Search | Limited | ✅ GraphQL + BM25 | ✅ Payload filtering | Basic |
| Scaling | Auto | K8s | K8s | Manual |
| Price | $$$ | Free / $$ | Free / $$ | Free |

## Code Examples

### Pinecone
```python
import pinecone
pinecone.init(api_key="YOUR_KEY")
pinecone.create_index("my-index", dimension=768)
```

### Weaviate
```python
import weaviate
client = weaviate.Client("http://localhost:8080")
client.schema.create_class({"class":"Document","properties":[{"name":"content","dataType":["text"]}]})
```

### Qdrant
```python
from qdrant_client import QdrantClient
client = QdrantClient(":6333")
client.recreate_collection("my_collection", vectors_config={"size":768,"distance":"Cosine"})
```

### ChromaDB
```python
import chromadb
client = chromadb.Client()
client.create_collection(name="my_collection")
```

---
📢 Full article on [Telegram Channel](https://t.me/channel234443)
