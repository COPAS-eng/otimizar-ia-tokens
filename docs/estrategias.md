# Estratégias Avançadas

## MCP (Model Context Protocol)

MCP adiciona ferramentas externas ao opencode. Cada MCP consome contexto, então use com moderação.

**Configuração básica:**
```json
{
  "mcp": {
    "meu-servidor": {
      "type": "local",
      "command": ["npx", "-y", "meu-mcp"],
      "enabled": true
    }
  }
}
```

**Dica de economia:** Desabilite MCPs por agente para não poluir o contexto de agentes que não precisam deles. Use `"tools": { "meu-mcp*": false }` global e ative só no agente desejado.

## Skills

Skills são instruções reutilizáveis carregadas sob demanda via `skill()` tool.
Crie `.opencode/skills/minha-skill/SKILL.md` com frontmatter:

```markdown
---
name: minha-skill
description: O que faz e quando usar
---
Conteúdo da skill...
```

Skills só consomem tokens quando carregadas — vantagem sobre instructions.md que é sempre carregado.

## Plugins

Plugins extendem o opencode com hooks (antes/depois de ferramentas, transformação de mensagens, etc).

```json
"plugin": ["opencode-foo@1.2.3"]
```

Use plugins com moderação — cada hook adiciona overhead.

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
