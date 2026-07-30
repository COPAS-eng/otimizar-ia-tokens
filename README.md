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

## 30+ Links de Ferramentas para Economia de Tokens

### ???? Agentes de Código (Code Agents)

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 1 | **OpenCode** | [https://opencode.ai](https://opencode.ai) | Agente IA para terminal com suporte a skills, MCP, plugins |
| 2 | OpenCode Docs | [https://opencode.ai/docs](https://opencode.ai/docs) | Documentação oficial completa |
| 3 | OpenCode Config | [https://opencode.ai/config.json](https://opencode.ai/config.json) | Schema de validação JSON |
| 4 | OpenCode GitHub | [https://github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) | Código fonte e issues |
| 5 | OpenCode Discord | [https://opencode.ai/discord](https://opencode.ai/discord) | Comunidade de suporte |
| 6 | **Claude Code** | [https://github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) | Agente oficial Anthropic para terminal |
| 7 | Claude Code Docs | [https://docs.anthropic.com/en/docs/claude-code](https://docs.anthropic.com/en/docs/claude-code) | Documentação oficial |
| 8 | Claude Code LLMs | [https://code.claude.com/docs/llms.txt](https://code.claude.com/docs/llms.txt) | Índice completo da documentação |
| 9 | **OpenCodex** | [https://github.com/Open-Codex](https://github.com/Open-Codex) | Organização OpenCodex no GitHub |
| 10 | **OpenClaw** | [https://github.com/saltyorg/OpenClaw](https://github.com/saltyorg/OpenClaw) | Framework de agentes open-source |

### ???? Modelos Hermes (NousResearch)

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 11 | Hermes (NousResearch) | [https://github.com/NousResearch/Hermes](https://github.com/NousResearch/Hermes) | Modelo Hermes - alternativa open-source |
| 12 | Hermes Website | [https://nousresearch.com](https://nousresearch.com) | Site oficial Nous Research |
| 13 | Hermes HuggingFace | [https://huggingface.co/NousResearch](https://huggingface.co/NousResearch) | Modelos Hermes no HuggingFace |
| 14 | Hermes Agent | [https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Framework de agente Hermes |

### ???? Tokenização e Contagem

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 15 | tiktoken (OpenAI) | [https://github.com/openai/tiktoken](https://github.com/openai/tiktoken) | Tokenizador oficial OpenAI (Python) |
| 16 | tiktokenizer online | [https://tiktokenizer.vercel.app](https://tiktokenizer.vercel.app) | Contador de tokens online grátis |
| 17 | tokenizers (HF) | [https://github.com/huggingface/tokenizers](https://github.com/huggingface/tokenizers) | Tokenizador rápido Rust/Python |
| 18 | Claude Token Counting | [https://docs.anthropic.com/en/docs/build-with-claude/token-counting](https://docs.anthropic.com/en/docs/build-with-claude/token-counting) | Docs Anthropic sobre contagem |
| 19 | OpenAI Tokenizer | [https://platform.openai.com/tokenizer](https://platform.openai.com/tokenizer) | Tokenizador oficial web |
| 20 | Anthropic Tokenizer | [https://docs.anthropic.com/en/docs/build-with-claude/token-counting](https://docs.anthropic.com/en/docs/build-with-claude/token-counting) | Como contar tokens no Claude |

### ???? MCP — Infraestrutura de Ferramentas

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 21 | MCP Oficial | [https://github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Servidores oficiais do protocolo MCP |
| 22 | Awesome MCP | [https://github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | Lista curada com centenas de MCPs |
| 23 | Brave Search MCP | [https://github.com/brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server) | Busca web via Brave |
| 24 | Context7 MCP | [https://github.com/upstash/context7](https://github.com/upstash/context7) | Busca em documentações via MCP |
| 25 | Grep Vercel MCP | [https://grep.app](https://grep.app) | Busca código no GitHub via MCP |
| 26 | Sentry MCP | [https://mcp.sentry.dev](https://mcp.sentry.dev) | Issues do Sentry via MCP |
| 27 | Slack MCP | [https://github.com/zencoderai/slack-mcp-server](https://github.com/zencoderai/slack-mcp-server) | Integração Slack via MCP |

### ???? SDKs MCP (para criar suas próprias ferramentas)

| # | SDK | Link |
|---|---|---|
| 28 | TypeScript SDK | [https://github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) |
| 29 | Python SDK | [https://github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) |
| 30 | Go SDK | [https://github.com/modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk) |
| 31 | Rust SDK | [https://github.com/modelcontextprotocol/rust-sdk](https://github.com/modelcontextprotocol/rust-sdk) |
| 32 | Java SDK | [https://github.com/modelcontextprotocol/java-sdk](https://github.com/modelcontextprotocol/java-sdk) |
| 33 | C# SDK | [https://github.com/modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) |

### ???? Skills OpenCode

| # | Recurso | Link | Descrição |
|---|---|---|---|
| 34 | Skills Docs | [https://opencode.ai/docs/skills/](https://opencode.ai/docs/skills/) | Como criar SKILL.md |
| 35 | Agents Built-in | [https://opencode.ai/docs/agents/](https://opencode.ai/docs/agents/) | build, plan, explore, general |
| 36 | Commands | [https://opencode.ai/docs/commands/](https://opencode.ai/docs/commands/) | Comandos customizados |
| 37 | Custom Tools | [https://opencode.ai/docs/custom-tools/](https://opencode.ai/docs/custom-tools/) | Ferramentas personalizadas |
| 38 | References | [https://opencode.ai/docs/references/](https://opencode.ai/docs/references/) | Referências externas |
| 39 | Rules (AGENTS.md) | [https://opencode.ai/docs/rules/](https://opencode.ai/docs/rules/) | Regras de comportamento |
| 40 | Policies | [https://opencode.ai/docs/policies/](https://opencode.ai/docs/policies/) | Políticas de segurança |

### ???? Providers e Roteamento

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 41 | OpenRouter | [https://openrouter.ai](https://openrouter.ai) | Roteamento entre modelos (rota `:free`, `:floor`) |
| 42 | DeepSeek | [https://deepseek.com](https://deepseek.com) | Modelos econômicos (Flash, Pro, V3, R1) |
| 43 | Ollama | [https://ollama.com](https://ollama.com) | Modelos locais (custo zero) |
| 44 | OpenRouter Models | [https://openrouter.ai/models](https://openrouter.ai/models) | Comparar preços de modelos |
| 45 | Anthropic Models | [https://docs.anthropic.com/en/docs/about-claude/models](https://docs.anthropic.com/en/docs/about-claude/models) | Modelos Claude (Haiku barato) |
| 46 | HuggingFace | [https://huggingface.co/models](https://huggingface.co/models) | Modelos open-source gratuitos |

### ???? Calculadoras de Custo

| # | Ferramenta | Link | Descrição |
|---|---|---|---|
| 47 | OpenRouter Cost Calc | [https://openrouter.ai/calc](https://openrouter.ai/calc) | Calculadora de custos de API |
| 48 | Anthropic Pricing | [https://www.anthropic.com/pricing](https://www.anthropic.com/pricing) | Preços Claude por modelo |
| 49 | OpenAI Pricing | [https://openai.com/api/pricing](https://openai.com/api/pricing) | Preços OpenAI por modelo |
| 50 | DeepSeek Pricing | [https://api-docs.deepseek.com/quick_start/pricing](https://api-docs.deepseek.com/quick_start/pricing) | Preços DeepSeek |

### ???? Tópicos no GitHub

| # | Busca | Link |
|---|---|---|
| 51 | opencode | [https://github.com/topics/opencode](https://github.com/topics/opencode) |
| 52 | mcp | [https://github.com/topics/mcp](https://github.com/topics/mcp) |
| 53 | awesome-mcp | [https://github.com/topics/awesome-mcp](https://github.com/topics/awesome-mcp) |
| 54 | llm-tokens | [https://github.com/topics/llm](https://github.com/topics/llm) |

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
