# promptar

Skill para o Claude que transforma pedidos vagos ou informais em prompts estruturados, prontos para copiar e colar em qualquer LLM.

## Como usar

Escreva `/promptar` (ou `/estruturar`) seguido do pedido:

```text
/promptar preciso de um email para cobrar um cliente inadimplente
```

A resposta é o prompt estruturado em um bloco de código e, se fizer sentido, 1 ou 2 perguntas de refinamento. A skill não executa o pedido de imediato.

## Estrutura do prompt gerado

1. Papel e tarefa
2. Contexto (com documentos ou dados)
3. Instruções detalhadas
4. Restrições e regras
5. Formato de saída
6. Exemplo, quando ajudar
7. Lembrete final

Em tarefas que dependem de fatos, entram também regras contra alucinação.

## Instalação

**Claude Code:**

```bash
git clone https://github.com/MoroniGL/promptar.git
mkdir -p ~/.claude/skills
cp -r promptar/promptar ~/.claude/skills/
```

**App do Claude:** compacte a pasta `promptar` (a que contém o `SKILL.md`) em um `.zip` e envie na área de Skills.
