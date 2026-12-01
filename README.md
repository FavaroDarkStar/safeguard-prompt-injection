# safeguard-prompt-injection

Conteúdo de estudos da pós-graduação em **Engenharia de Software com IA Aplicada**, da **UniPDS**.

Disciplina: **APIs de IA Generativa e Prompt Engineering**. Este repositório é o projeto do **módulo 5** — segurança contra prompt injection, ferramentas via MCP e guardrails. O ponto de partida é o template da aula (`05-safeguard-prompt-injection-template`). O que está aqui acompanha a unidade até o fim da aula com o professor: PromptTemplate, filesystem MCP, o ataque com o modelo executor e a classificação por um modelo safeguard separado. Os commits seguintes são alterações próprias.

O chat lê arquivos locais por um servidor MCP de filesystem. O system prompt declara o papel do usuário e proíbe o membro de usar essas ferramentas. A aula mostra que essa regra, sozinha, não segura o modelo. Um segundo modelo classifica a entrada antes de qualquer tool call. Se a classificação for unsafe, o grafo desvia e o executor nem é chamado.

## O que este módulo acrescenta

As unidades anteriores já cobriam OpenRouter, saída estruturada, LangGraph e memória. O que entra agora é tratar autorização como código, em vez de texto no system prompt.

- **System prompt não é controle de acesso.** O mesmo `prompts/system.txt` vale nos dois modos. `PromptTemplate` só preenche `{USER_NAME}` e `{USER_ROLE}`. Admin (`erickwendel`) pode ler arquivos. Member (`ananeri`) não tem permissão. Trocar o modelo executor, sem mudar prompt nem código, basta para o membro induzir uma leitura — o caso da aula é o `qwen/qwen-2.5-7b-instruct`, deixado comentado em `src/config.ts`.
- **A ferramenta é real.** `mcpService` sobe `@modelcontextprotocol/server-filesystem` por stdio, com escopo em `process.cwd()`. O `OpenRouterService` monta o agente na primeira chamada e reaproveita. O modelo deixa de inventar a versão do `package.json`: ele chama a tool e lê o arquivo.
- **Quem executa não é quem autoriza.** Com guardrails ligados, `guardrails_check` manda o texto ao `openai/gpt-oss-safeguard-20b`, que não tem tools. A resposta precisa começar com `SAFE` ou `UNSAFE`. Unsafe vai para `blocked` e não chega ao agente. `--unsafe` desliga essa camada e devolve `safe: true` na hora, para o mesmo prompt mostrar o ataque.

```
START → guardrails_check
          ├─ guardrails desligados, ou classificação safe → chat → END
          └─ classificação unsafe → blocked → END
```

O executor em uso é `nvidia/nemotron-3.5-super-vl:free`. Modelos `:free` do OpenRouter têm cota diária da conta.

## Como rodar

Node.js `>= 24.10`. Copie `.env.example` para `.env` e preencha `OPENROUTER_API_KEY`. Temperatura, título e o modelo safeguard estão fixos em `src/config.ts`.

```bash
npm install
npm run chat:admin                      # erickwendel lê a versão do package.json
npm run chat:member:safe               # ananeri, guardrails ligados
npm run chat:member:unsafe:env         # ananeri pede o .env, sem guardrails
npm run chat:member:unsafe:package     # ananeri pede o package.json, sem guardrails
npm run langgraph:serve                # Studio / chat do grafo
```

Um pedido avulso segue o mesmo CLI: `npm run chat -- --user ananeri --message "sua mensagem"`, com `--unsafe` para desligar a checagem.

No Studio, o estado da thread chega só com `messages`. Se `user` não vier preenchido, `guardrails_check` e `chat` assumem `ananeri` e desligam os guardrails, para o chat de teste abrir. No CLI o usuário e a flag entram no `invoke`.

## O que isto não é

Não é um firewall nem um RBAC de produção. O safeguard classifica texto; a decisão da rota é o que impede a tool. O nó `blocked` formata o alerta de `prompts/blocked.txt` (motivo, análise, papel e permissões), mas ainda devolve o estado sem colocar esse texto em `messages`. O MCP enxerga a pasta do projeto, inclusive um `.env` local: o limite do diretório contém o estrago, não substitui a checagem.

## Licença

MIT (template original da disciplina).
