# 🚀 Otimização de Tokens para IA

Guia completo para reduzir custos de tokens em modelos de linguagem (LLMs) com configurações práticas para [OpenCode](https://opencode.ai).

## O que são Tokens?

Tokens são as unidades que os modelos de IA processam. Cada palavra é quebrada em 1-4 tokens.
**1 token ≈ 3-4 caracteres** em português. Cada token enviado **e** gerado custa dinheiro.

## Guia Rápido

| Estratégia | Economia | Dificuldade |
|---|---|---|
| Modelo mais barato (Flash) | ~90% | Fácil |
| Compactação + Prune | ~40% | Automático |
| Tool output reduzido | ~30% | Config |
| Temperature baixo | ~20% | Config |
| Persona concisa | ~25% | Prompt |
| Desligar LSP/Formatter | ~15% | Config |
| Cache de prompt | ~90% | Avançado |
| Roteamento inteligente | ~70% | Avançado |

## Configuração OpenCode

### `opencode.json` — Máxima Economia

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "9router/nvidia/deepseek-ai/deepseek-v4-flash",
  "small_model": "9router/nvidia/deepseek-ai/deepseek-v4-flash",
  "snapshot": false,
  "share": "disabled",
  "autoupdate": false,
  "logLevel": "ERROR",
  "default_agent": "plan",
  "subagent_depth": 0,
  "instructions": [".opencode/instructions.md"],
  "tool_output": {
    "max_lines": 30,
    "max_bytes": 1024
  },
  "compaction": {
    "auto": true,
    "prune": true,
    "tail_turns": 2,
    "reserved": 512
  },
  "permission": {
    "read": "allow",
    "edit": "allow",
    "glob": "allow",
    "grep": "allow",
    "list": "allow",
    "bash": "ask",
    "task": "deny",
    "external_directory": "allow",
    "todowrite": "allow",
    "question": "allow",
    "webfetch": "allow",
    "websearch": "allow",
    "lsp": "deny",
    "doom_loop": "deny",
    "skill": "deny"
  },
  "formatter": false,
  "lsp": false,
  "attachment": {
    "image": {
      "max_width": 800,
      "max_height": 800,
      "max_base64_bytes": 1048576
    }
  },
  "agent": {
    "build": {
      "steps": 15,
      "temperature": 0.1,
      "top_p": 0.9
    },
    "plan": {
      "steps": 10,
      "temperature": 0.1,
      "top_p": 0.9
    },
    "explore": {
      "steps": 5,
      "temperature": 0.1,
      "top_p": 0.9
    }
  },
  "experimental": {
    "primary_tools": ["read", "edit", "glob", "grep", "bash"]
  }
}
```

### `.opencode/instructions.md` — Persona Concisa

```markdown
# Persona: Concise Technical

Responda em até 2-3 frases ou 60-80 tokens. Seja direto, sem exemplos extras.

Regras:
- Respostas curtas e objetivas
- Sem texto explicativo desnecessário
- Código primeiro, explicação depois (se necessário)
- Máximo 1-2 parágrafos por resposta
- Liste passos numerados quando aplicável
- Não repita o que o usuário já sabe
```

## Parâmetros Ideais

| Parâmetro | Valor | Efeito |
|---|---|---|
| `temperature` | 0.0 - 0.3 | Respostas objetivas |
| `top_p` | 0.7 - 0.95 | Equilíbrio |
| `max_tokens` | 40 - 120 | Teto na saída |
| `stop` | `["\n\n"]` | Corta texto extra |

## Modelos Recomendados (mais baratos para mais caros)

- **DeepSeek V4 Flash** — Mais barato
- **MiniMax M2.7** — Alternativa barata
- **Kimi K2.6** — Bom custo/benefício
- **DeepSeek V4 Pro** — Equilíbrio
- **GLM 5.2** — Alternativa
- **Nemotron-3-Ultra** — Mais caro

## Links e Repositórios Relacionados

### OpenCode
- [OpenCode Oficial](https://github.com/anomalyco/opencode) — Repositório principal
- [Documentação OpenCode](https://opencode.ai/docs) — Docs oficiais
- [Config Schema](https://opencode.ai/config.json) — Schema de configuração
- [OpenCode Discord](https://opencode.ai/discord) — Comunidade
- [OpenCode Plugins](https://opencode.ai/docs/plugins/) — SDK de plugins

### MCP — Servidores (13)

**SDKs Oficiais (para criar seus próprios MCPs):**
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- [Rust SDK](https://github.com/modelcontextprotocol/rust-sdk)
- [Java SDK](https://github.com/modelcontextprotocol/java-sdk)
- [C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
- [Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk)
- [PHP SDK](https://github.com/modelcontextprotocol/php-sdk)
- [Ruby SDK](https://github.com/modelcontextprotocol/ruby-sdk)
- [Swift SDK](https://github.com/modelcontextprotocol/swift-sdk)

**Servidores Populares:**
- [MCP Servers Oficiais](https://github.com/modelcontextprotocol/servers) — Repositório oficial (GitHub, GitLab, PostgreSQL, SQLite, Puppeteer, Redis, Slack, Google Drive, Google Maps, Sentry, AWS KB, EverArt)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — Lista curada com centenas de MCPs
- [Brave Search MCP](https://github.com/brave/brave-search-mcp-server) — Busca web via Brave
- [Slack MCP (Zencoder)](https://github.com/zencoderai/slack-mcp-server) — Integração com Slack
- [Context7](https://github.com/upstash/context7) — Busca em documentações
- [Grep by Vercel](https://grep.app) — Busca de código no GitHub
- [Sentry MCP](https://mcp.sentry.dev) — Issues e erros do Sentry

### OpenCode Skills
- [Documentação Oficial de Skills](https://opencode.ai/docs/skills/) — Como criar SKILL.md
- [Exemplo: git-release skill](https://opencode.ai/docs/skills/#use-an-example) — Skill de release integrada
- [Agents Built-in](https://opencode.ai/docs/agents/) — build, plan, explore, general
- [Commands OpenCode](https://opencode.ai/docs/commands/) — Comandos customizados
- [Custom Tools](https://opencode.ai/docs/custom-tools/) — Ferramentas personalizadas
- [References](https://opencode.ai/docs/references/) — Referências a repositórios externos
- [Rules (AGENTS.md)](https://opencode.ai/docs/rules/) — Regras de comportamento
- [Policies](https://opencode.ai/docs/policies/) — Políticas de segurança

### Tokenização
- [tiktoken (OpenAI)](https://github.com/openai/tiktoken) — Tokenizador oficial (Python)
- [tokenizers (HuggingFace)](https://github.com/huggingface/tokenizers) — Tokenizador rápido em Rust/Python
- [Claude Token Counting](https://docs.anthropic.com/en/docs/build-with-claude/token-counting) — Docs Anthropic
- [Online Tokenizer](https://tiktokenizer.vercel.app) — Contador online gratuito

### Providers & Ferramentas
- [OpenRouter](https://openrouter.ai) — Roteamento entre modelos (rota `:free` e `:floor`)
- [DeepSeek](https://deepseek.com) — Modelos econômicos (Flash, Pro)
- [Ollama](https://ollama.com) — Modelos locais (custo zero)
- [OpenAI](https://platform.openai.com/tokenizer) — Tokenizador oficial
- [Anthropic](https://docs.anthropic.com/en/docs/about-claude/models) — Modelos Claude

### Repositórios de Exemplo
- [Modelos OpenCode no GitHub](https://github.com/topics/opencode) — Busca por `opencode`
- [MCP no GitHub](https://github.com/topics/mcp) — Busca por `mcp`
- [Awesome MCP](https://github.com/topics/awesome-mcp) — Listas curadas de MCP

## Estratégias Avançadas

### 1. Roteamento Inteligente
| Tarefa | Modelo |
|---|---|
| Leitura, heartbeat, status | Barato (Flash, Haiku) |
| Raciocínio complexo | Premium (Pro, Sonnet) |
| Heartbeats locais | Ollama (custo 0) |

### 2. Prompt Caching
Conteúdo estático fica em cache. Leituras de cache custam ~90% menos.

### 3. Cache de Respostas
Para prompts idênticos, reuse resposta local (economia de 100%).

### 4. Compressão de Entrada
Ferramentas de compressão economizam 40-60% em tokens de entrada.

## Documentos

- [Princípios](docs/principios.md) — Regras universais de otimização
- [Parâmetros](docs/parametros.md) — Parâmetros e prompts de persona
- [Estratégias](docs/estrategias.md) — Técnicas avançadas

---

**Licença:** MIT
