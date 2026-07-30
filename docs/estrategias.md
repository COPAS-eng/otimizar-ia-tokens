# Estratégias Avançadas

## Prompt Caching

Conteúdo estático (system prompts, configs) armazenado em cache.
Leituras de cache custam ~90% menos que tokens de entrada normais.

**Como usar:**
- Agrupe requisições em janelas de 5 minutos
- Mantenha system prompts consistentes

## Roteamento Inteligente

| Tarefa | Modelo |
|---|---|
| Leitura simples, status | Modelo barato (Flash, Haiku) |
| Raciocínio complexo | Modelo premium (Pro, Sonnet) |
| Heartbeats | Modelo local (Ollama) |

## Compressão de Entrada

Ferramentas de compressão podem economizar 40-60% em tokens de entrada,
especialmente em sessões longas com muitas chamadas de ferramentas.

## Cache de Respostas

Para prompts idênticos, armazene a resposta localmente e reutilize
em vez de chamar a API novamente (economia de 100%).

## Tokenização Local

```python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")
tokens = enc.encode("Seu prompt aqui")
print("Tokens:", len(tokens))
```
