# Parâmetros para Economia de Tokens

| Parâmetro | Valor Recomendado | Efeito |
|---|---|---|
| `temperature` | 0.0 - 0.3 | Respostas objetivas e previsíveis |
| `top_p` | 0.7 - 0.95 | Equilibra criatividade e precisão |
| `max_tokens` | 40 - 120 | Teto rígido na resposta |
| `stop` | `["\n\n"]` ou `["FIM"]` | Corta texto extra automaticamente |

## Combinação Ideal

```json
{
  "temperature": 0.1,
  "top_p": 0.9,
  "max_tokens": 60,
  "stop": ["\n\n"]
}
```

## Prompts de Persona

### Concise Technical (para devs)
```
Persona: Concise Technical.
Responda com instruções claras e passos numerados curtos.
Máx 80 tokens. Inclua comando de terminal quando aplicável.
```

### Helpful curto (suporte)
```
Persona: Helpful.
Responda em 3 linhas, ofereça 1 ação prática.
Máx 100 tokens.
```
