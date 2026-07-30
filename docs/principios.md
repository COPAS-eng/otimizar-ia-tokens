# Princípios Universais de Otimização de Tokens

> "O melhor token é aquele que você não envia e o que o modelo não precisa gerar."

## 1. Economia na Entrada (Input)

- **Elimine "fluff"**: Remova saudações, justificativas longas e polidez
- **Não repita contexto**: Se já está no histórico, não reenvie
- **Use formatação estruturada**: JSON, YAML, Markdown > texto corrido
- **Instruções de densidade**: Bullet points em vez de parágrafos

## 2. Controle da Saída (Output)

- **Defina `max_tokens`**: Limite o teto de geração
- **Use `stop_sequences`**: Corte ao encontrar caractere específico
- **Instrua concisão**: "Responda em 2 frases", "Máx 30 palavras"

## 3. Gestão de Contexto

- **RAG > documento inteiro**: Busque só trechos relevantes
- **Sliding windows**: Mantenha últimas N mensagens + resumo
- **Referência em vez de inclusão**: Envie só o necessário

## 4. Pré-processamento

- **Normalize texto**: Remova espaços extras, quebras duplicadas
- **Cuidado com URLs/código**: Tokenizadores dividem em muitos tokens
- **Deduplicação**: Evite enviar o mesmo bloco múltiplas vezes

## 5. Nível de Sistema

- **Roteamento**: Modelo pequeno para triagem, grande para raciocínio
- **Cache semântico**: Reuse respostas para perguntas similares
- **Batching**: Agrupe tarefas independentes em uma chamada
